# Formulardaten: USt 2 A – Umsatzsteuererklärung 2025

**Stand der Auswertung:** 16.12.2026

**VZ:** 2025

**Quellen:**

- BMF-Schreiben vom 9. Dezember 2024, III C 3 - S 7344/19/10002 :007 (DOK 2024/1014676), Muster der Umsatzsteuererklärung 2025 mit Anlagen: Vordruckmuster USt 2 A, Anlage UN, Anlage FV (Stand der Muster: Dezember 2024); BStBl 2024 I S. 1658 – Original-URL <https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Umsatzsteuer/2024-12-09-muster-umsatzsteuererklaerung-2025.pdf> (Stand: Dezember 2024; dort inzwischen 404)
- Dasselbe amtliche BMF-Schreiben mit allen Anlagen, gesichert im Internet Archive (Snapshot 12.12.2024; Archiv-Kopie, weil das BMF-Original nicht mehr abrufbar ist) – <https://web.archive.org/web/20241212065405/https://www.bundesfinanzministerium.de/Content/DE/Downloads/BMF_Schreiben/Steuerarten/Umsatzsteuer/2024-12-09-muster-umsatzsteuererklaerung-2025.pdf?__blob=publicationFile&v=3> (Stand: Dezember 2024, abgerufen 2026-12-16)
- Anleitung zur Umsatzsteuererklärung 2025 (USt 2 E) und Anleitung zur Anlage UN 2025 (USt 6 E), Stand Dezember 2024 – Anlagen zum BMF-Schreiben vom 09.12.2024, im selben PDF (Archiv-URL wie oben)

Zeilennummern und Kennzahlen gelten nur für den VZ 2025 (Vordruckmuster Stand Dezember 2024). Bezeichnungen sind wortgetreu; ein Zusatz nach „ – “ (z. B. „Bemessungsgrundlage“/„Steuer“) ergänzt den Abschnittskopf des Vordrucks. Maschinenlesbar: [`feldkatalog-ust2a-2025.json`](feldkatalog-ust2a-2025.json). Datentyp: `betrag_eur` = ganze Euro, `betrag_eur_cent` = Euro und Cent.


## Kopf

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 1 | – | An das Finanzamt | text | optional | – |
| 2 | – | Steuernummer | steuernummer | pflicht | Hinweis: Steuernummer steht laut Anleitung auf jeder Vordruckseite. Im Vordruck ist rechts neben dem Steuernummernfeld (am Eingangsstempel-Feld) die grüne Zahl „121“ aufgedruckt, ohne eigenes Eingabefeld; ihre Zuordnung ist am Vordruck nicht belegt (Kz daher null). Die Zahl „11“ im Eingangsstempel-Feld ist ebenfalls ohne Beschriftung. |
| 3 | 110 | Berichtigte Steuererklärung | ankreuzfeld | optional | Hinweis: 1 = Ja |

## A. Allgemeine Angaben

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 4 | – | Wirtschafts-Identifikationsnummer | identifikationsnummer | optional | Hinweis: Nur eintragen, wenn bereits bekannt (Anleitung USt 2 E); Vordruck mit Vorbelegung DE. |
| 5 | – | Name des Unternehmers | text | pflicht | – |
| 6 | – | ggf. abweichender Firmenname | text | optional | – |
| 7 | – | Art des Unternehmens | text | optional | – |
| 8 | – | Straße | text | optional | – |
| 9 | – | Hausnummer | text | optional | – |
| 9 | – | Hausnummerzusatz | text | optional | – |
| 9 | – | Adressergänzung | text | optional | – |
| 10 | – | Postleitzahl | plz | bedingt | Anschrift: Postleitzahl und Ort (Zeile 10) oder Postfach (Zeile 11) |
| 10 | – | Ort | text | bedingt | Anschrift: Postleitzahl und Ort (Zeile 10) oder Postfach (Zeile 11) |
| 11 | – | Postleitzahl | plz | optional | Hinweis: Zeile 11: Postleitzahl zum Postfach (Zeile 11 trägt PLZ und Postfach). |
| 11 | – | Postfach | text | optional | – |
| 12 | – | Telefon | text | optional | Hinweis: Angabe laut Datenschutzhinweis freiwillig. |
| 13 | – | E-Mail-Adresse | text | optional | Hinweis: Kanzleivorgabe: leer lassen (Korrektur 13.12.2026). Angabe laut Datenschutzhinweis freiwillig. |
| 14 | 125 | Im Ausland ansässiger Unternehmer | ankreuzfeld | optional | Hinweis: 1 = Ja. Bitte in diesem Fall auch Angaben auf der Anlage UN. |
| 15 | 126 | Fiskalvertreter | ankreuzfeld | optional | Hinweis: 1 = Ja. Bitte in diesem Fall auch Angaben auf der Anlage FV. |
| 16 | 136 | Datum des Wechsels | datum | bedingt | Unterabschnitt: Wechsel von der Kleinunternehmer-Regelung (§ 19 UStG) zur Regelbesteuerung · nur bei Wechsel von der Kleinunternehmer-Regelung zur Regelbesteuerung (Überschreiten 25.000 € bei Gründung bzw. 100.000 € oder Verzicht nach § 19 Abs. 3 UStG, dann 01.01.2025) |
| 17 | – | 1. Zeitraum | zeitraum | bedingt | Unterabschnitt: Dauer der Unternehmereigenschaft · falls nicht vom 1. Januar bis zum 31. Dezember 2025 · Hinweis: Vordruck erfasst nur TT.MM (vom/bis zum), Jahr 2025. |
| 18 | – | 2. Zeitraum | zeitraum | bedingt | Unterabschnitt: Dauer der Unternehmereigenschaft · falls nicht vom 1. Januar bis zum 31. Dezember 2025 und zweiter Zeitraum vorhanden · Hinweis: Vordruck erfasst nur TT.MM (vom/bis zum), Jahr 2025. |
| 19 | 133 | Die Steuer wurde berechnet nach | auswahl (1 = vereinbarten Entgelten (§ 16 Absatz 1 Satz 1 UStG); 2 = vereinnahmten Entgelten (§ 20 UStG); 3 = vereinnahmten Entgelten nur für einzelne Unternehmensteile (§ 20 Satz 1 Nummer 2 in Verbindung mit Satz 2 oder § 20 Satz 1 Nummer 3 UStG)) | pflicht | Unterabschnitt: Die Steuer wurde berechnet nach |
| 20 | 129 | Verrechnung des Erstattungsbetrages erwünscht / Erstattungsbetrag ist abgetreten | ankreuzfeld | optional | Hinweis: 1 = Ja; Verrechnungswünsche auf besonderem Blatt bzw. Vordruck „Verrechnungsantrag“. |
| 21 | 123 | Über die Angaben in der Steuererklärung hinaus sind weitere oder abweichende Angaben oder Sachverhalte zu berücksichtigen. | ankreuzfeld | optional | Hinweis: 1 = Ja; Angaben auf gesondertem Blatt „Ergänzende Angaben zur Steuererklärung“. |

## B. Steuerpflichtige Lieferungen, sonstige Leistungen und unentgeltliche Wertabgaben

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 22 | 177 | Lieferungen und sonstige Leistungen zu 19 % – Bemessungsgrundlage ohne Umsatzsteuer | betrag_eur | optional | – |
| 22 | – | Lieferungen und sonstige Leistungen zu 19 % – Steuer | betrag_eur_cent | optional | berechnet · Hinweis: Steuer ohne Kennzahl (von ELSTER aus Bemessungsgrundlage errechnet) |
| 23 | 178 | Unentgeltliche Wertabgaben: Lieferungen nach § 3 Absatz 1b UStG zu 19 % – Bemessungsgrundlage ohne Umsatzsteuer | betrag_eur | optional | – |
| 23 | – | Unentgeltliche Wertabgaben: Lieferungen nach § 3 Absatz 1b UStG zu 19 % – Steuer | betrag_eur_cent | optional | berechnet · Hinweis: Steuer ohne Kennzahl (von ELSTER aus Bemessungsgrundlage errechnet) |
| 24 | 179 | Unentgeltliche Wertabgaben: Sonstige Leistungen nach § 3 Absatz 9a UStG zu 19 % – Bemessungsgrundlage ohne Umsatzsteuer | betrag_eur | optional | – |
| 24 | – | Unentgeltliche Wertabgaben: Sonstige Leistungen nach § 3 Absatz 9a UStG zu 19 % – Steuer | betrag_eur_cent | optional | berechnet · Hinweis: Steuer ohne Kennzahl (von ELSTER aus Bemessungsgrundlage errechnet) |
| 25 | 275 | Umsätze zum ermäßigten Steuersatz von 7 %: Lieferungen und sonstige Leistungen zu 7 % – Bemessungsgrundlage ohne Umsatzsteuer | betrag_eur | optional | – |
| 25 | – | Umsätze zum ermäßigten Steuersatz von 7 %: Lieferungen und sonstige Leistungen zu 7 % – Steuer | betrag_eur_cent | optional | berechnet · Hinweis: Steuer ohne Kennzahl (von ELSTER aus Bemessungsgrundlage errechnet) |
| 26 | 195 | Unentgeltliche Wertabgaben: Lieferungen nach § 3 Absatz 1b UStG zu 7 % – Bemessungsgrundlage ohne Umsatzsteuer | betrag_eur | optional | – |
| 26 | – | Unentgeltliche Wertabgaben: Lieferungen nach § 3 Absatz 1b UStG zu 7 % – Steuer | betrag_eur_cent | optional | berechnet · Hinweis: Steuer ohne Kennzahl (von ELSTER aus Bemessungsgrundlage errechnet) |
| 27 | 196 | Unentgeltliche Wertabgaben: Sonstige Leistungen nach § 3 Absatz 9a UStG zu 7 % – Bemessungsgrundlage ohne Umsatzsteuer | betrag_eur | optional | – |
| 27 | – | Unentgeltliche Wertabgaben: Sonstige Leistungen nach § 3 Absatz 9a UStG zu 7 % – Steuer | betrag_eur_cent | optional | berechnet · Hinweis: Steuer ohne Kennzahl (von ELSTER aus Bemessungsgrundlage errechnet) |
| 28 | 157 | Umsätze zum ermäßigten Steuersatz von 0 %: Lieferungen und sonstige Leistungen zu 0 % – Bemessungsgrundlage ohne Umsatzsteuer | betrag_eur | optional | – |
| 29 | 158 | Unentgeltliche Wertabgaben: Lieferungen nach § 3 Absatz 1b UStG zu 0 % – Bemessungsgrundlage ohne Umsatzsteuer | betrag_eur | optional | – |
| 30 | 159 | Unentgeltliche Wertabgaben: Sonstige Leistungen nach § 3 Absatz 9a UStG zu 0 % – Bemessungsgrundlage ohne Umsatzsteuer | betrag_eur | optional | – |
| 31 | 155 | Umsätze zu anderen Steuersätzen – Bemessungsgrundlage ohne Umsatzsteuer | betrag_eur | optional | – |
| 31 | 156 | Umsätze zu anderen Steuersätzen – Steuer | betrag_eur_cent | optional | – |
| 32 | 777 | Lieferungen in das übrige Gemeinschaftsgebiet an Abnehmer mit Umsatzsteuer-Identifikationsnummer | betrag_eur | optional | Unterabschnitt: Umsätze land- und forstwirtschaftlicher Betriebe nach § 24 UStG |
| 33 | 346 | Steuerpflichtige Umsätze (einschließlich unentgeltlicher Wertabgaben), für die eine Steuer nach § 24 UStG zu entrichten ist (Sägewerkserzeugnisse, Getränke und alkoholische Flüssigkeiten, z. B. Wein) – Bemessungsgrundlage ohne Umsatzsteuer | betrag_eur | optional | Unterabschnitt: Umsätze land- und forstwirtschaftlicher Betriebe nach § 24 UStG |
| 33 | 347 | Steuerpflichtige Umsätze (einschließlich unentgeltlicher Wertabgaben), für die eine Steuer nach § 24 UStG zu entrichten ist (Sägewerkserzeugnisse, Getränke und alkoholische Flüssigkeiten, z. B. Wein) – Steuer | betrag_eur_cent | optional | Unterabschnitt: Umsätze land- und forstwirtschaftlicher Betriebe nach § 24 UStG · Hinweis: Steuerbetrag laut BMF-Schreiben 9.12.2024 Rz. (6): Durchschnittssatz 2025 = 19 % vermindert um den Vorsteuer-Pauschsatz; Ergebnis in Zeile 33 (Kz 347) eintragen. |
| 34 | 361 | Übrige steuerpflichtige Umsätze land- und forstwirtschaftlicher Betriebe, für die keine Steuer zu entrichten ist | betrag_eur | optional | Unterabschnitt: Umsätze land- und forstwirtschaftlicher Betriebe nach § 24 UStG |
| 35 | 317 | Steuer (Nachsteuer) auf vereinnahmte Anzahlungen infolge des Wechsels der Besteuerungsform | betrag_eur_cent | optional | Unterabschnitt: Wechsel von der Kleinunternehmer-Regelung (§ 19 UStG) zur Regelbesteuerung beziehungsweise Durchschnittssatzbesteuerung (§ 24 UStG) |
| 36 | 319 | Nachsteuer auf versteuerte Anzahlungen und ähnlichem wegen Steuersatzänderung | betrag_eur_cent | optional | – |
| 37 | – | Summe der Steuer (zu übertragen in Zeile 103) | betrag_eur_cent | optional | berechnet |

## C. Steuerfreie Lieferungen, sonstige Leistungen und unentgeltliche Wertabgaben

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 38 | 741 | an Abnehmer mit Umsatzsteuer-Identifikationsnummer | betrag_eur | optional | Unterabschnitt: Steuerfreie Umsätze mit Vorsteuerabzug – a) Innergemeinschaftliche Lieferungen (§ 4 Nummer 1 Buchstabe b UStG) |
| 39 | 744 | neuer Fahrzeuge an Abnehmer ohne Umsatzsteuer-Identifikationsnummer | betrag_eur | optional | Unterabschnitt: Steuerfreie Umsätze mit Vorsteuerabzug – a) Innergemeinschaftliche Lieferungen (§ 4 Nummer 1 Buchstabe b UStG) |
| 40 | 749 | neuer Fahrzeuge außerhalb eines Unternehmens (§ 2a UStG) | betrag_eur | optional | Unterabschnitt: Steuerfreie Umsätze mit Vorsteuerabzug – a) Innergemeinschaftliche Lieferungen (§ 4 Nummer 1 Buchstabe b UStG) |
| 41 | 752 | Ausfuhrlieferungen (§ 4 Nummer 1 Buchstabe a UStG) | betrag_eur | optional | Unterabschnitt: Steuerfreie Umsätze mit Vorsteuerabzug – b) Weitere steuerfreie Umsätze mit Vorsteuerabzug (z. B. nach § 4 Nummer 1 Buchstabe a, 2 bis 7 UStG) |
| 42 | – | Umsätze nach § ___ UStG (Paragraph) | text | bedingt | Unterabschnitt: Steuerfreie Umsätze mit Vorsteuerabzug – b) Weitere steuerfreie Umsätze mit Vorsteuerabzug · wenn weitere steuerfreie Umsätze mit Vorsteuerabzug in Zeile 42 erklärt werden · Hinweis: Angabe der Vorschrift im Freifeld der Zeile 42. |
| 42 | – | Umsätze nach § ___ UStG | betrag_eur | optional | Unterabschnitt: Steuerfreie Umsätze mit Vorsteuerabzug – b) Weitere steuerfreie Umsätze mit Vorsteuerabzug · Hinweis: Ohne Kz; laut BMF-Schreiben 9.12.2024 Rz. (5) Teil der Summe in Zeile 45 (Kz 237). |
| 43 | – | Umsätze im Sinne des Offshore-Steuerabkommens, des Zusatzabkommens zum NATO-Truppenstatut und des Ergänzungsabkommens zum Protokoll über die NATO-Hauptquartiere | betrag_eur | optional | Unterabschnitt: Steuerfreie Umsätze mit Vorsteuerabzug – b) Weitere steuerfreie Umsätze mit Vorsteuerabzug · Hinweis: Ohne Kz; Teil der Summe in Zeile 45 (Kz 237). |
| 44 | – | Reiseleistungen nach § 25 Absatz 2 UStG | betrag_eur | optional | Unterabschnitt: Steuerfreie Umsätze mit Vorsteuerabzug – b) Weitere steuerfreie Umsätze mit Vorsteuerabzug · Hinweis: Ohne Kz; Teil der Summe in Zeile 45 (Kz 237). |
| 45 | 237 | Summe der Zeilen 42 bis 44 | betrag_eur | optional | Unterabschnitt: Steuerfreie Umsätze mit Vorsteuerabzug – b) Weitere steuerfreie Umsätze mit Vorsteuerabzug · berechnet · Hinweis: Laut BMF-Schreiben 9.12.2024 Rz. (5) werden die Zeilen 42 bis 44 'in einer Summe in der Zeile 45 (Kz. 237)' eingetragen. |
| 46 | 286 | nach § 4 Nummer 12 UStG (Vermietung und Verpachtung von Grundstücken) | betrag_eur | optional | Unterabschnitt: Steuerfreie Umsätze ohne Vorsteuerabzug – a) nicht zum Gesamtumsatz (§ 19 Absatz 2 UStG) gehörend |
| 47 | – | nach § 4 Nummer ___ UStG (Nummer) | text | bedingt | Unterabschnitt: Steuerfreie Umsätze ohne Vorsteuerabzug – a) nicht zum Gesamtumsatz (§ 19 Absatz 2 UStG) gehörend · wenn Kz 287 ausgefüllt wird |
| 47 | 287 | nach § 4 Nummer ___ UStG | betrag_eur | optional | Unterabschnitt: Steuerfreie Umsätze ohne Vorsteuerabzug – a) nicht zum Gesamtumsatz (§ 19 Absatz 2 UStG) gehörend |
| 48 | 236 | nach § 19 Absatz 1 UStG | betrag_eur | optional | Unterabschnitt: Steuerfreie Umsätze ohne Vorsteuerabzug – b) zum Gesamtumsatz (§ 19 Absatz 2 UStG) gehörend · Hinweis: Laut BMF-Schreiben 9.12.2024 Rz. (3): steuerfreie Umsätze nach § 19 Abs. 1 UStG bei Überschreiten der 100.000-€-Grenze zusätzlich hier erklären. |
| 49 | – | nach § ___ UStG (Paragraph) | text | bedingt | Unterabschnitt: Steuerfreie Umsätze ohne Vorsteuerabzug – b) zum Gesamtumsatz (§ 19 Absatz 2 UStG) gehörend · wenn Kz 240 ausgefüllt wird |
| 49 | 240 | nach § ___ UStG | betrag_eur | optional | Unterabschnitt: Steuerfreie Umsätze ohne Vorsteuerabzug – b) zum Gesamtumsatz (§ 19 Absatz 2 UStG) gehörend |

## D. Innergemeinschaftliche Erwerbe

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 50 | 791 | Steuerfreie innergemeinschaftliche Erwerbe von bestimmten Gegenständen und Anlagegold nach §§ 4b und 25c UStG | betrag_eur | optional | – |
| 51 | 781 | zum Steuersatz von 19 % – Bemessungsgrundlage ohne Umsatzsteuer | betrag_eur | optional | Unterabschnitt: Steuerpflichtige innergemeinschaftliche Erwerbe (§ 1a UStG) |
| 51 | – | zum Steuersatz von 19 % – Steuer | betrag_eur_cent | optional | Unterabschnitt: Steuerpflichtige innergemeinschaftliche Erwerbe (§ 1a UStG) · berechnet · Hinweis: Steuer ohne Kennzahl (errechnet) |
| 52 | 793 | zum Steuersatz von 7 % – Bemessungsgrundlage ohne Umsatzsteuer | betrag_eur | optional | Unterabschnitt: Steuerpflichtige innergemeinschaftliche Erwerbe (§ 1a UStG) |
| 52 | – | zum Steuersatz von 7 % – Steuer | betrag_eur_cent | optional | Unterabschnitt: Steuerpflichtige innergemeinschaftliche Erwerbe (§ 1a UStG) · berechnet · Hinweis: Steuer ohne Kennzahl (errechnet) |
| 53 | 780 | zum Steuersatz von 0 % | betrag_eur | optional | Unterabschnitt: Steuerpflichtige innergemeinschaftliche Erwerbe (§ 1a UStG) |
| 54 | 798 | zu anderen Steuersätzen – Bemessungsgrundlage ohne Umsatzsteuer | betrag_eur | optional | Unterabschnitt: Steuerpflichtige innergemeinschaftliche Erwerbe (§ 1a UStG) |
| 54 | 799 | zu anderen Steuersätzen – Steuer | betrag_eur_cent | optional | Unterabschnitt: Steuerpflichtige innergemeinschaftliche Erwerbe (§ 1a UStG) |
| 55 | 794 | neuer Fahrzeuge (§ 1b Absatz 2 und 3 UStG) von Lieferern ohne Umsatzsteuer-Identifikationsnummer zum allgemeinen Steuersatz – Bemessungsgrundlage ohne Umsatzsteuer | betrag_eur | optional | – |
| 55 | 796 | neuer Fahrzeuge (§ 1b Absatz 2 und 3 UStG) von Lieferern ohne Umsatzsteuer-Identifikationsnummer zum allgemeinen Steuersatz – Steuer | betrag_eur_cent | optional | – |
| 56 | – | Summe der Steuer (zu übertragen in Zeile 104) | betrag_eur_cent | optional | berechnet |

## E. Steuerschuldner bei Auslagerung (§ 13a Absatz 1 Nummer 6 UStG)

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 57 | 852 | Lieferungen, die der Auslagerung vorangegangen sind (§ 4 Nummer 4a Satz 1 Buchstabe a Satz 2 UStG) – Bemessungsgrundlage ohne Umsatzsteuer | betrag_eur | optional | – |
| 57 | 853 | Lieferungen, die der Auslagerung vorangegangen sind (§ 4 Nummer 4a Satz 1 Buchstabe a Satz 2 UStG) – Steuer | betrag_eur_cent | optional | – |
| 58 | – | Summe der Steuer (zu übertragen in Zeile 105) | betrag_eur_cent | optional | berechnet |

## F. Innergemeinschaftliche Dreiecksgeschäfte (§ 25b UStG)

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 59 | 742 | Lieferungen des ersten Abnehmers | betrag_eur | optional | – |
| 60 | 751 | zum Steuersatz von 19 % – Bemessungsgrundlage ohne Umsatzsteuer | betrag_eur | optional | Unterabschnitt: Lieferungen, für die der letzte Abnehmer die Umsatzsteuer schuldet |
| 60 | – | zum Steuersatz von 19 % – Steuer | betrag_eur_cent | optional | Unterabschnitt: Lieferungen, für die der letzte Abnehmer die Umsatzsteuer schuldet · berechnet · Hinweis: Steuer ohne Kennzahl (errechnet) |
| 61 | 746 | zum Steuersatz von 7 % – Bemessungsgrundlage ohne Umsatzsteuer | betrag_eur | optional | Unterabschnitt: Lieferungen, für die der letzte Abnehmer die Umsatzsteuer schuldet |
| 61 | – | zum Steuersatz von 7 % – Steuer | betrag_eur_cent | optional | Unterabschnitt: Lieferungen, für die der letzte Abnehmer die Umsatzsteuer schuldet · berechnet · Hinweis: Steuer ohne Kennzahl (errechnet) |
| 62 | 750 | zum Steuersatz von 0 % | betrag_eur | optional | Unterabschnitt: Lieferungen, für die der letzte Abnehmer die Umsatzsteuer schuldet |
| 63 | 747 | zu anderen Steuersätzen – Bemessungsgrundlage ohne Umsatzsteuer | betrag_eur | optional | Unterabschnitt: Lieferungen, für die der letzte Abnehmer die Umsatzsteuer schuldet |
| 63 | 748 | zu anderen Steuersätzen – Steuer | betrag_eur_cent | optional | Unterabschnitt: Lieferungen, für die der letzte Abnehmer die Umsatzsteuer schuldet |
| 64 | – | Summe der Steuer (zu übertragen in Zeile 106) | betrag_eur_cent | optional | berechnet |

## G. Leistungsempfänger als Steuerschuldner (§ 13b UStG)

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 65 | 846 | Sonstige Leistungen nach § 3a Absatz 2 UStG eines im übrigen Gemeinschaftsgebiet ansässigen Unternehmers (§ 13b Absatz 1 UStG) – Bemessungsgrundlage ohne Umsatzsteuer | betrag_eur | optional | – |
| 65 | 847 | Sonstige Leistungen nach § 3a Absatz 2 UStG eines im übrigen Gemeinschaftsgebiet ansässigen Unternehmers (§ 13b Absatz 1 UStG) – Steuer | betrag_eur_cent | optional | – |
| 66 | 873 | Umsätze, die unter das GrEStG fallen (§ 13b Absatz 2 Nummer 3 UStG) – Bemessungsgrundlage ohne Umsatzsteuer | betrag_eur | optional | – |
| 66 | 874 | Umsätze, die unter das GrEStG fallen (§ 13b Absatz 2 Nummer 3 UStG) – Steuer | betrag_eur_cent | optional | – |
| 67 | 877 | Andere Leistungen (§ 13b Absatz 2 Nummer 1, 2, 4 bis 12 UStG) – Bemessungsgrundlage ohne Umsatzsteuer | betrag_eur | optional | – |
| 67 | 878 | Andere Leistungen (§ 13b Absatz 2 Nummer 1, 2, 4 bis 12 UStG) – Steuer | betrag_eur_cent | optional | – |
| 68 | – | Summe der Steuer (zu übertragen in Zeile 107) | betrag_eur_cent | optional | berechnet |

## H. Ergänzende Angaben zu Umsätzen

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 69 | – | Umsätze, die auf Grund eines Verzichts auf Steuerbefreiung (§ 9 UStG) als steuerpflichtig behandelt worden sind (in Abschnitt B enthalten) | betrag_eur | optional | Hinweis: Ohne Kz im Vordruck. |
| 70 | 209 | Steuerpflichtige Umsätze des leistenden Unternehmers, für die der Leistungsempfänger die Steuer nach § 13b Absatz 5 UStG schuldet | betrag_eur | optional | – |
| 71 | 213 | Telekommunikations-, Rundfunk- und Fernsehdienstleistungen sowie auf elektronischem Weg erbrachte sonstige Leistungen an im übrigen Gemeinschaftsgebiet ansässige Nichtunternehmer sowie innergemeinschaftliche Fernverkäufe in das übrige Gemeinschaftsgebiet unter der Voraussetzung des § 3a Absatz 5 Sätze 3 und 4 UStG und § 3c Absatz 4 Sätze 1 und 2 UStG (in Abschnitt B oder C enthalten) | betrag_eur | optional | – |
| 72 | 214 | Telekommunikations-, Rundfunk- und Fernsehdienstleistungen sowie auf elektronischem Weg erbrachte sonstige Leistungen an im übrigen Gemeinschaftsgebiet ansässige Nichtunternehmer sowie innergemeinschaftliche Fernverkäufe in das übrige Gemeinschaftsgebiet unter der Voraussetzung des § 3a Absatz 5 Sätze 3 und 4 UStG und § 3c Absatz 4 Sätze 1 und 2 UStG (in anderen EU-Mitgliedstaaten zu versteuern) | betrag_eur | optional | – |
| 73 | 211 | Nicht steuerbare Geschäftsveräußerung im Ganzen gemäß § 1 Absatz 1a UStG | betrag_eur | optional | – |
| 74 | 721 | Nicht steuerbare sonstige Leistungen gemäß § 18b Satz 1 Nummer 2 UStG | betrag_eur | optional | – |
| 75 | 205 | Übrige nicht steuerbare Umsätze (Leistungsort nicht im Inland) | betrag_eur | optional | – |
| 76 | 204 | In den Zeilen 72, 74 und 75 enthaltene Umsätze, die nach § 15 Absatz 2 und 3 UStG den Vorsteuerabzug ausschließen | betrag_eur | optional | – |
| 77 | 212 | Auf den inländischen Streckenanteil entfallende Umsätze grenzüberschreitender Personenbeförderungen im Luftverkehr (§ 26 Absatz 3 UStG) | betrag_eur | optional | – |
| 78 | 650 | Minderung der Bemessungsgrundlage nach § 17 Absatz 1 Satz 1 in Verbindung mit Absatz 2 Nummer 1 Satz 1 UStG für uneinbringliche Forderungsentgelte (in Abschnitt B enthalten) | betrag_eur | optional | – |

## I. Abziehbare Vorsteuerbeträge (ohne die Berichtigung nach § 15a UStG)

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 79 | 320 | Vorsteuerbeträge aus Rechnungen von anderen Unternehmern (§ 15 Absatz 1 Satz 1 Nummer 1 UStG) | betrag_eur_cent | optional | – |
| 80 | 761 | Vorsteuerbeträge aus innergemeinschaftlichen Erwerben von Gegenständen (§ 15 Absatz 1 Satz 1 Nummer 3 UStG) | betrag_eur_cent | optional | – |
| 81 | 762 | Entstandene Einfuhrumsatzsteuer (§ 15 Absatz 1 Satz 1 Nummer 2 UStG) | betrag_eur_cent | optional | – |
| 82 | 466 | Vorsteuerabzug für die Steuer, die der Abnehmer als Auslagerer nach § 13a Absatz 1 Nummer 6 UStG schuldet (§ 15 Absatz 1 Satz 1 Nummer 5 UStG) | betrag_eur_cent | optional | – |
| 83 | 467 | Vorsteuerbeträge aus Leistungen im Sinne des § 13b UStG (§ 15 Absatz 1 Satz 1 Nummer 4 UStG) | betrag_eur_cent | optional | – |
| 84 | 334 | Vorsteuerbeträge nach dem Durchschnittssatz für bestimmte Körperschaften, Personenvereinigungen und Vermögensmassen (§ 23a UStG) | betrag_eur_cent | optional | – |
| 85 | 759 | Vorsteuerabzug für innergemeinschaftliche Lieferungen neuer Fahrzeuge außerhalb eines Unternehmens (§ 2a UStG) sowie von Kleinunternehmern im Sinne des § 19 Absatz 1 UStG (§ 15 Absatz 4a UStG) | betrag_eur_cent | optional | – |
| 86 | 760 | Vorsteuerbeträge aus innergemeinschaftlichen Dreiecksgeschäften (§ 25b Absatz 5 UStG) | betrag_eur_cent | optional | – |
| 87 | – | Summe der Vorsteuerbeträge (zu übertragen in Zeile 109) | betrag_eur_cent | optional | berechnet |
| 88 | 637 | Minderung der abziehbaren Vorsteuerbeträge nach § 17 Absatz 1 Satz 2 in Verbindung mit Absatz 2 Nummer 1 Satz 1 UStG (in den Zeilen 79, 84 und 85 enthalten) | betrag_eur_cent | optional | Unterabschnitt: Ergänzende Angabe |

## J. Berichtigung des Vorsteuerabzugs (§ 15a UStG)

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 89 | 370 | Sind im Kalenderjahr 2025 Grundstücke, Grundstücksteile, Gebäude oder Gebäudeteile, für die Vorsteuer abgezogen worden ist, erstmals tatsächlich verwendet worden? | ja_nein | optional | Hinweis: 1 = Ja. Bei Ja: je Grundstück/Gebäude auf besonderem Blatt Lage, Zeitpunkt der erstmaligen Verwendung, Art/Umfang der Verwendung im Erstjahr, gesamte Vorsteuer, bereits abgezogene Vorsteuer. |
| 90 | 371 | 1. Grundstücken, Grundstücksteilen, Gebäuden oder Gebäudeteilen, die innerhalb der letzten 10 Jahre erstmals tatsächlich und nicht nur einmalig zur Ausführung von Umsätzen verwendet worden sind? | ja_nein | optional | Unterabschnitt: Haben sich im Jahr 2025 die für den ursprünglichen Vorsteuerabzug maßgebenden Verhältnisse geändert bei · Hinweis: 1 = Ja |
| 91 | 372 | 2. anderen Wirtschaftsgütern und sonstigen Leistungen, die innerhalb der letzten 5 Jahre erstmals tatsächlich und nicht nur einmalig zur Ausführung von Umsätzen verwendet worden sind? | ja_nein | optional | Unterabschnitt: Haben sich im Jahr 2025 die für den ursprünglichen Vorsteuerabzug maßgebenden Verhältnisse geändert bei · Hinweis: 1 = Ja |
| 92 | 369 | 3. Wirtschaftsgütern und sonstigen Leistungen, die nur einmalig zur Ausführung von Umsätzen verwendet worden sind? | ja_nein | optional | Unterabschnitt: Haben sich im Jahr 2025 die für den ursprünglichen Vorsteuerabzug maßgebenden Verhältnisse geändert bei · Hinweis: 1 = Ja |
| 93 | – | Veräußerung | ankreuzfeld | bedingt | Unterabschnitt: Die Verhältnisse, die ursprünglich für die Beurteilung des Vorsteuerabzugs maßgebend waren, haben sich seitdem geändert durch · wenn eine der Fragen Zeile 90 bis 92 mit Ja beantwortet wurde |
| 93 | – | Lieferung im Sinne des § 3 Absatz 1b UStG | ankreuzfeld | bedingt | Unterabschnitt: Die Verhältnisse, die ursprünglich für die Beurteilung des Vorsteuerabzugs maßgebend waren, haben sich seitdem geändert durch · wenn eine der Fragen Zeile 90 bis 92 mit Ja beantwortet wurde |
| 93 | – | Wechsel der Besteuerungsform, § 15a Absatz 7 UStG | ankreuzfeld | bedingt | Unterabschnitt: Die Verhältnisse, die ursprünglich für die Beurteilung des Vorsteuerabzugs maßgebend waren, haben sich seitdem geändert durch · wenn eine der Fragen Zeile 90 bis 92 mit Ja beantwortet wurde |
| 94 | – | Wechsel der Besteuerungsform im Rahmen der Kleinunternehmer-Regelung | ankreuzfeld | bedingt | Unterabschnitt: Die Verhältnisse, die ursprünglich für die Beurteilung des Vorsteuerabzugs maßgebend waren, haben sich seitdem geändert durch · wenn eine der Fragen Zeile 90 bis 92 mit Ja beantwortet wurde |
| 95 | – | Nutzungsänderung, und zwar | ankreuzfeld | bedingt | Unterabschnitt: Die Verhältnisse, die ursprünglich für die Beurteilung des Vorsteuerabzugs maßgebend waren, haben sich seitdem geändert durch · wenn eine der Fragen Zeile 90 bis 92 mit Ja beantwortet wurde |
| 96 | – | Übergang von steuerpflichtiger zu steuerfreier Vermietung oder umgekehrt beziehungsweise Änderung des Verwendungsschlüssels bei gemischt genutzten Grundstücken (insbesondere bei Mieterwechsel). | ankreuzfeld | bedingt | Unterabschnitt: Nutzungsänderung, und zwar · bei Nutzungsänderung (Zeile 95) |
| 97 | – | steuerfreie Vermietung bisher eigengewerblich genutzter Räume oder umgekehrt; Übergang von einer Vermietung für NATO- oder ähnliche Zwecke zu einer nach § 4 Nummer 12 UStG steuerfreien Vermietung. | ankreuzfeld | bedingt | Unterabschnitt: Nutzungsänderung, und zwar · bei Nutzungsänderung (Zeile 95) |
| 98 | – | (ohne aufgedruckte Bezeichnung) | text | bedingt | Unterabschnitt: Nutzungsänderung, und zwar · bei Nutzungsänderung (Zeile 95), sonstiger Fall · Hinweis: Am amtlichen Vordruck (Seite 5, Bildprüfung) hat Zeile 98 ein Ankreuzfeld und ein breites Freitextfeld ohne aufgedruckte Bezeichnung; die Anleitung USt 2 E nennt nur „Zeilen 93 bis 98“ allgemein als Eintragung des Grundes der Änderung. Bezeichnung daher ohne Wortlaut. |
| 99 | – | zu 1. (z. B. Grundstücke, § 15a Absatz 1 Satz 2 UStG) – nachträglich abziehbar | betrag_eur_cent | optional | Unterabschnitt: Vorsteuerberichtigungsbeträge |
| 99 | – | zu 1. (z. B. Grundstücke, § 15a Absatz 1 Satz 2 UStG) – zurückzuzahlen | betrag_eur_cent | optional | Unterabschnitt: Vorsteuerberichtigungsbeträge |
| 100 | – | zu 2. (z. B. andere Wirtschaftsgüter, § 15a Absatz 1 Satz 1 UStG) – nachträglich abziehbar | betrag_eur_cent | optional | Unterabschnitt: Vorsteuerberichtigungsbeträge |
| 100 | – | zu 2. (z. B. andere Wirtschaftsgüter, § 15a Absatz 1 Satz 1 UStG) – zurückzuzahlen | betrag_eur_cent | optional | Unterabschnitt: Vorsteuerberichtigungsbeträge |
| 101 | – | zu 3. (z. B. Wirtschaftsgüter, § 15a Absatz 2 UStG) – nachträglich abziehbar | betrag_eur_cent | optional | Unterabschnitt: Vorsteuerberichtigungsbeträge |
| 101 | – | zu 3. (z. B. Wirtschaftsgüter, § 15a Absatz 2 UStG) – zurückzuzahlen | betrag_eur_cent | optional | Unterabschnitt: Vorsteuerberichtigungsbeträge |
| 102 | 357 | Summe – nachträglich abziehbar (zu übertragen in Zeile 110) | betrag_eur_cent | optional | Unterabschnitt: Vorsteuerberichtigungsbeträge · berechnet |
| 102 | 359 | Summe – zurückzuzahlen (zu übertragen in Zeile 112) | betrag_eur_cent | optional | Unterabschnitt: Vorsteuerberichtigungsbeträge · berechnet |

## K. Berechnung der zu entrichtenden Umsatzsteuer

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 103 | – | Umsatzsteuer auf steuerpflichtige Lieferungen, sonstige Leistungen und unentgeltliche Wertabgaben (aus Zeile 37) | betrag_eur_cent | optional | berechnet |
| 104 | – | Umsatzsteuer auf innergemeinschaftliche Erwerbe (aus Zeile 56) | betrag_eur_cent | optional | berechnet |
| 105 | – | Umsatzsteuer, die vom Auslagerer oder Lagerhalter geschuldet wird (§ 13a Absatz 1 Nummer 6 UStG) (aus Zeile 58) | betrag_eur_cent | optional | berechnet |
| 106 | – | Umsatzsteuer, die vom letzten Abnehmer im innergemeinschaftlichen Dreiecksgeschäft geschuldet wird (§ 25b Absatz 2 UStG) (aus Zeile 64) | betrag_eur_cent | optional | berechnet |
| 107 | – | Umsatzsteuer, die vom Leistungsempfänger nach § 13b UStG geschuldet wird (aus Zeile 68) | betrag_eur_cent | optional | berechnet |
| 108 | – | Zwischensumme | betrag_eur_cent | optional | berechnet |
| 109 | – | Abziehbare Vorsteuerbeträge (aus Zeile 87) | betrag_eur_cent | optional | berechnet |
| 110 | – | Vorsteuerbeträge, die auf Grund des § 15a UStG nachträglich abziehbar sind (aus Zeile 102) | betrag_eur_cent | optional | berechnet |
| 111 | – | Verbleibender Betrag | betrag_eur_cent | optional | berechnet |
| 112 | – | Vorsteuerbeträge, die auf Grund des § 15a UStG zurückzuzahlen sind (aus Zeile 102) | betrag_eur_cent | optional | berechnet |
| 113 | 318 | In Rechnungen unrichtig oder unberechtigt ausgewiesene Steuerbeträge (§ 14c UStG) sowie Steuerbeträge, die nach § 6a Absatz 4 Satz 2 UStG geschuldet werden | betrag_eur_cent | optional | – |
| 114 | 331 | Steuerbeträge, die nach § 17 Absatz 1 Satz 7 UStG geschuldet werden | betrag_eur_cent | optional | – |
| 115 | 391 | Steuer- und Vorsteuerbeträge, die auf frühere Besteuerungszeiträume entfallen (nur für Kleinunternehmer, die § 19 Absatz 1 UStG anwenden) | betrag_eur_cent | bedingt | nur für Kleinunternehmer, die § 19 Absatz 1 UStG anwenden |
| 116 | – | Umsatzsteuer / Überschuss - bitte dem Betrag ein Minuszeichen voranstellen - | betrag_eur_cent | optional | Unterabschnitt: Umsatzsteuer · berechnet |
| 117 | – | Anrechenbare Beträge (aus Zeile 18 der Anlage UN) | betrag_eur_cent | optional | berechnet · Hinweis: Übernahme aus Anlage UN Zeile 18 (Kz 888). |
| 118 | 816 | Verbleibende Umsatzsteuer / Verbleibender Überschuss - bitte dem Betrag ein Minuszeichen voranstellen - (bitte in jedem Fall ausfüllen) | betrag_eur_cent | optional | Unterabschnitt: Verbleibende Umsatzsteuer · berechnet · Hinweis: Vordruck: in jedem Fall ausfüllen; negativ = Überschuss. Wert ergibt sich aus der Berechnung (Zeilen 103–117). |
| 119 | – | Vorauszahlungssoll 2025 (einschließlich Sondervorauszahlung) | betrag_eur_cent | optional | Hinweis: Ohne Kz im Vordruck. |
| 120 | 820 | Noch an die Finanzkasse zu entrichten - Abschlusszahlung - Erstattungsanspruch - bitte dem Betrag ein Minuszeichen voranstellen - (bitte in jedem Fall ausfüllen) | betrag_eur_cent | optional | Unterabschnitt: Noch an die Finanzkasse zu entrichten - Abschlusszahlung - / Erstattungsanspruch · berechnet · Hinweis: Vordruck: in jedem Fall ausfüllen; negativ = Erstattungsanspruch. Ergibt sich aus Zeile 118 abzüglich Zeile 119. |

## Unterschrift

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 121 | – | Die Steuererklärung wurde unter Mitwirkung einer selbständig und eigenverantwortlich tätigen und zur Hilfeleistung in Steuersachen nach §§ 3 und 4 des Steuerberatungsgesetzes befugten Person oder Vereinigung angefertigt. | ankreuzfeld | optional | Hinweis: Kanzleivorgabe: leer lassen (Korrektur 13.12.2026). 1 = Ja |
| 122 | – | Bei der Anfertigung dieser Steuererklärung einschließlich der Anlagen hat mitgewirkt: | text | optional | Hinweis: Kanzleivorgabe: leer lassen (Korrektur 13.12.2026). Eintragungsfeld, 1. Zeile (Zeile 122). |
| 123 | – | (ohne aufgedruckte Bezeichnung; zweite Eintragungszeile zu Zeile 122) | text | optional | Hinweis: Kanzleivorgabe: leer lassen (Korrektur 13.12.2026). Am amtlichen Vordruck (Seite 6, Bildprüfung) trägt Zeile 123 ein weiteres Eintragungsfeld ohne eigene Beschriftung unter der Überschrift der Zeile 122. |
