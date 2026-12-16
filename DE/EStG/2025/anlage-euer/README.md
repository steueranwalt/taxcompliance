# Anlage EÜR 2025 (Einnahmenüberschussrechnung nach § 4 Abs. 3 EStG)

**Stand:** 2026-12-16
**VZ:** 2025
**Quellen:**

- BMF-Schreiben vom 29.08.2025, GZ IV C 6 - S 2142/00023/010/001: „Standardisierte Einnahmenüberschussrechnung nach § 60 Absatz 4 EStDV; Anlage EÜR 2025“ mit den Vordrucken (Anlage EÜR, Anlage AVEÜR, Anlage SZ; Vordruckstand „August 2025“) – Stand 29.08.2025, abgerufen 2026-12-16: <https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Einkommensteuer/2025-08-29-anlage-EUER-2025.pdf?__blob=publicationFile&v=3>
- Anleitung zur Anlage EÜR 2025 (inkl. Erläuterungen zu AVEÜR und SZ), Version 1.9.1.1, August 2025 – Anlage zum selben BMF-Schreiben (dieselbe PDF-Datei).

## Zweck

Die Anlage EÜR ist der amtliche Vordruck für die Gewinnermittlung durch Einnahmenüberschussrechnung nach § 4 Abs. 3 EStG. Abgabepflichtig sind Steuerpflichtige, die Gewinneinkünfte erzielen und den Gewinn so ermitteln (nicht buchführungspflichtig und nicht freiwillig bilanzierend), sowie nicht buchführungspflichtige Körperschaften (§ 31 KStG; dort nur bis Zeile 75 und Zeilen 99–105, weitere Ermittlung auf Anlage GK). Rechtsgrundlage: § 4 Abs. 3 EStG und § 60 Abs. 4 EStDV (standardisierte Übermittlung nach amtlich vorgeschriebenem Datensatz, authentifiziert über ELSTER; Papierabgabe nur in Härtefällen). Je Betrieb ist eine eigene Anlage EÜR zu übermitteln. Notwendiger Bestandteil sind die [Anlage AVEÜR](../anlage-aveuer/README.md) und – bei Einzelunternehmen mit Schuldzinsen über 2.050 EUR – die [Anlage SZ](../anlage-sz/README.md).

## Aufbau (Vordruck 2025, 4 Seiten, Zeilen 1–107)

- Kopf/Kalenderjahr: Zeilen 1–4 (Name, Vorname, (Betriebs-)Steuernummer, abweichendes Wirtschaftsjahr)
- Allgemeine Angaben zum Betrieb: Zeilen 5–11
- 1. Betriebseinnahmen: Zeilen 12–23
- 2. Betriebsausgaben: Zeilen 24–75 (AfA 31–38, Raumkosten 39–42, sonstige unbeschränkt abziehbare 43–60, beschränkt abziehbare 62–67, Kfz-/Fahrtkosten 68–74)
- 3. Ermittlung des Gewinns: Zeilen 76–98
- 4. Ergänzende Angaben (Rücklagen, stille Reserven, Ausgleichsposten): Zeilen 99–105
- 5. Zusätzliche Angaben bei Einzelunternehmen (Entnahmen/Einlagen i. S. d. § 4 Abs. 4a EStG): Zeilen 106–107

## Besonderheiten

- Kennzahlen 187 und 123 erscheinen im Vordruck je zweimal (Z. 88/99 bzw. Z. 87/107).
- Zeilen 22, 59, 28, 61, 76, 77, 90 und 98 haben keine Kz (Übertrags-/Summenzeilen); Z. 7 (Rechtsform) ohne Kz.
- Ein Abgleich mit dem Vordruck 2024 wurde nicht durchgeführt; Zeilen und Kz gelten ausschließlich für VZ 2025.
- Im Vordruck gibt es keine Felder zur Mitwirkung bei der Erstellung und keine E-Mail-Adressfelder; die Kanzleivorgabe („leer lassen, Korrektur 13.12.2026“) ist daher für diese Anlage ohne Anwendung. In der Erhebungsliste werden solche Angaben nicht abgefragt.
- Zeilen mit „Übertrag“ aus Anlage AVEÜR/LuF/SZ sind im Feldkatalog als solche markiert (Z. 31–34, 37, 38, 25, 26, 96); Summen-/Übertragszeilen im Vordruck sind `berechnet`.

## Unverifiziert

- Alle 114 Felder (Zeile, Kz, Bezeichnung) wurden am Vordruck „August 2025“ geprüft (Seiten 1, 3 und 4 anhand der Seitenbilder, übrige über die Textebene des PDF); keine Zeile ist `verifiziert=false`.
- ERiC-/ELSTER-Feldpfade: nicht belegbar (Entwicklerdoku nicht offen) – `eric_pfad` überall `null`.
- Quellenabgleich: Eine zuvor genutzte Drittkopie des BMF-Schreibens ist inhaltlich identisch mit dem BMF-Original (Dateiprüfsumme der beiden PDFs gleich); zitiert wird ausschließlich das BMF-Original.
- Eigene Einordnungen (keine amtlichen Werte): `pflicht`/`bedingung` (aus Vordruck und Anleitung abgeleitet), Datentypen, Steuernummer-Muster (10–13 Ziffern, angenommen), Format der Wirtschafts-Identifikationsnummer (Stellenzahl nicht belegt).

## Dateien

- [formulardaten-anlage-euer-2025.md](formulardaten-anlage-euer-2025.md) – Feldkatalog (Tabellen)
- [feldkatalog-anlage-euer-2025.json](feldkatalog-anlage-euer-2025.json) – Feldkatalog maschinenlesbar
- [anlage-euer-2025.schema.json](anlage-euer-2025.schema.json) – JSON Schema eines Datensatzes
- [erhebungsliste-anlage-euer-2025.json](erhebungsliste-anlage-euer-2025.json) / [erhebungsliste-anlage-euer-2025.md](erhebungsliste-anlage-euer-2025.md) – Angaben und Belege vom Mandanten
