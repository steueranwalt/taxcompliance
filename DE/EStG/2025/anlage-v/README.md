# Anlage V – Einkünfte aus Vermietung und Verpachtung (VZ 2025)

**Stand:** 2026-12-16
**VZ:** 2025
**Quellen:**

- Anlage V (2025), amtlicher Vordruck (Druck-PDF, Fußzeile «September 2025»), Formular-Management-System der Bundesfinanzverwaltung: <https://www.formulare-bfinv.de/ffw/action/invoke.do?id=034032_25> (Stand: Vordruck 2025, abgerufen 2026-12-16).
- Anleitung zur Anlage V 2025 (auf der FMS-Formularseite verlinkt): <https://www.formulare-bfinv.de/ffw/action/invoke.do?id=034032_25> (Datei «080_Anleitung_Anlage_V_2025.pdf», Stand September 2025, abgerufen 2026-12-16).

## Zweck

Die Anlage V ist je Grundstück bzw. Eigentumswohnung auszufüllen, das **bebaut** vermietet/verpachtet wird (§ 21 EStG). Sie gilt auch, wenn in einem selbst genutzten Haus nur einzelne Räume vermietet werden, und für kurzfristige Vermietung; bei Ferienwohnung/kurzfristiger Vermietung zusätzlich [Anlage V-FeWo](../anlage-v-fewo/README.md). Beteiligungen (Grundstücksgemeinschaften, Fonds), Untervermietung, unbebaute Grundstücke und Rechte gehören in die [Anlage V-Sonstige](../anlage-v-sonstige/README.md). Bei Zusammenveranlagung wird die Anlage gemeinsam ausgefüllt. Rein eigengenutzte Gebäude: keine Anlage V.

## Aufbau (VZ 2025, Zeilen 1–89)

Kopf (Z. 1–3) · Allgemeine Angaben (4–12) · Einnahmen (13–24: Mieten Wohnungen / andere Räume / Angehörige, Umlagen) · Sonstige Einnahmen (25–32) · Werbungskosten (33–84: AfA Gebäude, § 7b, §§ 7h/7i, bewegliche WG, Schuldzinsen, Geldbeschaffung, Renten, Erhaltungsaufwand voll/verteilt/aus Vorjahren 2021–2024, umgelegte/nicht umgelegte Kosten, USt, Sonstiges, Summe, Vorsteuer) · Ermittlung und Zuordnung der Einkünfte (85–86) · Verbilligte Vermietung (87–88) · Zuschüsse zu AHK (89).

## Besonderheiten

- **Kanzleivorgabe Einzelpositionen:** Jede Einnahmen- und jede Werbungskostenzeile ist ein eigenes Feld (Saldo nur als berechnete Summenzeile Z. 15, 18, 31, 32, 83; Z. 85 ist laut Anleitung stets auszufüllen).
- **Direkte vs. verhältnismäßige Zuordnung:** Die Zeilen «verhältnismäßig» nur ausfüllen, wenn Aufwendungen nur teilweise Werbungskosten sind; bei verbilligter Vermietung Aufwendungen voll erfassen und nur Z. 87/88 kürzen (Vordruck/Anleitung).
- **Eine Anlage V je Objekt**; Zuordnung im Kanzlei-Datensatz siehe unten.
- **Kanzlei-Metadatum `zuordnung`:** Im Datensatz-Schema (`anlage-v-2025.schema.json`) gibt es zusätzlich zu den Feld-IDs genau ein Meta-Feld `zuordnung` (Objekt mit `identifikationsnummer` = 11-stellige Steuer-ID der Person, der die Einkünfte zugerechnet werden, und `objekt_bezeichnung`). Die Anlage V wird über diese Steuer-ID zugeordnet. Es ist **kein Vordruckfeld** und steht nicht im Feldkatalog.
- **Mitwirkung / E-Mail:** Der Vordruck enthält weder Angaben zur Mitwirkung bei der Erstellung noch E-Mail-Felder; die Kanzleivorgabe («leer lassen, Korrektur 13.12.2026») greift hier nicht. (Zustellbevollmächtigter betrifft nur ESt 1 D.)
- Pflicht/Bedingung der Felder ist eine Einstufung nach Vordruckaufbau und Anleitung, kein amtliches Merkmal.

## Unverifiziert

Alle Felder sind mit Zeile, Kz und Bezeichnung am amtlichen Vordruck 2025 (FMS 034032_25, Druck-PDF und Seitenbild) belegt (`verifiziert=true`). Folgende Punkte sind **nicht** belegt bzw. nicht modelliert:

- Das unbeschriftete Kz-Feld **25** im Kopf «Allgemeine Angaben» (Seite 1) – Bedeutung weder im Vordruck noch in der Anleitung erläutert, daher nicht als Feld geführt.
- **ERiC-/ELSTER-Feldpfade:** nicht öffentlich dokumentiert, `eric_pfad` = null.
- Zahlenformat der Flächenfelder (m²; ganzzahlig oder dezimal) – als dezimal geführt.
- Ob ELSTER die Summenzeilen (`berechnet=true`) selbst errechnet, ist nur teilweise belegt (die leere FMS-XML-Instanz führt Summenfelder); die Einstufung folgt dem Vordruck («=»). Zeile 85 (Überschuss) ist laut Anleitung «immer auszufüllen» und daher als Eingabefeld geführt.
- Pflicht/Bedingung der Felder ist eine Kanzlei-Einstufung (nur Z. 6 «stets», Z. 85/86 «immer» sind in Vordruck/Anleitung ausdrücklich verlangt).

## Dateien

- [formulardaten-anlage-v-2025.md](formulardaten-anlage-v-2025.md) – Feldkatalog (Markdown)
- [feldkatalog-anlage-v-2025.json](feldkatalog-anlage-v-2025.json) – Feldkatalog (maschinenlesbar, Schema `DE/schemas/erklaerung-feldkatalog.schema.json`)
- [anlage-v-2025.schema.json](anlage-v-2025.schema.json) – JSON Schema für einen Datensatz (ein Objekt)
- [erhebungsliste-anlage-v-2025.json](erhebungsliste-anlage-v-2025.json) / [erhebungsliste-anlage-v-2025.md](erhebungsliste-anlage-v-2025.md) – Angaben und Belege vom Mandanten (je Objekt)
