# Marktanalyse & Moat-Strategie

> Stand: 21.06.2026 · Fokus Schweiz (primär) und Deutschland (sekundär).
> Quellenliste am Ende des Dokuments.

---

## 1. Marktüberblick

Der Markt für KI-Tools für Lehrpersonen ist 2025/26 stark in Bewegung. Es lassen sich vier Kategorien unterscheiden, die heute weitgehend **getrennt** existieren:

1. **Content-/Vorbereitungs-Generatoren** (Material, Differenzierung, Lektionsplanung)
2. **Diagnostische Test-/Lernstandssysteme** (adaptive Tests, Kompetenzverortung)
3. **Adaptive Lern-/Tutor-Plattformen** (Schüler:innen üben selbstständig)
4. **Spezialisierte Förder-/Screening-Software** (z. B. LRS/Legasthenie)

Die zentrale Marktlücke: **Niemand verbindet diese vier Schichten durchgängig** zu einem Kreislauf vom Unterricht über die Diagnose bis zur individuellen Förderung — schon gar nicht lehrplan-21-nativ und datenschutzkonform für den Schweizer Markt.

---

## 2. Wettbewerbslandschaft

### 2.1 Content-/Vorbereitungs-Generatoren (DACH)

**fobizz** (DE, stark in CH) — Marktführer im DACH-Raum für Lehrer-KI. Bietet KI-Tools (Chat, Material, PDF-Chat), Fortbildungen, Klassenräume mit Schülerzugang. Starke Position bei **Datenschutz-Compliance** und Schul-tauglichem Zugang. Preis ~119 €/Jahr (Tools), ~179 €/Jahr (inkl. Fortbildung). *Stärke:* Vertrauen, Reichweite, Compliance. *Lücke:* kein durchgängiger Diagnose-/Förderkreislauf pro Kind, keine tiefe longitudinale Schüleranalyse.

**to teach** (DE) — Fokus auf schnelles Erstellen von Arbeitsblättern, Übungen, **Differenzierung** und Stundenideen. *Stärke:* sehr schnelle Materialerzeugung. *Lücke:* Generator, kein Auswertungs-/Diagnosesystem, keine Schülerprofile.

### 2.2 Content-Generatoren (international, als Funktionsmassstab)

**MagicSchool** (US) — De-facto-Enterprise-Standard 2026, 60+ Tools (Lektionsplanung, Tests, IEP, Elternkommunikation), SSO/SIS-Integration, FERPA/COPPA. ~8.33 $/Lehrperson/Monat. *Relevanz:* zeigt das Funktions- und Beschaffungs-Niveau, das ein ernstzunehmendes Produkt erreichen muss — aber US-zentriert (FERPA statt DSG/DSGVO, kein Lehrplan 21).

**Diffit** (US) — Spezialist für **Text-Leveling** und Differenzierung (beliebiger Text/URL/PDF/YouTube → Niveaustufen + Vokabeln + Fragen). Funktionsvorbild für unser Text-Leveling, aber englisch-/US-zentriert.

**Eduaide.ai** (US) — 110+ Ressourcentypen, verankert in didaktischen Frameworks (5E, UDL, Backward Design). *Relevanz:* zeigt die Tiefe didaktischer Fundierung als Differenzierungsmerkmal.

**Khanmigo** (Khan Academy, US) — führender 1:1-KI-Tutor für Schüler:innen, an freie Inhaltsbibliothek gekoppelt. *Relevanz:* Massstab für den (optionalen) Schüler-Übungsmodus.

### 2.3 Schweizer Test-/Lernstandssysteme (etabliert, lehrplan-21-nah)

**Mindsteps** (IBE / Uni Zürich & Twente) — adaptive Aufgabensammlung für Deutsch, Englisch, Französisch, Mathematik, Klasse 3 Primar bis 3. Sek. Aufgaben sind **nach Schwierigkeit und Lehrplan 21 auf einer vertikalen Skala verortet** — sichtbar, wo ein Kind steht. *Stärke:* wissenschaftlich fundierte, lehrplan-getaggte Verortung, kantonal verbreitet. *Lücke:* primär Test-/Aufgabensystem, kein KI-Material-Generator, keine automatische Förderempfehlung im selben Fluss, keine Frühdiagnostik.

**Lernpass plus / Stellwerk / Lernlupe** (Lehrmittelverlag St. Gallen / Zürich) — Lernfördersysteme und adaptive Standortbestimmungen, Lehrplan-21-orientiert. Stellwerk (7/8/9) ist im Sek-Bereich etabliert (Berufswahl/Übertritt). *Stärke:* institutionell verankert, kantonal akzeptiert. *Lücke:* geschlossene, eher statische Systeme; keine generative KI, keine durchgängige Lehrperson-Workbench.

**IQES online** — Plattform für Unterrichts-/Schulqualität, Umsetzung kompetenzorientierten Unterrichts nach Lehrplan 21 (Materialien, Feedbackinstrumente). *Stärke:* breit in Schulen verankert. *Lücke:* eher Qualitäts-/Materialplattform als individuelle Diagnose-Engine.

**evulpo** — KI-gestützte Lernplattform, auf Lehrplan 21 ausgerichtet, ergänzt den Unterricht (eher Schüler-/Lernseite). *Lücke:* Lern-/Nachhilfeseite, nicht die Lehrer-Diagnose-Workbench.

### 2.4 LRS/Legasthenie-Frühdiagnostik & Förderung (DACH)

**Etablierte Verfahren/Tools:** BISC (Bielefelder Screening, Früherkennung im Vorschulalter), schreib.on (standardisierter Online-Rechtschreibtest, Fehlertyp-Analyse über 700+ Wörter), Elfe/Mathis (evidenzbasierte Förderprogramme), diverse LRS-Apps. *Stärke:* fachlich fundiert, etabliert. *Lücke:* **isolierte Einzeltests/-programme** — getrennt vom regulären Unterricht und von der Klassen-Workbench der Lehrperson. Genau hier setzt unser **kontinuierliches Hintergrund-Screening** an: Indikatoren entstehen nebenbei aus dem normalen Üben, nicht aus einem zusätzlichen Sondertest.

---

## 3. Positionierung — die Lücke, die wir besetzen

| Fähigkeit | fobizz / to teach | MagicSchool/Diffit | Mindsteps / Lernpass | LRS-Tools | **TeachAI** |
|---|:--:|:--:|:--:|:--:|:--:|
| KI-Materialgenerierung (DE/CH) | ✅ | ✅ (EN) | ❌ | ❌ | ✅ |
| Automatische Differenzierung | ✅ | ✅ | ❌ | ❌ | ✅ |
| Lehrplan-21-natives Tagging | teilw. | ❌ | ✅ | ❌ | ✅ |
| Test-Auswertung + Fehlertyp-Analyse | teilw. | teilw. | teilw. | ✅ (eng) | ✅ |
| Longitudinales Schüler:innen-Profil | ❌ | ❌ | teilw. | ❌ | ✅ |
| Automatische Förderempfehlung (nächster Schritt) | ❌ | ❌ | ❌ | teilw. | ✅ |
| LRS-/Dyskalkulie-Frühwarnung im Unterrichtsfluss | ❌ | ❌ | ❌ | ❌ (separat) | ✅ |
| Lernberichte aus echten Belegen | ❌ | teilw. | ❌ | ❌ | ✅ |
| CH-Datenschutz / kantonale Beschaffbarkeit | teilw. | ❌ | ✅ | teilw. | ✅ (Ziel) |

**One-liner-Positionierung:** *Die erste lehrplan-21-native Workbench, die Vorbereitung, Auswertung, Diagnose und individuelle Förderung in einem Kreislauf verbindet — gebaut aus der Sicht der Lehrperson und datenschutzkonform für Schweizer Schulen.*

---

## 4. Wo der Moat liegt

Ein einzelner KI-Generator ist **kein** Moat — die LLM-Schicht ist eine Commodity. Verteidigbar wird das Produkt durch fünf sich verstärkende Schichten:

### 4.1 Datenmoat: longitudinaler, lehrplan-getaggter Lerndatensatz
Der eigentliche Burggraben ist der über Jahre wachsende, pro Kind verknüpfte Datensatz aus *Aufgabe → Kompetenz → Fehlermuster → Wirkung der Förderung*. Je länger ein Kind/eine Klasse im System ist, desto präziser die Diagnose und desto besser die Förderempfehlungen. Dieser Datensatz lässt sich nicht von einem Generator-Konkurrenten replizieren und erzeugt hohe Wechselkosten (die Lernhistorie bleibt im System).

### 4.2 Workflow-Moat: geschlossener Kreislauf statt Punktlösung
Wettbewerber lösen je *einen* Schritt (Material *oder* Test *oder* Förderung). Der durchgängige Kreislauf — bei dem Üben automatisch diagnostiziert und Diagnose automatisch die nächste Übung erzeugt — ist als integriertes Erlebnis schwer nachzubauen und bindet die tägliche Routine der Lehrperson.

### 4.3 Compliance-Moat: kantonale Beschaffbarkeit als Eintrittsbarriere
Die Schweizer Fragmentierung (kantonale Datenschutzgesetze, kantonale Freigaben, Edulog-SSO) ist für internationale Anbieter (MagicSchool, Diffit) eine **hohe Hürde**. Wer früh DSFA-Pakete, CH-Hosting und kantonale Referenzen aufbaut, errichtet eine regulatorische Eintrittsbarriere, die US-Player nur langsam überwinden.

### 4.4 Curriculum-Moat: Lehrplan-21-Kompetenzgraph
Ein sauber gepflegter, maschinenlesbarer Kompetenzgraph (Lehrplan 21, Zyklen 1–3, mit Verortung von Aufgaben und diagnostischen Markern) ist aufwendig zu erstellen und wird mit jeder Aufgabe wertvoller. Er ist die gemeinsame "Sprache" aller Features und für DE auf Länder-Lehrpläne erweiterbar.

### 4.5 Vertrauens-/Distributions-Moat
Lehrpersonen empfehlen Tools weiter, wenn sie ihnen vertrauen (Datenschutz) und Zeit sparen. Bottom-up-Adoption + Referenzen aus einem Pilotkanton + Einbindung von SHP/Heilpädagogik erzeugen eine Distributions-Dynamik, die schwer zu kaufen ist.

---

## 5. Strategische Empfehlung

1. **Nicht gegen fobizz/MagicSchool auf "noch ein Generator" konkurrieren.** Generierung ist Tischeinsatz, kein Differenzierer.
2. **Den Kreislauf besitzen.** Investition in den Kompetenzgraph + Diagnose-Engine + Förderempfehlung ist der Hebel.
3. **Schweiz zuerst und tief.** Einen Pilotkanton/Schulträger gewinnen, Datenschutz mustergültig lösen, Referenz bauen — bevor man breit skaliert.
4. **Mit einem fokussierten Keil starten:** Primarstufe Deutsch (LRS-Frühwarnung + Rechtschreib-Fehlertyp-Analyse) und Mathematik (Fehlermuster) sind enge, beweisbare Use-Cases mit klarem Aha-Effekt.
5. **Interoperabel statt feindlich:** Anschluss an bestehende, akzeptierte Systeme (Mindsteps-/Lernpass-Logik, Edulog) senkt Adoptionswiderstand und Beschaffungsangst.

---

## 6. Quellen

- [fobizz – KI-Tools & Fortbildungen für Lehrkräfte](https://fobizz.com/en/)
- [fobizz – Preise & Angebote](https://fobizz.com/de/preise/)
- [Deutsches Schulportal – Welche KI-Tools können Schulen nutzen (fobizz u. a.)](https://deutsches-schulportal.de/unterricht/fobizz-schulki-und-co-welche-ki-tools-koennen-schulen-nutzen/)
- [Lernmarktplatz – KI-Tools für Lehrer im Vergleich](https://lernmarktplatz.de/pages/ki-tools-fuer-lehrer-im-vergleich-angebote-funktionen-erfahrungen)
- [to teach – Interview (lehrer-news.de)](https://www.lehrer-news.de/blog-posts/lehren-und-lernen-im-digitalen-zeitalter-im-interview-mit-felix-weiss-von-to-teach)
- [Forasoft – 7 Best AI Tools for Lesson Plan Generation 2026 (MagicSchool, Diffit, Eduaide, Khanmigo)](https://www.forasoft.com/blog/article/automated-lesson-plan-generation-software)
- [Diffit vs MagicSchool – Comparison 2026](https://www.schoolgpt.app/versus/diffit-vs-magicschool)
- [Edutopia – Differentiating Materials with Diffit](https://www.edutopia.org/video/ai-tool-demo-differentiating-class-materials-with-diffit/)
- [Mindsteps](https://www.mindsteps.ch/)
- [Kanton Aargau Schulportal – Mindsteps](https://www.schulen-aargau.ch/sonderschule/unterricht/pruefen-beurteilen/mindsteps)
- [Lernpass plus (Lehrmittelverlag St. Gallen)](https://lernpassplus.ch/)
- [Lehrmittelverlag St. Gallen – Lernförder- und Testsysteme](https://www.lehrmittelverlag.ch/cms/verlag/verlagsprogramm/lernfoerdersysteme-und-testsysteme/)
- [IQES online](https://www.iqesonline.net/)
- [Lehrplan 21 (offiziell)](https://www.lehrplan21.ch/)
- [Educa – Navigator (Bildungs-Tools CH)](https://navi.educa.ch/)
- [Bundesverband Legasthenie & Dyskalkulie – Förderprogramme](https://www.bvl-legasthenie.de/legasthenie/foerderprogramme.html)
- [LOS – Legasthenie-Software / schreib.on](https://www.los.de/ratgeber-fuer-lrs/legasthenie/legasthenie-software)
- [HfH – Lese-Rechtschreibschwierigkeiten (LRS)](https://www.hfh.ch/institute/institut-fuer-sprache-und-kommunikation/lese-rechtschreibschwierigkeiten-lrs)
- [EDÖB – Datenschutzgesetz ist auf KI direkt anwendbar](https://www.edoeb.admin.ch/de/update-geltendes-datenschutzgesetz-ist-auf-ki-direkt-anwendbar)
- [educa – Rechtliche Auslegeordnung KI im Bildungsbereich (PDF)](https://www.educa.ch/sites/default/files/2024-08/KI%20im%20Bildungsbereich_Rechtliche%20Auslegeordnung_2.pdf)
- [Datenschutzbeauftragter Kanton Zürich – Einsatz von KI in Schulen](https://www.datenschutz.ch/tb/2023/einsatz-von-ki-in-schulen)
- [Eurydice – Germany: Recommendation on AI in school education](https://eurydice.eacea.ec.europa.eu/news/germany-recommendation-action-use-artificial-intelligence-school-education-processes)
