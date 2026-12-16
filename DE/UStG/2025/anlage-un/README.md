# Anlage UN – zur Umsatzsteuererklärung für im Ausland ansässige Unternehmer 2025

**Stand:** 2026-12-16
**VZ:** 2025
**Quellen:**

- BMF-Schreiben vom 9. Dezember 2024, III C 3 - S 7344/19/10002 :007 (DOK 2024/1014676), Muster der Umsatzsteuererklärung 2025 mit Anlagen: Vordruckmuster USt 2 A, Anlage UN, Anlage FV (Stand der Muster: Dezember 2024); BStBl 2024 I S. 1658 – Original-URL <https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Umsatzsteuer/2024-12-09-muster-umsatzsteuererklaerung-2025.pdf> (Stand: Dezember 2024; dort inzwischen 404)
- Dasselbe amtliche BMF-Schreiben mit allen Anlagen, gesichert im Internet Archive (Snapshot 12.12.2024; Archiv-Kopie, weil das BMF-Original nicht mehr abrufbar ist) – <https://web.archive.org/web/20241212065405/https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Umsatzsteuer/2024-12-09-muster-umsatzsteuererklaerung-2025.pdf?__blob=publicationFile&v=3> (Stand: Dezember 2024, abgerufen 2026-12-16)
- Anleitung zur Umsatzsteuererklärung 2025 (USt 2 E) und Anleitung zur Anlage UN 2025 (USt 6 E), Stand Dezember 2024 – Anlagen zum BMF-Schreiben vom 09.12.2024, im selben PDF (Archiv-URL wie oben)
- § 18 UStG – Besteuerungsverfahren (Abs. 3: Umsatzsteuererklärung für das Kalenderjahr) – <https://www.gesetze-im-internet.de/ustg_1980/__18.html> (Rechtsgrundlage; hier nur zitiert)

## Zweck

Anlage zur Umsatzsteuererklärung (USt 2 A) 2025, nur für Unternehmer, die ihren Wohnsitz, Sitz oder ihre Geschäftsleitung außerhalb des Geltungsbereichs des UStG haben (in der USt 2 A Z. 14, Kz 125 anzukreuzen). Rechtsgrundlage der Erklärung: § 18 Abs. 3 UStG; für solche Unternehmer ist ein bestimmtes Finanzamt zentral zuständig (§ 21 Abs. 1 Satz 2 AO i. V. m. UStZuStV; Informationen beim BZSt). Ausfüllhinweise: Anleitung USt 6 E.

## Aufbau (Zeilen 1–19)

A Allgemeine Angaben (Steuernummer, Wirtschafts-IdNr., Bankverbindung, Kontoinhaber, Bevollmächtigter/Empfangsbevollmächtigter, Unterschrift durch Bevollmächtigten; Z. 1–16) · B Vorsteuer-Vergütungsverfahren beim BZSt (Z. 17, Kz 870) · C Anrechenbare Beträge: Beförderungseinzelbesteuerung (Z. 18, Kz 888; wird in Z. 117 der USt 2 A übernommen) · D Ergänzende Angaben zu Umsätzen: innergemeinschaftliche Fernverkäufe (Z. 19, Kz 898).

## Besonderheiten VZ 2025

- Die Angabe anrechenbarer Sicherheitsleistungen (§ 18 Abs. 12 UStG, Kraftomnibusse) entfällt (JStG 2024; BMF-Schreiben vom 09.12.2024 Rz. 2).
- Erstattungen nur unbar; BIC nur bei Konten außerhalb des EWR, Kontonummer nur bei Konten außerhalb des SEPA-Raums.
- Fernverkäufe aus dem übrigen Gemeinschaftsgebiet (§ 3c UStG): nur Umsätze, die nicht im besonderen Besteuerungsverfahren nach § 18j UStG erklärt werden.
- Vorsteuer-Vergütungsverfahren (Z. 17): Bei Ja sind in Abschnitt I der USt 2 A nur nicht bereits vergütete Vorsteuern anzugeben.
- Die Anlage FV (Fiskalvertreter) ist eine separate Anlage und hier nicht ausgearbeitet; siehe [`../ust2a/README.md`](../ust2a/README.md).

## Kanzleivorgaben

- E-Mail-Adresse (Z. 15): im Feldkatalog aufgeführt, `pflicht = optional`, Hinweis „Kanzleivorgabe: leer lassen (Korrektur 13.12.2026)“; nicht in der Erhebungsliste. Die Anlage UN enthält keine Mitwirkungsangaben und kein Zustellbevollmächtigten-Kästchen im Sinne der ESt 1 D (der Empfangsbevollmächtigte nach § 123 AO in Z. 8 ist ein anderes, vordruckeigenes Kästchen und wird normal abgefragt).

## Umfang

25 Felder im Feldkatalog (keine berechneten); 9 Fragen in der Erhebungsliste.

## Unverifiziert

- **Quelle/Host:** Das BMF-Original (Original-URL siehe Quellen) ist nicht mehr abrufbar (404); ausgewertet wurde die amtliche Kopie im Internet Archive (Snapshot 12.12.2024, identisches BMF-Schreiben mit Anlagen). Kein Abgleich mit dem tagesaktuellen ELSTER-Formular erfolgt; Abgleich mit dem Online-ELSTER-Formular steht aus.
- **ERiC-Feldpfade:** alle `eric_pfad` = `null` (ERiC-Entwicklerdoku nicht offen zugänglich; nichts geraten).
- **Pflicht-Einstufung:** Der Vordruck weist Pflichtfelder nicht aus; `pflicht`/`bedingt` ist eine Kanzlei-Einschätzung aus Vordruck, Anleitung und Gesetz (nur ausdrücklich geforderte Felder als `pflicht`). Nicht amtlich belegt.
- **Z. 7:** Kästchen „Kontoinhaber ist der Unternehmer laut Zeile 5 auf Vordruck USt2A“ und Feld „Name des Kontoinhabers“ liegen auf einer Zeile; Aufteilung in zwei Felder ist Modellierung.
- **Z. 19:** Die Zwischenüberschrift „In den steuerpflichtigen Umsätzen enthaltene Umsätze“ steht im Vordruck über der Zeile und ist im Hinweis, nicht in der Bezeichnung, abgebildet.

## Dateien

- Feldkatalog (Markdown): [`formulardaten-anlage-un-2025.md`](formulardaten-anlage-un-2025.md)
- Feldkatalog (JSON): [`feldkatalog-anlage-un-2025.json`](feldkatalog-anlage-un-2025.json)
- Datensatz-Schema: [`anlage-un-2025.schema.json`](anlage-un-2025.schema.json)
- Erhebungsliste (JSON): [`erhebungsliste-anlage-un-2025.json`](erhebungsliste-anlage-un-2025.json)
- Erhebungsliste (Markdown): [`erhebungsliste-anlage-un-2025.md`](erhebungsliste-anlage-un-2025.md)
