# Anlage V-Sonstige – Weitere Einkünfte aus Vermietung und Verpachtung (VZ 2025)

**Stand:** 2026-12-16
**VZ:** 2025
**Quellen:**

- Anlage V-Sonstige (2025), amtlicher Vordruck (Druck-PDF, Fußzeile «September 2025»), Formular-Management-System der Bundesfinanzverwaltung: <https://www.formulare-bfinv.de/ffw/action/invoke.do?id=034032s_25> (Stand: Vordruck 2025, abgerufen 2026-12-16).
- Anleitung zur Anlage V 2025 (enthält die Erläuterungen zu den Zeilen 31–38 der Anlage V-Sonstige): <https://www.formulare-bfinv.de/ffw/action/invoke.do?id=034032_25> (Datei «080_Anleitung_Anlage_V_2025.pdf», Stand September 2025, abgerufen 2026-12-16).

## Zweck

Ergänzt die [Anlage V](../anlage-v/README.md) für weitere Einkünfte aus Vermietung und Verpachtung (§ 21 EStG): Einkünfte aus **Beteiligungen** (Grundstücks- oder Erbengemeinschaften, geschlossene Immobilienfonds, Bauherren-/Erwerbsgemeinschaften, laut gesonderter und einheitlicher Feststellung; Z. 4–29, 39), **Untervermietung** von gemieteten Räumen (Z. 31), **unbebaute Grundstücke**, anderes unbewegliches Vermögen, Sachinbegriffe und **Rechte** (Z. 32–36), vereinnahmte **Prozess- und Verzugszinsen** (Z. 37) sowie Einkünfte mit **ermäßigter Besteuerung** nach § 34 Abs. 1 EStG (Z. 38). Bei Zusammenveranlagung gemeinsam auszufüllen.

## Aufbau (VZ 2025, Zeilen 1–39)

Kopf (Z. 1–3) · Anteile an festgestellten Einkünften Person A (4–16) und Person B (17–29) · W-IdNr (30) · Untervermietung (31) · unbebaute Grundstücke, anderes unbewegliches Vermögen, Sachinbegriffe, Rechte, Summe (32–36) · Prozess- und Verzugszinsen (37) · § 34 EStG (38) · Steuerstundungsmodelle § 15b EStG (39).

## Besonderheiten

- Spalten Person A / Person B sind getrennte Felder. Die Bezeichnung der Zeilen 31–39 ist je Zeile ein gemeinsames Textfeld.
- Die Summe Z. 36 (Kz 852/853) ist berechnet. Einkünfte aus Feststellungen werden aus dem Feststellungsbescheid übernommen.
- Einnahmen-/Werbungskostenzeilen gibt es in diesem Vordruck nicht; die Kanzleivorgabe «Einzelpositionen» greift nur dort, wo der Vordruck Einzelzeilen fragt (hier: je Art der Einkünfte).
- **Kanzlei-Metadatum `zuordnung`** (Steuer-ID Person A, optional Person B, Objektbezeichnung) ist kein Vordruckfeld; es steht im Datensatz-Schema zusätzlich zu den Feld-IDs.
- Mitwirkung/E-Mail: im Vordruck nicht vorhanden.

## Unverifiziert

Alle Felder sind mit Zeile, Kz (soweit aufgedruckt) und Bezeichnung am amtlichen Vordruck 2025 (FMS 034032s_25) belegt (`verifiziert=true`). Nicht belegt:

- Das unbeschriftete Kz-Feld **25** (Seite 1 oben, neben «Anteile an Einkünften laut gesonderter und einheitlicher Feststellung aus») – Bedeutung nicht amtlich erläutert, nicht als Feld geführt.
- **ERiC-/ELSTER-Feldpfade:** nicht öffentlich, `eric_pfad` = null.
- Die Anleitung zur Anlage V (080) ordnet nur die Zeilen 31–38 der Anlage V-Sonstige zu und enthält keine zeilenweise Erläuterung der Anlage V-Sonstige; Pflicht-/Bedingungsangaben sind Kanzlei-Einstufung.
- Ob Zeilen 6, 9, 13, 16 usw. Verluste (negative Beträge) zulassen, ist am Vordruck nicht ausgewiesen; negative Werte sind in den Einkünftefeldern zugelassen (sinnvoll für Einkünfte, nicht amtlich belegt).

## Dateien

- [formulardaten-anlage-v-sonstige-2025.md](formulardaten-anlage-v-sonstige-2025.md)
- [feldkatalog-anlage-v-sonstige-2025.json](feldkatalog-anlage-v-sonstige-2025.json)
- [anlage-v-sonstige-2025.schema.json](anlage-v-sonstige-2025.schema.json)
- [erhebungsliste-anlage-v-sonstige-2025.json](erhebungsliste-anlage-v-sonstige-2025.json) / [erhebungsliste-anlage-v-sonstige-2025.md](erhebungsliste-anlage-v-sonstige-2025.md)
