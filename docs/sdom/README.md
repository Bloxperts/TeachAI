# SDOM — Software Delivery Operating Model (für TeachAI)

> **Korrektur (21.06.2026):** Eine frühere Version dieses Dokuments interpretierte „SDOM" fälschlich als „Specify–Design–Operate–Maintain". Das ist falsch. SDOM ist das **Software Delivery Operating Model** aus deinem BloxVault.
>
> **Kanonische Quelle (Source of Truth = BloxVault):**
> `030 Areas of Responsibilities/Agentic-Blox/_core/process/SDOM-v0.2.md`
> Status: **Accepted** · Versionsfeld **v0.4.0** (Dateiname als `SDOM-v0.2.md` für Link-Stabilität beibehalten) · Owner: Chris · supersedes SDOM-v0.1.
>
> Dieses Dokument fasst SDOM zusammen und **mappt TeachAI darauf**. Bei Konflikt gewinnt immer die kanonische Vault-Datei.
>
> **Kanonischer TeachAI-Stand:** Specs/Konzepte liegen jetzt im BloxVault unter `020 Projects/TeachAI/_core/` (eigenes Projekt, Ziel `advances_goal: monetisation`). Das Mapping inkl. erster Change Packages steht dort in `SDOM-Mapping.md`. Dieses Repo-Dokument ist eine Arbeitskopie.
>
> **Zielbild:** Sobald die **Blox SW Factory** (`modules/blox-flow`, §25) TeachAI übernimmt, abstrahiert sie SDOM — dann entfällt der manuelle Flow.

---

## 1. Was SDOM ist

SDOM ist die operative Wirbelsäule, um Ideen, Issues, Specs, Agent-Arbeit, Code, Tests, Dokumentation, Monitoring und Releases in **reproduzierbare Software-Änderungen** zu verwandeln. Bewusst leichtgewichtig: Ziel ist geteiltes Vokabular und ein wiederholbarer Pfad, nicht schwerer Prozess.

## 2. Die Delivery-Spine (Phasen-Rückgrat)

```
Shared Understanding → PRD → Vertical Slices (Slice Plan) → Criteria for Done
   → Generator/Validator-Loop → Evidence → Release-Manifest → Close
```

Pro Phase gilt: **eigene Build-Session + 2 Reviews + eine Zeile im STATUS-Register.**

| Schritt | Bedeutung |
|---|---|
| **Shared Understanding** | Dokumentierte Einigung (Chris ↔ Planner) über Problem, Zielzustand, Constraints, Entscheidungen, Annahmen, offene Fragen — *vor* PRD. |
| **PRD** | Produktorientiertes Dokument: Zielzustand, User Stories, Scope, Definition of Done, Non-Goals, High-Level-Entscheidungen. Kein Zeilen-Detail. |
| **Vertical Slice / Slice Plan** | Kleine End-to-End-Einheit mit beobachtbarem Wert über alle nötigen Schichten (kein „nur DB / nur API / nur UI"). Slice Plan = Kanban-fähige Zerlegung des PRD. |
| **Criteria for Done** | Verhandelte, testbare Abschlusskriterien — von Generator & Validator vereinbart, **bevor** etwas als „fertig" gilt. |
| **Generator/Validator-Loop** | Generator schreibt Code/Docs/Config; Validator prüft unabhängig adversarial gegen Rubric/Tests/Traces und schreibt Findings. |
| **Evidence** | Belege je Phase (Tests, Logs, Messwerte, Spot-Checks). |
| **Release-Manifest → Close** | Shipped = Released; Close = Post-Release-Verifikation, Backlog-/Issue-Updates, Release-Evidence vollständig. |

## 3. Rollen

- **Chris** — Approver (im Solo-Operator-Kontext stehen Off-Prod-Gates für einen unabhängigen Validator).
- **Planner** — zerlegt Ziele in Backlog-Items / Change Packages auf richtiger Flughöhe; überspezifiziert nicht.
- **Generator** — entwirft Implementierungsdetail, schlägt Criteria for Done vor, schreibt Code/Docs/Config, löst Validator-Findings.
- **Validator** — unabhängige adversariale Review-Rolle, getrennt von Blox Gate.

## 4. Kernartefakte & Vokabular

- **Change Package (CP)** — Standard-Liefereinheit, `CP-YYYY-NNNN`, klein genug für Review/Test/Merge/Release/Rollback. Zustände: `Draft → Approved → Implementing → Released → Closed`.
- **Change Size Tracks** — **S** (trivial: PR + CI, kein CP) · **M** (Standard: CP + 1 unabhängiges Review + Tests + Versions-/Changelog-Update) · **L** (sensibel: voller SDOM-Flow + Rollback-Plan + Impact-Review).
- **Backlog** (kanonisch in BloxVault, Markdown) · **Blox Tasks** (Ausführungsschicht) · **Blox Issues** (Incident-/Defekt-Register).
- **Blox Gate** — Delivery-Kontrollschicht (Gates, Evidence-Checks, Review-Loops, Release-Eligibility). Outcomes: Pass / Conditional Pass / Fail / Waiver. *Nicht* zu verwechseln mit **Blox Guard** (LLM-Call-Middleware).
- **Source of Truth = BloxVault** für Specs/Prozess; Git-Repo ist Review-/Release-Grenze.

## 5. Erweiterungen (zur Kenntnis)

- **§24 Agent-Operated, Engine-Run Delivery** (v0.2.1) — Spine wird von Delivery-Agents betrieben und über die Blox-Flow-Engine ausgeführt.
- **§25 Factory Execution Model** (v0.3) — Run Contract + durable Run-State-Machine, cross-model Negotiated Loop, Separation-of-Duties-Identitäten, Approval-Modes/Gate-Policy, signierte Evidence, Flow Supervisor, Parallel-Execution, Visualisierung (`modules/blox-flow`).
- **§26 Continuous Framework Improvement** (v0.4) — jeder Run endet mit einem **Run Retro** (Framework Steward) → klassifizierte *proposed diffs* gegen SDOM/Design-Principles/Coding-Guidelines/Skills; das Framework schlägt vor, schreibt sich aber nie selbst still um.
- **Planning-Skills:** `sdom-grill-me`, `sdom-write-prd`, `sdom-prd-to-slices`, `sdom-work-loop`, `sdom-qa-review`, `sdom-run-retro`.

---

## 6. TeachAI ↔ SDOM-Mapping

**TeachAI** ist im SDOM-Sinn ein **System**. Vorgeschlagene **Module**:

| Modul | Inhalt |
|---|---|
| `prep` | Unterrichtsvorbereitung & Material-Generator |
| `assess` | Tests, Auswertung, Fehlertyp-Analyse |
| `diagnose` | Kompetenzgraph, Schülerprofile, Förderempfehlung, Frühwarnung |
| `reports` | Lernberichte & Gesprächsvorbereitung |
| `roster` | Schüler:innen-/Klassenverwaltung, Rollen |

**P0 (dieser Durchgang)** als SDOM-Artefakte eingeordnet:

- Konzept + Marktanalyse + Datenschutz-Roadmap → **Shared Understanding** (Problem, Zielzustand, Constraints).
- Mockup → erste **Vertical Slice** auf UI-Ebene (Walking Skeleton der Bedien-Erfahrung).
- Nächster Schritt: **PRD** je Modul, dann **Slice Plan** (Kanban-fähig), dann erste echte Change Packages.

**Vorgeschlagene erste Change Packages** (analog Planner-Beispiel):

```text
CP-2026-0001  prep: Material-Generator (1 Fach, 3 Niveaus) – Track M
CP-2026-0002  assess: Test-Auswertung + Fehlertyp-Analyse – Track M
CP-2026-0003  diagnose: Kompetenzgraph + Schülerprofil (Walking Skeleton) – Track L (Schülerdaten/Privacy)
CP-2026-0004  reports: Lernbericht-Entwurf aus Belegen – Track M
```

> Track L für `diagnose`, weil Schülerdaten/Privacy → voller SDOM-Flow inkl. DSFA-Bezug (siehe `../Datenschutz-Roadmap.md`).

## 7. Offene Punkte

- [ ] PRD je TeachAI-Modul nach SDOM-Vorlage schreiben (`sdom-write-prd`).
- [ ] Entscheiden, ob TeachAI als Modul/System **innerhalb** des Agentic-Blox-Vaults geführt wird oder als eigenes System mit eigenem SoT — und entsprechend Backlog/Issues/Change-Packages verorten.
- [ ] Goal-Traceability festlegen (`advances_goal`: family-support | monetisation | wealth | internal-platform).
