# Anlage AVEÜR 2025 (Anlageverzeichnis/Ausweis des Umlaufvermögens zur Anlage EÜR)

**Stand:** 2026-12-16
**VZ:** 2025
**Quellen:**

- BMF-Schreiben vom 29.08.2025, GZ IV C 6 - S 2142/00023/010/001: „Standardisierte Einnahmenüberschussrechnung nach § 60 Absatz 4 EStDV; Anlage EÜR 2025“ mit den Vordrucken (Anlage EÜR, Anlage AVEÜR, Anlage SZ; Vordruckstand „August 2025“) – Stand 29.08.2025, abgerufen 2026-12-16: <https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Einkommensteuer/2025-08-29-anlage-EUER-2025.pdf?__blob=publicationFile&v=3>
- Anleitung zur Anlage EÜR 2025 (inkl. Erläuterungen zu AVEÜR und SZ), Version 1.9.1.1, August 2025 – Anlage zum selben BMF-Schreiben (dieselbe PDF-Datei).

## Zweck

Die Anlage AVEÜR ist notwendiger Bestandteil der [Anlage EÜR](../anlage-euer/README.md) (§ 4 Abs. 3 EStG, § 60 Abs. 4 EStDV). Sie weist das Anlagevermögen und das Umlaufvermögen im Sinne von § 4 Abs. 3 Satz 4 EStG gruppenweise mit Summen aus (Anschaffungs-/Herstellungskosten, Buchwerte, Zugänge, Sonderabschreibungen, AfA, Abgänge) und liefert Übertragswerte in die Anlage EÜR (Z. 27, 31–34, 37, 38, 65). Abgabe zusammen mit der Anlage EÜR, elektronisch über ELSTER.

## Aufbau (Vordruck 2025, 4 Seiten, Zeilen 1–96)

- Kopf: Zeilen 1–3
- Grundstücke und grundstücksgleiche Rechte: Zeilen 4–22 (Grund und Boden, Gebäude, Andere, Summe AfA)
- Häusliches Arbeitszimmer: Zeilen 23–33
- Immaterielle Wirtschaftsgüter: Zeilen 34–39
- Bewegliche Wirtschaftsgüter: Kfz 40–47, Büroausstattung 48–54, Andere 55–61, Summen 62–63
- Sammelposten (§ 6 Abs. 2a EStG) aus 2025 bis 2021: Zeilen 64–81, Summe Auflösungsbeträge Z. 82
- Finanzanlagen: Zeilen 83–92
- Umlaufvermögen: Zeilen 93–96

## Besonderheiten

- **Keine wiederholbare Gruppe im Vordruck:** Der Vordruck führt je Gruppe nur Summenzeilen; deshalb ist im Feldkatalog/Formular-Schema nichts wiederholbar. Die Erhebungsliste fragt dagegen je Anlagegut (wiederholbar_je „Anlagegut“) und leitet daraus die Gruppensummen ab. Die laut Anleitung freiwillige Einzelbezeichnung der Wirtschaftsgüter im amtlichen Datensatz ist nicht Teil des Vordrucks und nicht im Katalog.
- Zeile 47 (Kz 407, Elektro-/extern aufladbares Hybridelektrofahrzeug) wurde laut Presseberichten für 2025 neu aufgenommen; kein Abgleich mit dem Vordruck 2024.
- Berechnete Zeilen (`berechnet`): Buchwerte am Ende, Z. 22, 62, 63, 82.
- Im Vordruck gibt es keine Felder zur Mitwirkung bei der Erstellung und keine E-Mail-Adressfelder (Kanzleivorgabe ohne Anwendung).

## Unverifiziert

- Alle 96 Felder (Zeile, Kz, Bezeichnung) wurden am Vordruck „August 2025“ geprüft (Seite 1 anhand des Seitenbilds, übrige über die Textebene des PDF); keine Zeile ist `verifiziert=false`.
- ERiC-/ELSTER-Feldpfade: nicht belegbar (Entwicklerdoku nicht offen) – `eric_pfad` überall `null`.
- Rechenregel für „Buchwert am Ende“ des Umlaufvermögens (Z. 96): in der Anleitung nicht ausgeführt.
- Quellenabgleich: Eine zuvor genutzte Drittkopie des BMF-Schreibens ist inhaltlich identisch mit dem BMF-Original (Dateiprüfsumme der beiden PDFs gleich); zitiert wird ausschließlich das BMF-Original.
- Eigene Einordnungen (keine amtlichen Werte): `pflicht`/`bedingung`, Datentypen, Steuernummer-Muster (10–13 Ziffern, angenommen).

## Dateien

- [formulardaten-anlage-aveuer-2025.md](formulardaten-anlage-aveuer-2025.md) – Feldkatalog (Tabellen)
- [feldkatalog-anlage-aveuer-2025.json](feldkatalog-anlage-aveuer-2025.json) – Feldkatalog maschinenlesbar
- [anlage-aveuer-2025.schema.json](anlage-aveuer-2025.schema.json) – JSON Schema eines Datensatzes
- [erhebungsliste-anlage-aveuer-2025.json](erhebungsliste-anlage-aveuer-2025.json) / [erhebungsliste-anlage-aveuer-2025.md](erhebungsliste-anlage-aveuer-2025.md) – Angaben und Belege vom Mandanten
