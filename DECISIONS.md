# MSP-to-MSP — the 4 decisions I need from you

This is the pre-stage I promised: 6 HTML screens + a data-model sketch, so you can see the structure before committing to specifics. Nothing here is wired to live DUET yet — it's a clickable prototype you can open in a browser.

## Quick start

Open `index.html` in a browser. Click through the nav: New project → MSP setup → Transition dashboard → Readiness gate → Exit Manager → Transition Manager. The screens are mock-up but the flows are real.

Source files at: `service-transition-duo/wireframes/msp-to-msp/` (also pushed to GitHub on branch `feature/msp-to-msp-wireframe`).

---

## Decision 1 — UI surface

**The question:** do we extend the existing DUET frontend with an `msp_to_msp` project type (same UI shell, new screens, ~1–2 days of build), or build a separate governance console for MSP-to-MSP only (~1+ week, more literal to James's wireframe)?

| Option | Time | Pros | Cons |
|---|---|---|---|
| **Same frontend + 2nd project type** | ~1–2 days | Reuses all existing DUET infra (auth, stages, evidence, reports); one product to ship | MSP-to-MSP screens live "inside" a transition tool — the messaging muddies |
| **Separate governance console** | ~1+ week | Clean brand positioning: "DUET governance" is its own product; James's wireframe lands literally | Duplicate infra; users juggle two UIs; more polish needed at MVP |

**My lean: same frontend + 2nd project type.** It gets to functional MVP fastest, and James's positioning still works — we just market it as "DUET's MSP-to-MSP governance capability" rather than a separate product.

**What blocks if no decision:** can't start the build.

---

## Decision 2 — Data model

**The question:** is an MSP-to-MSP project a *single* project record with two logical workstreams, or a *parent* project with two child projects (one for exit, one for mobilisation)?

| Option | Data shape | Pros | Cons |
|---|---|---|---|
| **Single project + dual workstreams** | `Project` + `Workstream` (kind: EXIT or TRANSITION) | One source of truth for shared fields (customer, cutover date); single set of gates | Risk that both workstreams accidentally share fields they shouldn't (e.g. shared "handover status" editable by both MSPs — defeats the "neither marks own homework" rule) |
| **Parent + 2 child projects** | `Project` (parent) → `Project` (exit) + `Project` (transition) | Hard data-level separation between MSPs; clean RACI enforcement; each child has its own gates, evidence, decisions | Two records per project; shared fields need explicit sync; reports need to roll up |

**My lean: parent + 2 child projects.** The whole point of the MSP-to-MSP model is "neither side marks their own homework" — that needs to be enforced at the database level, not just at the UI level. A single record makes it too easy to slip. The roll-up complexity is a price worth paying.

**What blocks if no decision:** can't finalise the Prisma schema.

---

## Decision 3 — MSP company identity at project level

**The question:** do MSP company records (org name, contract end, SLA tier, contact) live at the *project* level, or are they first-class entities that can be referenced across projects?

**My proposal: first-class `MspCompany` entity, referenced from the project.**

```prisma
model MspCompany {
  id              String   @id @default(cuid())
  orgName         String
  contractStart   DateTime
  contractEnd     DateTime
  slaTier         SlaTier  // GOLD | SILVER | BRONZE
  primaryContact  String?
  notes           String?
  projects        MspProjectMembership[]
}

enum SlaTier { GOLD SILVER BRONZE }

model MspProjectMembership {
  id           String     @id @default(cuid())
  mspCompany   MspCompany @relation(fields: [mspCompanyId], references: [id])
  mspCompanyId String
  project      Project    @relation(fields: [projectId], references: [id])
  projectId    String
  role         MspRole    // EXITING | INCOMING
}

enum MspRole { EXITING INCOMING }
```

**Why first-class:** if we ever have a 2nd MSP-to-MSP project for the same incoming MSP (e.g. BlueArc onboarding Acme's sister company), we don't re-key the contract dates. Also lets us track MSP-level metrics over time (delivery score, evidence audit history) — useful for the commercial side.

**What blocks if no decision:** setup form shape (see `setup.html`).

---

## Decision 4 — Readiness Gate UX

**The question:** is each gate's status a binary pass/fail, or a graded Green/Amber/Red with thresholds?

| Option | Pros | Cons |
|---|---|---|
| **Binary pass/fail** | Simple; matches existing DUET stages | No early warning; customer gets a "Go/No-Go" only at the gate date, no Amber to act on |
| **Graded Green/Amber/Red** | Early warning; aligns with ITIL/ISO risk vocabulary; supports "proceed with remediation plan" as a 3rd customer action | Slightly more UX to design; needs threshold definition per gate |

**My lean: graded Green/Amber/Red with thresholds per gate.** The `readiness-gate.html` mock shows Amber at 62/100 with a clear "DUET recommends No-Go" — that's the pattern that catches problems early. The customer can still override, but the audit trail captures the override + DUET's dissent, which is the "neither side marked their own homework" defence.

**What blocks if no decision:** scoring logic + threshold table; gate component design.

---

## What I'm proposing to do once you weigh in

1. Drop the wireframe into a feature branch on Quedera/duet (or a dedicated wireframe repo, your call on naming).
2. Take your 4 calls.
3. Wire the schema to live DUET (`prisma/schema.prisma` + migration).
4. Build the new screens into the existing frontend (assuming Decision 1 = same UI).
5. Smoke-test with the Acme → BlueArc mock data shown in the wireframe.

Estimated effort post-decisions: ~3–4 days for a functional MVP (no real MSPs wired yet — that's the ship-moment work).

Push back anywhere. Especially the data model — that one has the biggest downstream cost if we pick wrong.
