# MSP-to-MSP — data model sketch

This is the proposed Prisma schema extension for adding MSP-to-MSP as a second project type to DUET. It builds on the existing `Project` model — I'm not showing the full DUET schema here, just the additions.

**Lean (default if you don't push back):**
- **Project topology:** parent project + 2 child projects (exit + transition)
- **MSP identity:** first-class `MspCompany` entity, referenced from project
- **Readiness Gate:** graded Green/Amber/Red with thresholds

See `DECISIONS.md` for the alternatives.

---

## New enums

```prisma
enum ProjectType {
  STANDARD          // existing — one party hands to another
  MSP_TO_MSP        // new — customer switches from one MSP to another
}

enum MspRole {
  EXITING
  INCOMING
}

enum SlaTier {
  GOLD
  SILVER
  BRONZE
}

enum GateStatus {
  PENDING          // gate not yet open
  OPEN             // gate open, evidence being collected
  AMBER            // some evidence missing; remediation in progress
  GREEN            // all evidence validated, DUET recommends Go
  RED              // critical evidence missing; DUET recommends No-Go
  PASSED           // customer has approved Go
  FAILED           // customer has approved No-Go (or overridden No-Go)
  EXPIRED          // gate timed out without decision
}

enum EvidenceStatus {
  PENDING
  SUBMITTED
  VALIDATED        // DUET independent validation passed
  REJECTED         // DUET independent validation failed
  WAIVED           // customer waived with rationale
}

enum AssuranceAction {
  RISK_VALIDATION
  EVIDENCE_AUDIT
  DEPENDENCY_REVIEW
  PROGRESS_CHALLENGE
  READINESS_RECOMMENDATION
}
```

---

## New + extended models

```prisma
// EXTENDED — existing Project model gains a type + optional parent linkage
model Project {
  id            String        @id @default(cuid())
  type          ProjectType   @default(STANDARD)
  name          String
  customerName  String
  // ... existing fields (stages, gates, evidence, etc.) unchanged

  // NEW: MSP-to-MSP only
  parent        Project?      @relation("ProjectHierarchy", fields: [parentId], references: [id])
  parentId      String?
  children      Project[]     @relation("ProjectHierarchy")
  mspRole       MspRole?      // null for STANDARD; EXITING or INCOMING for MSP_TO_MSP children
  mspCompany    MspCompany?   @relation(fields: [mspCompanyId], references: [id])
  mspCompanyId  String?
  readinessGate ReadinessGate?

  mspMemberships MspProjectMembership[]
}

// NEW — first-class MSP company entity (see DECISIONS.md decision 3)
model MspCompany {
  id             String   @id @default(cuid())
  orgName        String
  contractStart  DateTime
  contractEnd    DateTime
  slaTier        SlaTier
  primaryContact String?
  notes          String?
  createdAt      DateTime @default(now())

  memberships    MspProjectMembership[]
  projects       Project[]
}

// NEW — join table for explicit "this MSP is on this project in this role"
model MspProjectMembership {
  id           String     @id @default(cuid())
  mspCompany   MspCompany @relation(fields: [mspCompanyId], references: [id])
  mspCompanyId String
  project      Project    @relation(fields: [projectId], references: [id])
  projectId    String
  role         MspRole
  joinedAt     DateTime   @default(now())

  @@unique([mspCompanyId, projectId, role])
}

// NEW — Readiness Gate as first-class object
model ReadinessGate {
  id              String     @id @default(cuid())
  project         Project    @relation(fields: [projectId], references: [id])
  projectId       String     @unique
  status          GateStatus @default(PENDING)
  score           Int        @default(0)        // 0-100
  thresholdGo     Int        @default(80)        // GREEN at >= 80
  thresholdAmber  Int        @default(60)        // AMBER at >= 60, < 80

  openedAt        DateTime?
  closedAt        DateTime?
  customerDecision GateStatus?  // PASSED or FAILED — what the customer chose

  evidenceItems   EvidenceItem[]
  assuranceChecks AssuranceCheck[]
  history         GateHistoryEntry[]
}

// NEW — evidence required to pass the gate
model EvidenceItem {
  id              String         @id @default(cuid())
  gate            ReadinessGate  @relation(fields: [gateId], references: [id])
  gateId          String
  title           String
  description     String
  status          EvidenceStatus @default(PENDING)
  submittedBy     String?        // userId
  submittedAt     DateTime?
  validatedBy     String?        // DUET userId (independent validator)
  validatedAt     DateTime?
  waiverRationale String?

  @@index([gateId, status])
}

// NEW — DUET's independent assurance log (the "neither marks own homework" record)
model AssuranceCheck {
  id          String          @id @default(cuid())
  gate        ReadinessGate   @relation(fields: [gateId], references: [id])
  gateId      String
  action      AssuranceAction
  performedBy String          // DUET userId
  performedAt DateTime        @default(now())
  findings    String          // free text — what DUET observed
  outcome     String          // free text — recommendation / challenge / escalation
  linkedRisk  String?         // optional riskId reference
}

// NEW — gate score history (for the "Gate history" timeline in readiness-gate.html)
model GateHistoryEntry {
  id          String        @id @default(cuid())
  gate        ReadinessGate @relation(fields: [gateId], references: [id])
  gateId      String
  at          DateTime      @default(now())
  fromStatus  GateStatus
  toStatus    GateStatus
  score       Int
  note        String?
}
```

---

## Sample queries this enables

**Dashboard query** (the `dashboard.html` mock):

```ts
const project = await prisma.project.findUnique({
  where: { id },
  include: {
    parent: true,
    children: {
      include: {
        mspCompany: true,
        readinessGate: {
          include: {
            evidenceItems: { where: { status: { not: 'WAIVED' } } },
            assuranceChecks: { orderBy: { performedAt: 'desc' }, take: 5 },
          },
        },
      },
    },
    mspMemberships: { include: { mspCompany: true } },
  },
});
```

**Audit query — "did DUET independently validate this gate?"**

```ts
// Returns every gate where DUET raised an evidence challenge OR a risk challenge
const gatesWithChallenges = await prisma.readinessGate.findMany({
  where: {
    assuranceChecks: {
      some: {
        action: { in: ['EVIDENCE_AUDIT', 'RISK_VALIDATION', 'READINESS_RECOMMENDATION'] },
      },
    },
  },
  include: {
    project: { select: { name: true, customerName: true } },
    assuranceChecks: { orderBy: { performedAt: 'desc' } },
  },
});
```

**Override audit — "customer overrode DUET"**

```ts
// Every gate where customer went Go but DUET said No-Go (or vice versa)
const overrides = await prisma.$queryRaw`
  SELECT
    g.id,
    p.name AS project_name,
    g.status AS current_status,
    g.score,
    ac.findings AS duet_recommendation,
    ac.performed_at
  FROM "ReadinessGate" g
  JOIN "Project" p ON g.project_id = p.id
  JOIN "AssuranceCheck" ac ON ac.gate_id = g.id
  WHERE ac.action = 'READINESS_RECOMMENDATION'
    AND (
      (ac.outcome LIKE '%No-Go%' AND g.customer_decision = 'PASSED')
      OR (ac.outcome LIKE '%Go%' AND g.customer_decision = 'FAILED')
    )
`;
```

The override audit is the artefact a customer can hand to their auditors — "DUET said No-Go, we overrode with rationale X". That's the "neither side marked their own homework" defence in its strongest form.

---

## What's NOT in this sketch

- **Cross-project MSP metrics** (delivery score over time, evidence audit history) — deferred; first-class `MspCompany` enables it later.
- **Notifications** (e.g. "evidence item overdue") — separate from schema; covered in the API layer.
- **The 4-phase framework (Plan → Govern → Assure → Accept)** as a strict state machine — currently expressed as a project `phase` field. Could be a separate `ProjectPhase` model if you want it to drive UI navigation.

Push back on anything before I wire this to live DUET.
