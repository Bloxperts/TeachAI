# SDOM — Methodik & Projektartefakte

> **Hinweis:** "SDOM" ist als projektspezifische Methodik vorgegeben, aber nicht öffentlich/standardisiert dokumentiert. Diese Struktur ist ein **Platzhalter-Gerüst**, das die übliche Phasenlogik einer dokumentationsgetriebenen Software-Methodik abbildet. **Bitte mit der definitiven, hauseigenen SDOM-Definition ersetzen/präzisieren** (Phasennamen, Pflichtartefakte, Gates).

Bis zur Präzisierung interpretieren wir SDOM als phasen- und artefaktgetriebenen Lebenszyklus mit folgenden Phasen. Jede Phase hat definierte Eingaben, Artefakte und ein Review-Gate, bevor die nächste Phase beginnt.

| Phase | Zweck | Artefakte (in diesem Repo) |
|---|---|---|
| **S — Specify** | Problem, Ziele, Anforderungen, Scope | `../Konzept.md`, `../Marktanalyse-und-Moat.md`, Anforderungsliste |
| **D — Design** | Architektur, Datenmodell, UX | `architecture.md` (anzulegen), Mockup (`../../mockup/`) |
| **O — Operate/Build** | Implementierung, Test, Betrieb | Code, Test-Strategie, CI |
| **M — Maintain/Measure** | Betrieb, Messung, Iteration | Metriken, Datenschutz-Reviews, Backlog |

> Die Phasenbuchstaben oben sind eine Annahme. Falls SDOM für etwas anderes steht (z. B. "Software Development & Operations Methodology" mit anderen Phasen), hier korrigieren.

## Phasen-Gates (Vorschlag)

- **Gate S→D:** Konzept + Marktanalyse abgenommen, Scope des Prototyps fix.
- **Gate D→O:** Architektur + Datenmodell + Mockup abgenommen, Datenschutz-Architektur dokumentiert.
- **Gate O→M:** Walking Skeleton lauffähig, Tests grün, Pilot-Datenschutz geklärt.

## Offene Punkte zur SDOM-Definition

- [ ] Kanonische Bedeutung der Buchstaben S-D-O-M bestätigen
- [ ] Pflichtartefakte je Phase festlegen
- [ ] Rollen/Verantwortlichkeiten je Phase
- [ ] Definition of Done je Gate
