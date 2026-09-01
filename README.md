# MSP-to-MSP wireframe (pre-stage for DUET)

Clickable HTML prototype + data model sketch + decisions doc for the MSP-to-MSP transition stream. No live data, no build step — just open the files in a browser.

## What's here

| File | What it shows |
|---|---|
| `index.html` | Project type selector — Standard vs MSP-to-MSP, with the "different neither-side-marks-own-homework" callout |
| `setup.html` | Project setup form — both MSP identities, contract dates, SLA tier, framework pick |
| `dashboard.html` | Transition dashboard — readiness gate header, both workstream columns, DUET assurance panel, open risks |
| `readiness-gate.html` | Readiness Gate detail — evidence checklist, DUET recommendation, customer decision (Go / No-Go / Remediation) |
| `exit-manager.html` | Exiting MSP view (Sarah Chen / CurrentCo) — their deliverables + their risks + declare-ready-to-exit |
| `transition-manager.html` | Incoming MSP view (Marcus Webb / BlueArc) — their deliverables + their risks + declare-ready-to-take-service |
| `styles.css` | Shared styling (QUEDERA navy + cyan accent, card-based layout) |
| `DECISIONS.md` | The 4 decisions I need from Craig before wiring this for real |
| `data-model.md` | Prisma-style schema sketch with sample queries |

## How to view

Open `index.html` in a browser (any modern browser, no server needed). Click through the nav at the top. All screens link to each other.

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# or just double-click in your file manager
```

## How it was built

Source: James's MSP-to-MSP service transition brief (`media/inbound/openclaw-staged-41e95e57-.../msp_to_msp---....docx`, 318 paragraphs). Key concept from the brief:

> **PLAN → GOVERN → ASSURE → ACCEPT** — DUET's 4 functions, with the two MSPs operating underneath. DUET is accountable for governance/assurance; not for delivery.

Wireframe assumptions (my lean — see `DECISIONS.md` for alternatives):

- **UI:** same frontend + 2nd project type (extends existing DUET)
- **Data model:** parent project + 2 child projects (clean RACI enforcement at DB level)
- **MSP identity:** first-class `MspCompany` entity (cross-project reference)
- **Readiness Gate:** graded Green/Amber/Red with thresholds (vs binary pass/fail)

## What's next

Once Craig weighs in on the 4 decisions, I'll wire the schema to live DUET (`prisma/schema.prisma` + migration) and add the new screens to the existing frontend. Estimated effort: ~3–4 days for a functional MVP.

This wireframe lives in `service-transition-duo/wireframes/msp-to-msp/` and is pushed to GitHub on a feature branch so Craig + James can review.
