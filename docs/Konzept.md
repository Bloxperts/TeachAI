# TeachAI — Produktkonzept

> Arbeitstitel. KI-gestützter Assistent für Lehrpersonen.
> Primärmarkt Schweiz (Lehrplan 21), Sekundärmarkt Deutschland.
> Stand: 21.06.2026 · Version 0.1 (Prototyp-Phase)

---

## 1. Vision & Mission

**Vision.** Jede Lehrperson hat eine:n digitale:n Co-Pilot:in, die/der den administrativen und diagnostischen Teil des Unterrichts übernimmt — damit mehr Zeit für die eigentliche Beziehungsarbeit mit den Schüler:innen bleibt.

**Mission.** Wir reduzieren die Vorbereitungs- und Korrekturzeit von Lehrpersonen messbar und machen individuelle Förderung (Binnendifferenzierung) für ganze Klassen praktisch umsetzbar — kompetenzorientiert nach Lehrplan 21, datenschutzkonform, und so einfach, dass es im Schulalltag tatsächlich genutzt wird.

**Leitsatz für die Entwicklung.** Wir bauen das Produkt aus der Perspektive der Lehrperson. Jede Funktion muss eine konkrete Frage einer realen Lehrperson beantworten: *"Was bereite ich morgen vor?"*, *"Wo steht dieses Kind genau?"*, *"Was übe ich als Nächstes mit ihm?"*

---

## 2. Problem

Lehrpersonen in der Schweiz und Deutschland sind chronisch überlastet. Die zwei grössten Zeitfresser sind die **Unterrichtsvorbereitung** (inkl. Differenzierung für unterschiedliche Niveaus) und die **Korrektur und Auswertung** von Tests und Arbeiten. Gleichzeitig fordert der kompetenzorientierte Lehrplan 21 eine **individualisierte Förderung**, die mit 20+ Kindern pro Klasse von Hand kaum leistbar ist.

Konkrete Schmerzpunkte:

- **Differenzierung ist Handarbeit.** Für ein Arbeitsblatt müssen oft drei Niveaus erstellt werden — das skaliert nicht.
- **Auswertung bleibt an der Oberfläche.** Eine Note sagt *dass* ein Kind Schwierigkeiten hat, aber nicht *welcher konkrete Teilschritt* fehlt.
- **Förderung ist reaktiv statt diagnostisch.** Lernschwächen wie LRS/Legasthenie oder Dyskalkulie werden oft spät erkannt.
- **Tools sind fragmentiert.** Lehrpersonen jonglieren Vorbereitungs-Tools (to teach, fobizz), Testsysteme (Mindsteps, Lernpass plus) und Office-Dokumente — ohne durchgängigen Datenfaden vom Test zur Förderung.
- **Berichte kosten Zeit.** Lernberichte, Standortgespräche und Elterngespräche brauchen Belege, die mühsam zusammengetragen werden.

---

## 3. Zielgruppen & Personas

### Primär: Die Klassenlehrperson (Primarstufe / Sek I)
- Unterrichtet mehrere Fächer, kennt ihre Klasse gut, hat wenig Zeit.
- Will: schnell differenzierte Materialien, klare Diagnose pro Kind, fertige Belege fürs Standortgespräch.
- Tech-Affinität: gemischt. Das Tool muss **ohne Schulung** bedienbar sein.

### Sekundär: Die Fachlehrperson (Sek I)
- Unterrichtet ein Fach in vielen Klassen — braucht Skalierung über viele Schüler:innen.
- Will: Aufgabenpools, automatische Auswertung, Klassenübersichten.

### Tertiär: Schulische Heilpädagogik (SHP) / Förderlehrperson
- Arbeitet mit einzelnen Kindern an Lernzielen.
- Will: präzise Stärken-/Schwächen-Profile, evidenzbasierte Übungssequenzen, Verlaufsdokumentation.

### Einkäufer / Entscheider
- **Schulleitung** und **Gemeinde/Kanton** (Volksschule ist kantonal organisiert).
- Will: Datenschutzkonformität, Nachweisbarkeit, Integration in bestehende Systeme, vertretbare Kosten.

> **Wichtig für Go-to-Market:** Nutzer (Lehrperson) ≠ Käufer (Schule/Kanton). Das Produkt muss bottom-up von Lehrpersonen geliebt *und* top-down beschaffbar (Datenschutz, DPA, kantonale Freigabe) sein.

---

## 4. Lösungsüberblick

TeachAI ist eine **durchgängige Plattform vom Unterricht zur Förderung**. Der Kern ist ein geschlossener Lernkreislauf:

```
  Vorbereiten  →  Durchführen/Testen  →  Auswerten  →  Diagnose  →  Individuelle Förderung
        ↑                                                                      │
        └──────────────────────────────────────────────────────────────────────┘
                         (Förderung erzeugt neue, gezielte Aufgaben)
```

Der entscheidende Unterschied zu Einzeltools: **Jede Aufgabe ist mit Lehrplan-21-Kompetenzen und mit diagnostischen Markern verknüpft.** Wenn ein Kind eine Aufgabe löst, lernt das System nicht nur *richtig/falsch*, sondern *welche Teilkompetenz* getroffen wurde. Daraus entstehen automatisch das Stärken-/Schwächen-Profil und der nächste Übungsschritt.

---

## 5. Feature-Set

### 5.1 Unterrichtsvorbereitung
- **Lektionsplaner**: Aus Thema + Stufe + Fach + verfügbarer Zeit generiert das System einen Lektionsverlauf, verknüpft mit Lehrplan-21-Kompetenzen.
- **Material-Generator**: Arbeitsblätter, Aufgaben, Texte — automatisch in **3 Niveaus differenziert** (Grundanforderung / erweitert / Förderung).
- **Text-Leveling**: Beliebige Texte (eigene, URL, PDF) auf das passende Lesealter umschreiben (analog Diffit, aber DE-/CH-Kontext und Lehrplan-21-getaggt).
- **Wiederverwendung**: Persönliche und (später) schulweite Material-Bibliothek.

### 5.2 Tests erstellen & auswerten
- **Test-Builder**: Aufgaben aus dem Pool oder KI-generiert; jede Aufgabe trägt Metadaten (Kompetenz, Schwierigkeit, diagnostischer Marker).
- **Diagnostische Anreicherung**: Übungen können mit Testfragen angereichert werden, die gezielt Teilkompetenzen prüfen — so liefert *Üben* zugleich Diagnosedaten.
- **Auswertung**:
  - Digitale Tests → automatische Auswertung.
  - Papiertests → Foto/Scan + KI-gestützte Erfassung (OCR + Bewertungshilfe; finale Note bleibt bei der Lehrperson).
- **Fehlertyp-Analyse**: Nicht nur Punkte, sondern *Fehlermuster* (z. B. bei Rechtschreibung: Schärfung, Dehnung, Gross-/Kleinschreibung; bei Mathe: Stellenwert, Übertrag).

### 5.3 Lehrplan-21-Mapping & Lernziele pro Schüler:in
- Jede Klasse/jedes Kind hat ein **Kompetenzraster** entlang Lehrplan 21 (Zyklen 1–3).
- Lernziele werden pro Kind gesetzt und der Fortschritt sichtbar gemacht (Ampel/Skala).
- Mapping auf Lehrplan-21-Kompetenzbereiche und Kompetenzstufen; perspektivisch Anschluss an etablierte Skalen (z. B. die Lehrplan-21-orientierte Verortung wie bei Mindsteps/Lernpass).

### 5.4 Schüler:innen-Analyse (das Herzstück)
- **Konkretes Stärken-/Schwächen-Profil** je Fach und Teilkompetenz — nicht "schwach in Deutsch", sondern "sichere Wortebene, unsichere Satzgliederung; Dehnungs-h noch nicht automatisiert".
- **Trend über Zeit**: Entwickelt sich das Kind, stagniert es, fällt es zurück?
- **Vergleich zur Lerngruppe** (intern, nie öffentliches Ranking).
- **Nächster-Schritt-Empfehlung**: konkrete, einzelne Übung/Sequenz für genau diese Lücke (Zone der nächsten Entwicklung).

### 5.5 Frühdiagnostik (LRS, Dyskalkulie, …)
- **Screening-Indikatoren**: Aus laufenden Aufgabendaten werden Auffälligkeitsmuster erkannt (z. B. anhaltende, spezifische Lese-/Rechtschreibmuster), die auf LRS/Legasthenie oder Dyskalkulie *hindeuten könnten*.
- **Wichtige Abgrenzung**: Das System stellt **keine Diagnose**, sondern liefert eine **begründete Frühwarnung** ("Indikatoren beobachtet — vertiefte Abklärung durch Fachperson empfehlenswert"). Es schlägt nächste Schritte vor (SHP einbeziehen, standardisierte Verfahren, Elterngespräch).
- Anlehnung an etablierte Screening-Logik (z. B. BISC-Gedanke der Früherkennung), aber als kontinuierliches, unauffälliges Hintergrund-Signal statt einmaligem Test.

### 5.6 Lernberichte & Kommunikation
- **Automatische Lernberichte** pro Kind, aus echten Belegen (Aufgaben, Trends) — als Entwurf, den die Lehrperson finalisiert.
- **Standortgespräch-/Elterngespräch-Vorbereitung**: Eine Seite mit Stärken, Lücken, Belegen, nächsten Schritten.
- **Mehrsprachige Elternzusammenfassung** (CH: viele Erstsprachen) — Bericht für Eltern verständlich aufbereitet.

### 5.7 Schüler:innen-Verwaltung
- Klassen, Gruppen, Profile pflegen; Übergabe zwischen Lehrpersonen/Schuljahren.
- Rollen: Klassenlehrperson, Fachlehrperson, SHP, Schulleitung — mit abgestuften Berechtigungen.

### 5.8 Weitere Ideen (Backlog / Differenzierung)
- **Selbstständiges Üben für Schüler:innen** (optionaler Schüler-Login) mit adaptivem Aufgabenfluss; Daten fliessen zurück in die Diagnose.
- **Eltern-Mini-Ansicht**: Was kann mein Kind zu Hause üben?
- **Co-Teaching-Modus**: SHP und Klassenlehrperson teilen sich ein Kind-Profil.
- **Sprachen-Brücke**: für DaZ-Kinder (Deutsch als Zweitsprache) angepasste Materialien.
- **"Vertretungsstunde-in-5-Minuten"**: schnell sinnvolle Stunde für eine fremde Klasse.
- **Kompetenz-Heatmap der ganzen Klasse**: Wo hakt es bei vielen? → Stoff nochmals aufgreifen.
- **Integrationsschiene**: Microsoft Teams/Google Classroom, kantonale Logins (Edulog/Educa).

---

## 6. Datenfluss & "warum das einen Unterschied macht"

Der Mehrwert entsteht aus **verknüpften Daten**, nicht aus einem weiteren Generator. Beispiel-Kreislauf für ein Kind:

1. Klasse schreibt Mathe-Test (Builder). Jede Aufgabe ist getaggt (z. B. "Mathematik · Zahl & Variable · Übertrag im Zehnerraum").
2. Auswertung erkennt: Kind X scheitert systematisch an Aufgaben mit Übertrag, nicht an Subtraktion allgemein.
3. Profil von X aktualisiert sich: "Übertrag noch nicht automatisiert".
4. System schlägt eine kurze, gezielte Übungssequenz nur zum Übertrag vor (mit eingebauten Mini-Testfragen).
5. X übt; neue Daten bestätigen Fortschritt → Profil und Lernbericht aktualisieren sich automatisch.
6. Beim Standortgespräch existiert der Beleg bereits.

Das ist der **Moat**: der proprietäre, longitudinale, lehrplan-getaggte Datensatz pro Kind und der geschlossene Test→Förderung-Kreislauf. Mehr dazu in [Marktanalyse-und-Moat.md](./Marktanalyse-und-Moat.md).

---

## 7. Architektur (Prototyp → Produktion)

### 7.1 Prinzipien
- **Privacy by Design** von Anfang an, auch wenn der Prototyp noch ohne echte Schülerdaten arbeitet.
- **Schweizer Datenhaltung** als Standardoption (Hosting in CH/EU).
- **Mensch entscheidet**: KI liefert Vorschläge, die Lehrperson bestätigt. Keine automatisierten Einzelentscheidungen über Kinder.
- **Modular**: Diagnose-Engine, Content-Generator und Datenhaltung sind getrennt austauschbar.

### 7.2 Komponenten (Zielbild)
- **Frontend**: Responsive Web-App (Desktop-first für Vorbereitung/Auswertung, mobil für schnelle Erfassung). Später optional native iOS/Android.
- **Backend/API**: Schüler-, Klassen-, Aufgaben-, Ergebnis-Services.
- **Kompetenz-Graph**: Lehrplan-21-Kompetenzen als verknüpfte Struktur; Aufgaben und Marker hängen daran.
- **Diagnose-Engine**: regelbasiert + ML; erklärt ihre Schlüsse (Explainability ist Pflicht, auch rechtlich).
- **KI-Layer (LLM)**: Generierung von Material, Texten, Berichtsentwürfen. Im Prototyp via API; in Produktion mit DPA, EU/CH-Hosting-Option und ohne Training auf Schülerdaten.
- **Identität & Rollen**: später Anschluss an Edulog (CH) / Schul-SSO.

### 7.3 Prototyp-Scope (bewusst klein)
- Eine Web-App, Demo-Daten, zwei Fächer (Deutsch + Mathematik), Primar + Sek I.
- Echte KI-Generierung für Material und Auswertung als Walking Skeleton.
- **Noch nicht** im Prototyp: produktive Schülerdaten, kantonale Freigabe, SSO.

---

## 8. Datenschutz-Roadmap (Prototyp → datenschutzkonformes Produkt)

Detail in [Datenschutz-Roadmap.md](./Datenschutz-Roadmap.md). Kurzfassung:

- **Schweiz**: Volksschulen sind kantonale öffentliche Organe → es gelten die **kantonalen Datenschutzgesetze** (nicht primär das eidg. DSG). Bearbeitung von Personendaten braucht eine gesetzliche Grundlage; bei hohem Risiko ist eine **Datenschutz-Folgenabschätzung (DSFA)** nötig. Das revidierte **DSG (seit 09/2023)** ist technologieneutral und gilt auch für KI.
- **Deutschland**: **DSGVO** + Landesschulgesetze; besonders strenge Anforderungen an Schülerdaten als Daten von Minderjährigen.
- **Konsequenzen fürs Produkt**: Datenminimierung, Zweckbindung, Transparenz über KI-Logik, Auskunfts-/Widerspruchsrechte, menschliche Überprüfung automatisierter Vorschläge, Auftragsverarbeitungsverträge mit allen Sub-Prozessoren (inkl. LLM-Anbieter), CH/EU-Hosting, klare Löschkonzepte.
- **Prototyp-Regel**: keine echten Schülerdaten; nur synthetische/anonyme Demo-Daten. So bleibt der Prototyp ausserhalb des heiklen Bereichs, während die Architektur bereits konform vorbereitet wird.

---

## 9. Geschäftsmodell (Skizze)

- **Freemium für Lehrpersonen**: Kernfunktionen (Vorbereitung, Material) gratis/günstig, um bottom-up Adoption zu erzeugen (Modell wie fobizz/MagicSchool).
- **Pro-Lizenz** (jährlich, pro Lehrperson) für Auswertung, Diagnose, Berichte.
- **Schul-/Kantonslizenz**: zentrale Verwaltung, SSO, DSFA-Paket, Support, On-Premise-/CH-Hosting-Option. Hier liegt der eigentliche Umsatz.
- **Referenzgrösse Markt**: fobizz ~119 €/Jahr (Tools), MagicSchool ~8.33 $/Lehrperson/Monat (Plus). Preis im CH-Markt eher höher ansetzbar.

---

## 10. Roadmap (grob)

| Phase | Ziel | Inhalt |
|---|---|---|
| **P0 – Prototyp (jetzt)** | Vision erlebbar machen | Klickbares Mockup, Walking Skeleton mit KI-Generierung, Demo-Daten, 2 Fächer |
| **P1 – Pilot** | Mit echten Lehrpersonen testen | Material-Generator + einfache Auswertung, Datenschutz-Grundlage, 3–5 Pilotklassen |
| **P2 – Diagnose-Kern** | Differenzierung & Moat | Kompetenz-Graph, Fehlertyp-Analyse, Stärken/Schwächen-Profile, Förderempfehlungen |
| **P3 – Skalierung CH** | Beschaffbarkeit | Edulog-SSO, kantonale Freigaben, DSFA-Paket, Schullizenz |
| **P4 – DE-Markt** | Sekundärmarkt | DSGVO-Härtung, Länder-Lehrpläne, Schul-Integrationen |

---

## 11. Risiken & offene Fragen

- **Datenschutz/Beschaffung**: kantonale Fragmentierung in der CH ist Hürde *und* Burggraben. Früh mit einem Pilotkanton klären.
- **Diagnose-Verantwortung**: Frühwarnung darf nie als Diagnose missverstanden werden — UX und Recht müssen das sauber trennen.
- **Qualität der KI-Inhalte**: Faktentreue und Lehrplan-Passung müssen geprüft werden (Lehrperson-im-Loop, Review-Mechanik).
- **Adoption**: Lehrpersonen sind tool-müde. Das Produkt muss in der ersten Sitzung Zeit sparen.
- **SDOM-Methodik**: SDOM = *Software Delivery Operating Model* (kanonisch im BloxVault, `030 Areas of Responsibilities/Agentic-Blox/_core/process/SDOM-v0.2.md`, Accepted). TeachAI ist darauf gemappt — siehe [docs/sdom/](./sdom/README.md). Offen: PRD je Modul und Verortung von Backlog/Issues/Change-Packages.

---

*Dieses Dokument ist ein lebendes Konzept und wird iterativ verfeinert.*
