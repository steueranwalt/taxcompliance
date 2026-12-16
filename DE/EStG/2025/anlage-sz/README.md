# Anlage SZ 2025 (Ermittlung der nicht abziehbaren Schuldzinsen für Einzelunternehmen)

**Stand:** 2026-12-16
**VZ:** 2025
**Quellen:**

- BMF-Schreiben vom 29.08.2025, GZ IV C 6 - S 2142/00023/010/001: „Standardisierte Einnahmenüberschussrechnung nach § 60 Absatz 4 EStDV; Anlage EÜR 2025“ mit den Vordrucken (Anlage EÜR, Anlage AVEÜR, Anlage SZ; Vordruckstand „August 2025“) – Stand 29.08.2025, abgerufen 2026-12-16: <https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Einkommensteuer/2025-08-29-anlage-EUER-2025.pdf?__blob=publicationFile&v=3>
- Anleitung zur Anlage EÜR 2025 (inkl. Erläuterungen zu AVEÜR und SZ), Version 1.9.1.1, August 2025 – Anlage zum selben BMF-Schreiben (dieselbe PDF-Datei).

## Zweck

Die Anlage SZ ermittelt bei Einzelunternehmen mit Einnahmenüberschussrechnung (§ 4 Abs. 3 EStG) die nach § 4 Abs. 4a EStG nicht abziehbaren Schuldzinsen (Überentnahmen). Sie ist notwendiger Bestandteil der [Anlage EÜR](../anlage-euer/README.md) (§ 60 Abs. 4 EStDV), wenn die Schuldzinsen – ohne Zinsen für Darlehen zur Finanzierung von Anschaffungs-/Herstellungskosten von Anlagevermögen – 2.050 EUR übersteigen. Der Hinzurechnungsbetrag (Z. 30) wird in Zeile 96 der Anlage EÜR übernommen.

## Aufbau (Vordruck 2025, 2 Seiten, Zeilen 1–30)

- Kopf: Zeilen 1–4
- 1. Ermittlung des maßgeblichen Gewinns/Verlusts: Zeilen 5–11
- 2. Ermittlung der Über-/Unterentnahmen: Zeilen 12–17
- 3. Ermittlung des Entnahmenüberschusses: Zeilen 18–24
- 4. Nicht abziehbare Schuldzinsen: Zeilen 25–29
- 5. Hinzurechnungsbetrag: Zeile 30

## Besonderheiten

- Mehrjährige Fortführung: Zeilen 16, 19, 22 werden aus Zeilen 17, 20, 23 der Anlage SZ des Vorjahres übernommen.
- Viele Zeilen sind Übertrags-/Summenzeilen (`berechnet`); Eingabefelder sind nur Z. 7–10, 16, 19, 22, 27 (plus Kopf).
- Zeile 28 ist im Vordruck mit 2.050,00 EUR vorbelegt.
- Im Vordruck gibt es keine Felder zur Mitwirkung bei der Erstellung und keine E-Mail-Adressfelder (Kanzleivorgabe ohne Anwendung).

## Unverifiziert

- Alle 30 Felder (Zeile, Kz, Bezeichnung) wurden am Vordruck „August 2025“ geprüft (Seite 1 anhand des Seitenbilds, Seite 2 über die Textebene des PDF); keine Zeile ist `verifiziert=false`.
- ERiC-/ELSTER-Feldpfade: nicht belegbar (Entwicklerdoku nicht offen) – `eric_pfad` überall `null`.
- Quellenabgleich: Eine zuvor genutzte Drittkopie des BMF-Schreibens ist inhaltlich identisch mit dem BMF-Original (Dateiprüfsumme der beiden PDFs gleich); zitiert wird ausschließlich das BMF-Original.
- Eigene Einordnungen (keine amtlichen Werte): `pflicht`/`bedingung`, Datentypen, Steuernummer-Muster (10–13 Ziffern, angenommen).

## Dateien

- [formulardaten-anlage-sz-2025.md](formulardaten-anlage-sz-2025.md) – Feldkatalog (Tabellen)
- [feldkatalog-anlage-sz-2025.json](feldkatalog-anlage-sz-2025.json) – Feldkatalog maschinenlesbar
- [anlage-sz-2025.schema.json](anlage-sz-2025.schema.json) – JSON Schema eines Datensatzes
- [erhebungsliste-anlage-sz-2025.json](erhebungsliste-anlage-sz-2025.json) / [erhebungsliste-anlage-sz-2025.md](erhebungsliste-anlage-sz-2025.md) – Angaben und Belege vom Mandanten
