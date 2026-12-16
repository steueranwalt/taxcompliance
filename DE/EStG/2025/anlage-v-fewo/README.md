# Anlage V-FeWo – Ferienwohnungen und kurzfristige Vermietung (VZ 2025)

**Stand:** 2026-12-16
**VZ:** 2025
**Quellen:**

- Anlage V-FeWo (2025), amtlicher Vordruck (Druck-PDF, Fußzeile «September 2025»), Formular-Management-System der Bundesfinanzverwaltung: <https://www.formulare-bfinv.de/ffw/action/invoke.do?id=034032f_25> (Stand: Vordruck 2025, abgerufen 2026-12-16).
- Anleitung zur Anlage V-FeWo 2025 (auf der FMS-Formularseite verlinkt): <https://www.formulare-bfinv.de/ffw/action/invoke.do?id=034032f_25> (Datei «081_Anleitung_Anlage_V-FeWo_2025.pdf», Stand September 2025, abgerufen 2026-12-16).

## Zweck

Zusatzvordruck **zur Anlage V** (siehe [Anlage V](../anlage-v/README.md)): Wer Ferienwohnungen/Ferienhäuser vermietet oder Objekte kurzfristig vermietet (z. B. über Internet-Plattformen), reicht die Anlage V-FeWo zusätzlich zur Anlage V ein. Sie fragt die Nutzungsdaten ab (Selbstnutzung, Vermietungs-, Leerstands- und ortsübliche Vermietungstage); die Einnahmen und Werbungskosten stehen in der Anlage V. Hintergrund ist die Prüfung der Einkünfteerzielungsabsicht (Anleitung verweist auf BMF-Schreiben vom 8. Oktober 2004, BStBl I S. 933). Eine Anlage V-FeWo umfasst bis zu 4 Wohnungen.

## Aufbau (VZ 2025, Zeilen 1–43)

Kopf (Z. 1–3) · vier gleich aufgebaute Blöcke (Z. 4–13, 14–23, 24–33, 34–43): Zuordnung zur Anlage V (lfd. Nr., Aktenzeichen, Bezeichnung, Wohnfläche), Angaben zur Nutzung (Selbstnutzung, Tage), Angaben bei ausschließlicher Vermietung an wechselnde Feriengäste (ortsübliche Vermietungstage, Vermittler, Nähe, weitere Ferienwohnungen).

## Besonderheiten

- Der Vordruck trägt keine Kennzahlen; Feld-IDs lauten `z<zeile>_<slug>`.
- Je Wohnung ein Block; der Datensatz bleibt flach (Feld-IDs je Zeile eindeutig). Erhebung wiederholbar je Ferienwohnung.
- **Kanzlei-Metadatum `zuordnung`** (Steuer-ID, Objektbezeichnung) ist kein Vordruckfeld und steht im Datensatz-Schema zusätzlich zu den Feld-IDs; Zuordnung zur Anlage V über die lfd. Nr. (Z. 4/14/24/34).
- Mitwirkung/E-Mail: im Vordruck nicht vorhanden.

## Unverifiziert

Alle Felder sind mit Zeile und Bezeichnung am amtlichen Vordruck 2025 (FMS 034032f_25) belegt (`verifiziert=true`). Der Vordruck trägt keine Kennzahlen. Nicht belegt:

- **ERiC-/ELSTER-Feldpfade:** nicht öffentlich, `eric_pfad` = null.
- Zahlenformat der Wohnfläche (ganzzahlig/dezimal) – als dezimal geführt.
- Die Pflicht-Einstufung der Felder (nur Z. 4/5 «stets» laut Anleitung) ist eine Kanzlei-Einstufung.

## Dateien

- [formulardaten-anlage-v-fewo-2025.md](formulardaten-anlage-v-fewo-2025.md)
- [feldkatalog-anlage-v-fewo-2025.json](feldkatalog-anlage-v-fewo-2025.json)
- [anlage-v-fewo-2025.schema.json](anlage-v-fewo-2025.schema.json)
- [erhebungsliste-anlage-v-fewo-2025.json](erhebungsliste-anlage-v-fewo-2025.json) / [erhebungsliste-anlage-v-fewo-2025.md](erhebungsliste-anlage-v-fewo-2025.md)
