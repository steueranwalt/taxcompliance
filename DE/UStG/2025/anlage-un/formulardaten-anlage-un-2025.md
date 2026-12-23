# Formulardaten: Anlage UN – Anlage UN zur Umsatzsteuererklärung für im Ausland ansässige Unternehmer 2025

**Stand der Auswertung:** 16.12.2026

**VZ:** 2025

**Quellen:**

- BMF-Schreiben vom 9. Dezember 2024, III C 3 - S 7344/19/10002 :007 (DOK 2024/1014676), Muster der Umsatzsteuererklärung 2025 mit Anlagen: Vordruckmuster USt 2 A, Anlage UN, Anlage FV (Stand der Muster: Dezember 2024); BStBl 2024 I S. 1658 – Original-URL <https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Umsatzsteuer/2024-12-09-muster-umsatzsteuererklaerung-2025.pdf> (Stand: Dezember 2024; dort inzwischen 404)
- Dasselbe amtliche BMF-Schreiben mit allen Anlagen, gesichert im Internet Archive (Snapshot 12.12.2024; Archiv-Kopie, weil das BMF-Original nicht mehr abrufbar ist) – <https://web.archive.org/web/20241212065405/https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Umsatzsteuer/2024-12-09-muster-umsatzsteuererklaerung-2025.pdf?__blob=publicationFile&v=3> (Stand: Dezember 2024, abgerufen 2026-12-16)
- Anleitung zur Umsatzsteuererklärung 2025 (USt 2 E) und Anleitung zur Anlage UN 2025 (USt 6 E), Stand Dezember 2024 – Anlagen zum BMF-Schreiben vom 09.12.2024, im selben PDF (Archiv-URL wie oben)

Zeilennummern und Kennzahlen gelten nur für den VZ 2025 (Vordruckmuster Stand Dezember 2024). Bezeichnungen sind wortgetreu; ein Zusatz nach „ – “ (z. B. „Bemessungsgrundlage“/„Steuer“) ergänzt den Abschnittskopf des Vordrucks. Maschinenlesbar: [`feldkatalog-anlage-un-2025.json`](feldkatalog-anlage-un-2025.json). Datentyp: `betrag_eur` = ganze Euro, `betrag_eur_cent` = Euro und Cent.


## Kopf

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 1 | – | Steuernummer | steuernummer | pflicht | – |

## A. Allgemeine Angaben

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 2 | – | Wirtschafts-Identifikationsnummer | identifikationsnummer | optional | Hinweis: Nur eintragen, wenn bereits bekannt (Anleitung USt 6 E); Vordruck mit Vorbelegung DE. |
| 3 | – | IBAN | iban | bedingt | Steuererstattungen nur unbar; IBAN für Erstattungen im SEPA-Raum |
| 4 | – | BIC (nur bei Bankverbindungen außerhalb des Europäischen Wirtschaftsraums) | bic | bedingt | nur bei Bankverbindungen außerhalb des Europäischen Wirtschaftsraums |
| 5 | – | Name des Geldinstituts (Zweigstelle) und Ort | text | optional | – |
| 6 | – | Kontonummer (nur bei Bankverbindungen außerhalb des Europäischen Zahlungsverkehrsraums - SEPA) | text | bedingt | nur bei Bankverbindungen außerhalb des SEPA-Raums |
| 7 | – | Kontoinhaber ist der Unternehmer laut Zeile 5 auf Vordruck USt2A | ankreuzfeld | optional | – |
| 7 | – | Name des Kontoinhabers | text | bedingt | wenn der Kontoinhaber nicht der Unternehmer laut Zeile 5 USt 2 A ist |
| 8 | – | Zur Wahrnehmung der steuerlichen Pflichten und Rechte als Bevollmächtigter (§ 80 AO) ist bestellt: | ankreuzfeld | optional | – |
| 8 | – | Zum Empfang von Schriftstücken als Empfangsbevollmächtigter (§ 123 AO) ist bestellt: | ankreuzfeld | optional | – |
| 9 | – | Name | text | bedingt | wenn Zeile 8 angekreuzt |
| 10 | – | Straße | text | bedingt | wenn Zeile 8 angekreuzt |
| 11 | – | Hausnummer | text | bedingt | wenn Zeile 8 angekreuzt |
| 11 | – | Hausnummerzusatz | text | optional | – |
| 11 | – | Adressergänzung | text | optional | – |
| 12 | – | Postleitzahl | plz | bedingt | wenn Zeile 8 angekreuzt (Anschrift oder Postfach) |
| 12 | – | Ort | text | bedingt | wenn Zeile 8 angekreuzt (Anschrift oder Postfach) |
| 13 | – | Postleitzahl | plz | optional | Hinweis: Zeile 13: Postleitzahl zum Postfach. |
| 13 | – | Postfach | text | optional | – |
| 14 | – | Telefon | text | optional | – |
| 15 | – | E-Mail-Adresse | text | optional | Hinweis: Kanzleivorgabe: leer lassen (Korrektur 13.12.2026). E-Mail-Adresse des Bevollmächtigten/Empfangsbevollmächtigten. |
| 16 | – | Die Umsatzsteuererklärung wurde vom Bevollmächtigten unterschrieben. Die Voraussetzungen des § 150 Absatz 3 AO liegen vor. | ankreuzfeld | bedingt | nur wenn ein Bevollmächtigter bestellt ist (Zeile 8) |

## B. Vorsteuer-Vergütungsverfahren beim Bundeszentralamt für Steuern

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 17 | 870 | Ist für das Kalenderjahr 2025 die Vergütung von Vorsteuern in einem besonderen Verfahren (§ 18 Absatz 9 UStG, §§ 59 bis 61a UStDV) beantragt worden? | auswahl (1 = Ja; 2 = Nein) | pflicht | – |

## C. Anrechenbare Beträge

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 18 | 888 | Bei der Beförderungseinzelbesteuerung entrichtete Umsatzsteuer (§ 18 Absatz 5b Satz 2 UStG) – Belege bitte gesondert übermitteln – (zu übertragen in Zeile 118 der Umsatzsteuererklärung) | betrag_eur_cent | optional | Hinweis: Belege (Durchschriften der Umsatzsteuererklärungen mit Steuerquittungen) gesondert übermitteln. |

## D. Ergänzende Angaben zu Umsätzen

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 19 | 898 | Innergemeinschaftliche Fernverkäufe aus dem übrigen Gemeinschaftsgebiet (§ 3c UStG) | betrag_eur | optional | Hinweis: Unter 'In den steuerpflichtigen Umsätzen enthaltene Umsätze' (Bemessungsgrundlage ohne Umsatzsteuer). Keine Umsätze eintragen, die im besonderen Besteuerungsverfahren nach § 18j UStG erklärt werden. |
