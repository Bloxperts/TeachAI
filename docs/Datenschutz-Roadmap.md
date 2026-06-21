# Datenschutz-Roadmap

> Vom datenschutz-unkritischen Prototyp zum konformen Produkt für CH & DE.
> Stand: 21.06.2026. **Kein Rechtsgutachten** — Grundlage für die Abklärung mit Fachjurist:innen und der/dem zuständigen Datenschutzbeauftragten.

---

## 1. Grundsatz

Im Prototyp ist Datenschutz "noch nicht massgeblich" (keine echten Schülerdaten). Trotzdem bauen wir die Architektur **von Beginn an konform** (Privacy by Design), damit der Übergang zum Produkt kein Rebuild wird.

**Prototyp-Regel (verbindlich):** Es werden **ausschliesslich synthetische / anonyme Demo-Daten** verwendet. Keine realen Namen, keine realen Leistungsdaten realer Kinder. Damit bleibt der Prototyp ausserhalb des regulierten Bereichs.

---

## 2. Rechtsrahmen Schweiz (Primärmarkt)

- **Zuständigkeit:** Die Volksschule ist **kantonal** organisiert. Schulen sind kantonale öffentliche Organe → primär gelten die **kantonalen Datenschutzgesetze** (z. B. IDG ZH), nicht in erster Linie das eidgenössische DSG.
- **Revidiertes DSG (in Kraft seit 09/2023):** technologieneutral → gilt auch für KI-gestützte Datenbearbeitung.
- **Gesetzliche Grundlage:** Bearbeitung von Personendaten durch Schulen ist nur zulässig, wenn eine gesetzliche Grundlage besteht (Grundsatz der Rechtmässigkeit).
- **Datenschutz-Folgenabschätzung (DSFA):** bei Bearbeitungen mit hohem Risiko (z. B. Profiling von Kindern, Diagnose-Indikatoren) erforderlich.
- **Transparenz & Kontrolle:** Zweck, Funktionsweise und Datenquellen KI-gestützter Bearbeitungen sind offenzulegen. Betroffene können automatisierten Bearbeitungen widersprechen und menschliche Überprüfung verlangen.
- **Verbotenes:** kein Social Scoring, keine flächendeckende biometrische Echtzeit-Erkennung.
- **Ausblick:** Bundesrat übernimmt die KI-Konvention des Europarats; konkrete Umsetzungsvorschläge erst ab Ende 2026 in Vernehmlassung → Rechtslage entwickelt sich, Architektur flexibel halten.

## 3. Rechtsrahmen Deutschland (Sekundärmarkt)

- **DSGVO** + **Landesschulgesetze/Landesdatenschutzgesetze** (Schulrecht ist Ländersache).
- Schülerdaten sind Daten **Minderjähriger** → erhöhtes Schutzniveau; Einwilligung/Elternrechte beachten.
- Art. 22 DSGVO: keine ausschliesslich automatisierten Entscheidungen mit erheblicher Wirkung über Personen → **Mensch-im-Loop ist Pflicht**.
- Auftragsverarbeitung (Art. 28) mit allen Sub-Prozessoren, inkl. LLM-Anbieter.

---

## 4. Technische & organisatorische Massnahmen (Zielbild Produkt)

| Bereich | Massnahme |
|---|---|
| **Datenminimierung** | Nur erheben, was für Diagnose/Förderung nötig ist; Pseudonymisierung wo möglich. |
| **Zweckbindung** | Schülerdaten ausschliesslich für pädagogische Zwecke; **kein** Training öffentlicher Modelle mit Schülerdaten. |
| **Hosting** | CH/EU-Hosting als Standard; Option für kantonsspezifische Anforderungen. |
| **LLM-Schicht** | DPA mit Anbieter, EU/CH-Region, Zero-Retention-Modus, keine Trainingsnutzung von Eingaben. |
| **Mensch-im-Loop** | KI liefert Vorschläge; Lehrperson entscheidet. Diagnose-Indikatoren sind **Frühwarnung, keine Diagnose**. |
| **Explainability** | Diagnose-Engine erklärt ihre Schlüsse nachvollziehbar (rechtlich + pädagogisch nötig). |
| **Rollen & Zugriff** | Abgestufte Rechte (Klassenlehrperson, Fachlehrperson, SHP, Schulleitung); Need-to-know. |
| **Betroffenenrechte** | Auskunft, Berichtigung, Löschung, Widerspruch technisch umgesetzt. |
| **Löschkonzept** | Aufbewahrungsfristen je Datenart; automatische Löschung nach Schuljahr/Austritt. |
| **Identität** | Anschluss an Edulog (CH-Bildungs-SSO) statt eigener Schüler-Accounts wo möglich. |
| **Audit** | Protokollierung sensibler Zugriffe; regelmässige Sicherheitsprüfung. |

---

## 5. Roadmap-Schritte

1. **P0 (Prototyp):** synthetische Daten, Datenschutz-Architekturprinzipien dokumentiert, keine Produktivdaten.
2. **P1 (Pilot):** DSFA-Entwurf, Verträge (AVV/DPA), Einwilligungs-/Informationskonzept, CH-Hosting, Pilot mit *einer* Schule unter Begleitung der/des kantonalen Datenschutzbeauftragten.
3. **P2:** Härtung Diagnose-Engine (Explainability, Bias-Prüfung bei Frühwarn-Indikatoren), Löschautomatik.
4. **P3 (CH-Skalierung):** kantonale Freigaben, Edulog-SSO, DSFA-Paket je Kanton als Beschaffungs-Asset.
5. **P4 (DE):** DSGVO-Härtung, Länder-spezifische Anpassung, AVV-Standards.

---

## 6. Quellen

- [EDÖB – DSG ist auf KI direkt anwendbar](https://www.edoeb.admin.ch/de/update-geltendes-datenschutzgesetz-ist-auf-ki-direkt-anwendbar)
- [educa – Rechtliche Auslegeordnung KI im Bildungsbereich (PDF)](https://www.educa.ch/sites/default/files/2024-08/KI%20im%20Bildungsbereich_Rechtliche%20Auslegeordnung_2.pdf)
- [Datenschutzbeauftragter Kanton Zürich – Einsatz von KI in Schulen](https://www.datenschutz.ch/tb/2023/einsatz-von-ki-in-schulen)
- [Eurydice – Germany: Recommendation on AI in school education](https://eurydice.eacea.ec.europa.eu/news/germany-recommendation-action-use-artificial-intelligence-school-education-processes)
