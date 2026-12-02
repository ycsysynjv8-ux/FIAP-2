---
modul: P1
titel: Projektmanagement und Vorgehensmodelle
bereich: Projekt
reihenfolge: 34
dauer: 120
status: neu
sicherheit: 0
zuletzt:
berufsschule: GiD · LF6 LS6.2 (Projektmanagement, DIN 69901, SMART+, Lasten-/Pflichtenheft, Risikoanalyse, Kostenplanung, Project Canvas) · SuD · LF5 LS5.3 (Wasserfall, Scrum, Lastenheft) · Evp-CPS · LF7 LS7.1 (Handlungszyklus, Lasten-/Pflichtenheft)
tags:
  - ap1/modul
  - ap1/projekt
---
# P1 · Projektmanagement und Vorgehensmodelle

> [!abstract] Überblick
> **Bereich:** [[Übersicht Projekt und Service]]
> **Dauer:** ca. 2 h · **Prüfungsrelevanz:** ★★★ – das AP1-Szenario ist fast immer ein kleines IT-Projekt
> **Voraussetzungen:** keine · **Danach:** [[P2 Netzplan und Zeitplanung]]
> **Berufsschule:** GiD LF6 LS6.2 (Projektmanagement komplett) · SuD LF5 LS5.3 (Wasserfallmodell vs. Scrum, Lastenheft) · Evp-CPS LF7 LS7.1 (vollständige Handlung, Lasten-/Pflichtenheft)

## Lernziele
- [ ] Ich kann Merkmale eines Projekts nennen und das magische Dreieck erklären.
- [ ] Ich kann Ziele SMART formulieren und Lastenheft und Pflichtenheft unterscheiden.
- [ ] Ich kann Projektphasen und Planungswerkzeuge (PSP, Gantt, Meilensteine) anwenden.
- [ ] Ich kann Stakeholder- und Risikoanalyse durchführen.
- [ ] Ich kann Wasserfall, V-Modell, Scrum und Kanban vergleichen und begründet auswählen.

## Worum geht es?
„Die Firma zieht um, 40 Arbeitsplätze müssen in drei Wochen im neuen Gebäude laufen.“ – „Die Buchhaltung bekommt eine neue Software.“ Solche Vorhaben sind **Projekte**. Ohne Planung laufen sie aus dem Ruder: zu spät, zu teuer, und am Ende fehlt die Hälfte. Projektmanagement liefert die Werkzeuge, und in der AP1 wirst du sie am Szenario anwenden.

---

## 1. Was ist ein Projekt
Ein Vorhaben mit den Merkmalen (DIN 69901):
- **Einmaligkeit** (kein Routinevorgang)
- **zeitliche Begrenzung** (Start und Ende)
- **klares Ziel**
- **begrenzte Ressourcen** (Budget, Personal, Material)
- **eigene Projektorganisation**, oft fachübergreifend
- **Komplexität und Risiko**

### Magisches Dreieck

<!-- abb:magisches-dreieck -->
![[magisches-dreieck.svg]]
*Abb.: Das magische Dreieck*

**Leistung/Qualität – Zeit – Kosten** hängen voneinander ab: Soll mehr Qualität in derselben Zeit geliefert werden, steigen die Kosten; wird das Budget gekürzt, leidet Zeit oder Umfang. Ein Projekt muss hier bewusst Prioritäten setzen.

### SMART-Ziele
In der Berufsschule oft als **SMART+** (mit dem Zusatz **lösungsneutral**):

| | Bedeutung | schlecht | gut |
|---|---|---|---|
| **S**pezifisch | konkret, eindeutig | „bessere IT“ | „alle 40 Arbeitsplätze der Verwaltung auf Windows 11 umstellen“ |
| **M**essbar | überprüfbar | „schneller“ | „Anmeldezeit unter 30 Sekunden“ |
| **A**ttraktiv/akzeptiert/ausführbar | von Beteiligten getragen | | mit der Abteilung abgestimmt |
| **R**ealistisch | erreichbar | „in 2 Tagen“ | „mit 2 Technikern in 3 Wochen“ |
| **T**erminiert | fester Termin | „bald“ | „bis 31.03.“ |
| **+** lösungsneutral | gibt das **Ziel** vor, nimmt keinen Lösungsweg vorweg | „Backup auf Bandlaufwerk X“ | „Wiederherstellung innerhalb von 4 Stunden sichern“ |

---

## 2. Lastenheft und Pflichtenheft
| | **Lastenheft** | **Pflichtenheft** |
|---|---|---|
| erstellt von | **Auftraggeber** (Kunde) | **Auftragnehmer** (Dienstleister) |
| beschreibt | **WAS** und **WOFÜR** – Anforderungen aus Kundensicht (Wunschkatalog) | **WIE** und **WOMIT** – konkrete technische Umsetzung |
| Normen | DIN 69901-5 / VDI/VDE 3694 | DIN 69901-5 / VDI/VDE 3694 |
| Inhalt | Ist-Zustand, Soll-Zustand, **Muss-/Wunsch-/Abgrenzungskriterien** (bzw. Muss/Soll/Kann), Rahmenbedingungen, Abnahmekriterien | Lösungskonzept, Technik, Zeitplan, Kosten, Tests, Abnahmeverfahren |
| Zeitpunkt & Verbindlichkeit | Grundlage für Anfrage/Ausschreibung | nach Auftragsvergabe, vom Auftraggeber **geprüft und freigegeben** → **juristische Vertragsgrundlage** für Umsetzung und **Abnahme** (insbesondere beim Werkvertrag) |

**Zielbestimmung:** **Musskriterien** (zwingend zu erfüllen) · **Wunschkriterien** (möglichst umsetzen) · **Abgrenzungskriterien** (was bewusst **nicht** zum Projektumfang gehört – schützt vor späterem Streit).

**Anforderungen erheben:** Interviews, Beobachtung, Thinking-Aloud (Nutzer denkt laut bei der Arbeit), Fragebögen, Dokumentenanalyse, Workshops. **Funktionale** Anforderungen (was das System tun soll) vs. **nicht-funktionale** (Leistung, Sicherheit, Bedienbarkeit, Datenschutz).

---

## 3. Phasen und Planung

### Klassische Projektphasen (Vier-/Fünf-Phasen-Modell)
1. **Initialisierung** *(oft Teil der Definition)*: Idee, Auftrag, Ziele, Machbarkeit
2. **Definition:** *Ob* machbar? Anforderungen (**Lastenheft → Pflichtenheft**), Projektauftrag, Organisation, erste Risikoanalyse
3. **Planung:** *Wie?* Aufgaben (PSP), Termine (Netzplan/Gantt), Ressourcen, Kosten, Risikoanalyse
4. **Realisierung / Durchführung & Steuerung:** Umsetzung, **Soll-Ist-Vergleich**, Gegensteuern, Statusberichte
5. **Abschluss:** **Abnahme** (Abnahmeprotokoll), Übergabe, Dokumentation, Evaluation / Lessons Learned

> [!tip] Vier-Phasen-Modell ≠ Wasserfallmodell
> Beide werden oft als Treppe gezeichnet, gliedern aber Unterschiedliches: Das **Vier-Phasen-Modell** ist ein **Projektphasenmodell** zur Steuerung des gesamten Projekts (mit Meilensteinen/Go-No-Go-Entscheidungen für jede Projektart). Das **Wasserfallmodell** ist ein **Vorgehensmodell** zur Herstellung des Produkts (z. B. Software) und läuft inhaltlich *innerhalb* der Realisierungsphase ab.

Die **vollständige Handlung** aus der Berufsschule passt dazu: **Informieren → Planen → Entscheiden → Ausführen → Kontrollieren → Bewerten**.

### Planungswerkzeuge
| Werkzeug | Zweck |
|---|---|
| **Projektstrukturplan (PSP)** | Zerlegung des Projekts in **Teilaufgaben** und **Arbeitspakete** (hierarchisch, als Baum) – vollständiger Überblick über alle Aufgaben |
| **Arbeitspaket** | kleinste Planungseinheit mit Verantwortlichem, Aufwand, Dauer, Ergebnis |
| **Gantt-Diagramm (Balkenplan)** | Vorgänge als Balken auf einer **Zeitachse**, Abhängigkeiten, Meilensteine – anschaulich für Termine und Fortschritt |
| **Netzplan** | Abhängigkeiten, frühest/spätest mögliche Termine, **Puffer**, **kritischer Pfad** → [[P2 Netzplan und Zeitplanung]] |
| **Meilenstein** | Ereignis **ohne Dauer**, markiert einen wichtigen Zwischenstand (z. B. „Hardware geliefert“) – Prüfpunkt |
| **Ressourcenplan** | wer arbeitet wann woran, Engpässe erkennen |
| **Kostenplan** | **Kostenschätzung** auf Basis des PSP: `Σ (Arbeitspaket: Dauer × Stundensatz) + Fremdleistungen + Material/Lizenzen = Selbstkosten`; `+ Gewinn = Projektgesamtkosten` |
| **Project Canvas** | kompakte Projektübersicht auf einer Seite (Ziel, Rahmen/Abgrenzung, Meilensteine, Erfolgskriterien, Team, Stakeholder, Ressourcen, Risiken) |

```mermaid
gantt
  title Beispiel: Arbeitsplatz-Rollout (Balkenplan)
  dateFormat YYYY-MM-DD
  axisFormat %d.%m.
  section Planung
  Anforderungen aufnehmen     :a1, 2026-03-02, 3d
  Angebote vergleichen        :a2, after a1, 2d
  section Umsetzung
  Hardware bestellen/liefern  :a3, after a2, 5d
  Image erstellen             :a4, after a2, 3d
  Installation                :a5, after a3, 3d
  Meilenstein Geräte bereit   :milestone, m1, after a5, 0d
  section Abschluss
  Schulung + Übergabe         :a6, after a5, 2d
```

### Stakeholder und Risiken
**Stakeholder** = alle, die vom Projekt betroffen sind oder es beeinflussen (Geschäftsführung, Nutzer, Betriebsrat, Datenschutzbeauftragter, Lieferanten, Kunden). **Stakeholderanalyse:** Interesse und Einfluss bewerten → Einbindung/Kommunikation planen (z. B. Betriebsrat bei Überwachungsfunktionen einbinden).

**Risikoanalyse (6 Schritte):** Risiken **identifizieren** → **Ursachen** klären → **Schadensausmaß** schätzen → **Eintrittswahrscheinlichkeit** schätzen → **bewerten** (Risikomatrix: **Schadenshöhe × Eintrittswahrscheinlichkeit**) → **Maßnahmen** und Verantwortliche festlegen.
**Maßnahmenarten:** **vermeiden** (Ursache ausschließen) · **vermindern** (Wahrscheinlichkeit senken) · **begrenzen** (Schaden eindämmen) · **abwälzen/übertragen** (z. B. Versicherung, Vertragsstrafe) · **überwachen/akzeptieren**.

| Risiko | W | A | Maßnahme |
|---|---|---|---|
| Lieferverzug der Hardware | mittel | hoch | frühzeitig bestellen, Zweitlieferant, Pufferzeit |
| Mitarbeiter krank | mittel | mittel | Vertretung, Dokumentation |
| Datenverlust bei Migration | gering | sehr hoch | Vollsicherung vorher, Test-Migration |

---

## 4. Vorgehensmodelle

### Wasserfallmodell
Phasen **nacheinander**, jede Phase wird mit einem Ergebnisdokument abgeschlossen, bevor die nächste beginnt (Analysieren → Spezifizieren/Lastenheft → Entwerfen → Realisieren und Testen → Übergeben und Nutzen). Das **erweiterte Wasserfallmodell** erlaubt den Rücksprung in die **unmittelbar vorhergehende Phase**, bleibt aber ein **lineares** (kein iteratives) Modell.
- **Vorteile:** klare Struktur, gut planbar, Meilensteine, gute Dokumentation
- **Nachteile:** unflexibel bei Änderungen, Fehler aus frühen Phasen fallen spät auf, Kunde sieht Ergebnis erst am Ende
- **passt, wenn:** Anforderungen klar und stabil sind (z. B. Netzwerkverkabelung, Hardware-Rollout)

### V-Modell
Erweiterung des Wasserfalls: Jeder Entwicklungsphase steht eine **Testphase** gegenüber (Anforderungen ↔ Abnahmetest, Systementwurf ↔ Systemtest, Komponentenentwurf ↔ Unit-Test). Betont Qualitätssicherung; im öffentlichen Bereich verbreitet (V-Modell XT).

### Agile Vorgehensweisen – Scrum
Iterativ und inkrementell: In kurzen Zyklen (**Sprints**, 1–4 Wochen) entsteht jeweils ein nutzbares Teilergebnis (**Inkrement**). Grundlage: **Agiles Manifest** (Individuen und Interaktionen, funktionierende Software, Zusammenarbeit mit dem Kunden, Reagieren auf Veränderung).

| Scrum | |
|---|---|
| **Rollen** | **Product Owner** (vertritt den Kunden, verwaltet und priorisiert das Product Backlog) · **Scrum Master** (sorgt für den Prozess, beseitigt Hindernisse, coacht) · **Developers** (selbstorganisiertes Team, setzt um) |
| **Events** | **Sprint** · **Sprint Planning** (Was schaffen wir im Sprint?) · **Daily Scrum** (täglich max. 15 min: Fortschritt, Hindernisse) · **Sprint Review** (Ergebnis dem Kunden zeigen, Feedback) · **Sprint Retrospektive** (Zusammenarbeit verbessern) |
| **Artefakte** | **Product Backlog** (priorisierte Anforderungen, oft als User Stories: „Als … möchte ich …, damit …“) · **Sprint Backlog** · **Inkrement** |

- **Vorteile:** flexibel bei sich ändernden Anforderungen, frühes Kundenfeedback, frühe nutzbare Ergebnisse, Transparenz
- **Nachteile:** Gesamtkosten und -termin schwerer planbar, hohe Beteiligung des Kunden nötig, Disziplin im Team erforderlich
- **passt, wenn:** Anforderungen unklar sind oder sich ändern (Softwareentwicklung, Apps)

<!-- abb:scrum -->
```mermaid
flowchart LR
  PB[Product Backlog] --> SP[Sprint Planning]
  SP --> SB[Sprint Backlog]
  SB --> SPR["Sprint (1–4 Wochen)<br/>mit Daily Scrum"]
  SPR --> INK[Inkrement]
  INK --> REV[Sprint Review]
  REV --> RET[Retrospektive]
  RET -->|nächster Sprint| SP
  REV -.->|Feedback| PB
```
*Abb.: Der Scrum-Zyklus*

### Kanban
Visualisierung des Arbeitsflusses auf einem **Board** (Spalten z. B. *To Do – In Arbeit – Review – Fertig*), **WIP-Limits** (begrenzte Anzahl gleichzeitig laufender Aufgaben), kontinuierlicher Fluss statt Sprints. Gut für Support- und Wartungsteams.

> [!question]- Kurz nachgedacht: Wasserfall oder Scrum für die Einführung einer neuen Kunden-App, deren Funktionen die Marketingabteilung noch nicht genau kennt?
> **Scrum**: Die Anforderungen sind unklar und ändern sich. Nach jedem Sprint sieht das Marketing ein nutzbares Zwischenergebnis und kann nachsteuern. Für den Aufbau der Serverinfrastruktur mit festen Anforderungen wäre dagegen ein klassisches Vorgehen sinnvoll – Mischformen (hybrid) sind üblich.

---

## 5. Projektabschluss und Dokumentation
- **Abnahme** mit **Abnahmeprotokoll** (Prüfung gegen Pflichtenheft/Abnahmekriterien, festgestellte Mängel, Unterschriften) – rechtlich wichtig beim Werkvertrag (Gefahrübergang, Beginn der Gewährleistung)
- **Übergabe** an den Betrieb, **Einweisung/Schulung** der Nutzer
- **Dokumentation:** Technik (Netzplan, Konfigurationen, Passwörter sicher hinterlegt), Benutzeranleitung, Projektbericht
- **Lessons Learned:** Was lief gut, was schlecht? → Wissen für künftige Projekte
- Nachkalkulation: Soll-Ist-Vergleich von Kosten und Zeit

---

> [!warning] Typische Fehler in Prüfungen
> - Lastenheft und Pflichtenheft vertauschen (Lastenheft = Auftrag**geber**).
> - Ziele unkonkret formulieren („das Netzwerk verbessern“).
> - Meilensteinen eine Dauer geben.
> - Scrum-Rollen verwechseln: Der **Product Owner** priorisiert, der **Scrum Master** ist kein Projektleiter.
> - Agil als „ohne Planung“ darstellen.

### Ergänzung: Spiralmodell (Boehm)
Iteratives, risikogetriebenes Modell in mehreren Windungen mit je vier Quadranten: **1. Ziele, Alternativen & Rahmenbedingungen festlegen → 2. Risiken analysieren und reduzieren (Prototyp) → 3. Entwickeln und verifizieren → 4. Review mit Auftraggeber (Go/No-Go) und Planung des nächsten Umlaufs**. Darstellung: **Radius = kumulierte Kosten**, **Winkel = Fortschritt im Zyklus**. Besonders für große, riskante Projekte; hoher Management- und Dokumentationsaufwand.

### Ergänzung: Probleme analysieren und Lösungsalternativen bewerten
Vorgehen: **Problem beschreiben → Alternativen entwickeln → bewerten** (z. B. Nutzwertanalyse, Kosten, Termin, Risiko) **→ entscheiden → umsetzen und kontrollieren** (Soll-Ist-Vergleich). Ohne klar beschriebenes Problem sind Alternativen nicht vergleichbar.

## Verwandte Themen
- [[P2 Netzplan und Zeitplanung]] – Zeitplanung mit Netzplan
- [[W4 Verträge und Kaufvertragsstörungen]] – Werkvertrag und Abnahme
- [[S8 UML und Softwareentwurf]] – Anforderungen modellieren

## Zusammenfassung
- Projekt: einmalig, befristet, Ziel, begrenzte Ressourcen; ==🟡magisches Dreieck Leistung–Zeit–Kosten==.
- SMART-Ziele; ==🔴Lastenheft (WAS, Auftraggeber) vs. Pflichtenheft (WIE, Auftragnehmer)==.
- Phasen: Initialisierung, Definition, Planung, Durchführung, Abschluss (Abnahmeprotokoll, Lessons Learned).
- Werkzeuge: PSP (Arbeitspakete), Gantt, Netzplan, Meilensteine, Stakeholder- und Risikoanalyse.
- Wasserfall/V-Modell: stabil, planbar · Scrum: iterativ, flexibel (PO, SM, Developers; Sprint, Daily, Review, Retro) · Kanban: Board, WIP-Limits.

## Selbstcheck
```dataviewjs
await dv.view("AP1/99 System/views/quiz", { modul: "P1" })
```

**Weitere Aufgaben:** [[Aufgaben Projekt und Service#P1 Projektmanagement und Vorgehensmodelle]] · **Karteikarten:** [[Karten Projekt und Service]]

## Einschätzung
```dataviewjs
await dv.view("AP1/99 System/views/selbstcheck")
```

---
← [[W6 Markt, Marketing und Kostenrechnung]] · Weiter: [[P2 Netzplan und Zeitplanung]] →
