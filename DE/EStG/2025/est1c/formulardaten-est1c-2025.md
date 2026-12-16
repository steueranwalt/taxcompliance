# Formulardaten: ESt 1 C – VZ 2025

**Stand:** 2026-12-16
**VZ:** 2025

**Quellen:**

- Hauptvordruck ESt 1 C 2025 (Vordruckstand September 2025), Formular-Management-System der Bundesfinanzverwaltung, ID 034039_25 – https://www.formulare-bfinv.de/ffw/action/invoke.do?id=034039_25 (Stand: Vordruck 2025 (Stand September 2025), abgerufen 2026-12-16)
- Anleitung zum Hauptvordruck ESt 1 C 2025 (011_Anleitung_Hauptvordruck_ESt1C_2025.pdf, verlinkt auf der FMS-Seite 034039_25) – https://www.formulare-bfinv.de/ffw/action/invoke.do?id=034039_25 (Stand: Anleitung 2025, abgerufen 2026-12-16)

> Zeilen, Kennzahlen und Bezeichnungen sind am amtlichen Druck-PDF des Vordrucks 2025 (FMS 034039_25) abgeglichen; die Zeilennummer steht im Vordruck unterhalb/neben der jeweiligen Bezeichnung.
> Zeilen mit dem ELSTER-Symbol („e“) im Vordruck: Daten liegen im Regelfall vor und müssen nicht eingetragen werden (Vordruckhinweis, Seite 1); im Katalog nicht gesondert markiert.
> Mitwirkung (Z. 93/94): Kanzleivorgabe: leer lassen (Korrektur 13.12.2026).
> Ankreuzfelder „1 = Ja“ ohne Nein-Option sind ankreuzfeld; Felder mit „1 = Ja / 2 = Nein“ sind ja_nein.
> ERiC-Pfade: Dokumentation nicht offen, daher überall null.
> Hinweis zur Ausfüllpraxis im ELSTER-Portal: siehe DE/elster/praxis/ausfuellhinweise-portal.md.


## Kopf

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 1 | – | Einkommensteuererklärung | ankreuzfeld | optional | – | ja |
| 1 | – | Festsetzung der Arbeitnehmer-Sparzulage | ankreuzfeld | optional | – | ja |
| 2 | – | Erklärung zur Feststellung des verbleibenden Verlustvortrags | ankreuzfeld | optional | – | ja |
| 2 | – | Festsetzung der Mobilitätsprämie | ankreuzfeld | optional | – | ja |
| 3 | – | Steuernummer | steuernummer | bedingt | Falls bereits erteilt (Daten liegen im Regelfall vor) | ja |
| 4 | – | An das Finanzamt | text | bedingt | Falls nicht an das Bundeszentralamt für Steuern (Z. 5) | ja |
| 5 | – | oder an das Bundeszentralamt für Steuern | ankreuzfeld | optional | – | ja |

## Allgemeine Angaben – Steuerpflichtige Person

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 6 | – | Identifikationsnummer – falls erhalten – | identifikationsnummer | bedingt | Falls erhalten | ja |
| 6 | – | Geburtsdatum | datum | bedingt | Falls nicht vorliegend | ja |
| 6 | – | im Sterbefall: Sterbedatum | datum | bedingt | Nur im Sterbefall | ja |
| 7 | – | Name | text | pflicht | – | ja |
| 8 | – | Vorname | text | pflicht | – | ja |
| 9 | – | Titel, akademischer Grad | text | optional | – | ja |
| 10 | – | Ausgeübter Beruf | text | optional | – | ja |
| 11 | – | Straße (derzeitige Adresse) | text | pflicht | – | ja |
| 12 | – | Hausnummer | text | optional | – | ja |
| 12 | – | Hausnummerzusatz | text | optional | – | ja |
| 12 | – | Adressergänzung | text | optional | – | ja |
| 13 | – | Postleitzahl | plz | pflicht | – | ja |
| 14 | – | Wohnort | text | pflicht | – | ja |
| 15 | – | Aktueller Wohnsitzstaat | staat | pflicht | – | ja |
| 16 | – | Geburtsort | text | optional | – | ja |
| 17 | – | Geburtsland | staat | optional | – | ja |
| 18 | – | Staatsangehörigkeit | staat | optional | – | ja |
| 19 | – | Wohnsitzstaat im Kalenderjahr 2025 (falls von Zeile 15 abweichend) | staat | bedingt | Falls vom aktuellen Wohnsitzstaat (Z. 15) abweichend | ja |
| 20 | – | Ggf. weitere Wohnsitzstaaten im Kalenderjahr 2025 | text | bedingt | Falls vorhanden | ja |

## Bankverbindung – Bitte stets angeben –

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 21 | – | IBAN (inländisches Geldinstitut) | iban | bedingt | Entweder Z. 21 (inländisches) oder Z. 22/23 (ausländisches Geldinstitut); Vordruck: „Bitte stets angeben“ – Hinweis: Im Vordruck ist „DE“ vorgedruckt. | ja |
| 22 | – | IBAN (ausländisches Geldinstitut) | iban | bedingt | Falls ausländisches Geldinstitut | ja |
| 23 | – | BIC zur IBAN des ausländischen Geldinstituts | bic | bedingt | Falls Z. 22 ausgefüllt | ja |
| 24 | – | Name eines von der steuerpflichtigen Person abweichenden Kontoinhabers | text | bedingt | Nur bei abweichendem Kontoinhaber – Hinweis: Bei Abtretung bitte amtlichen Abtretungsvordruck einreichen (Vordruckhinweis). | ja |

## Inländische Einkünfte im Kalenderjahr 2025

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 25 | 824 | Einkünfte i. S. d. § 50d Abs. 10 EStG | betrag_eur | bedingt | Nur bei Einkünften i. S. d. § 50d Abs. 10 EStG | ja |
| 25 | 825 | Anrechenbare ausländische Steuer nach § 50d Abs. 10 Satz 5 EStG | betrag_eur_cent | bedingt | Falls Z. 25 (Kz 824) ausgefüllt | ja |

## Einkünfte aus nichtselbständiger Arbeit

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 26 | 109 | Beschäftigung in | text | bedingt | Falls Arbeitslohn ohne inländischen Steuerabzug (Z. 27) – Hinweis: Staat/Ort der Beschäftigung; die Felder „vom“ und „bis“ (Zeitraum) tragen keine eigene Kz. | ja |
| 26 | – | vom | datum | bedingt | Wie Z. 26 Kz 109 | ja |
| 26 | – | bis | datum | bedingt | Wie Z. 26 Kz 109 | ja |
| 27 | 110 | Arbeitslohn, der im Inland nicht dem Steuerabzug unterlegen hat | betrag_eur | bedingt | Nur wenn kein inländischer Steuerabzug | ja |
| 27 | 111 | Werbungskosten dazu | betrag_eur | bedingt | Falls Z. 27 Kz 110 ausgefüllt | ja |
| 28 | 827 | Einkünfte i. S. d. § 50d Abs. 7 EStG | betrag_eur | bedingt | Nur bei Einkünften i. S. d. § 50d Abs. 7 EStG | ja |
| 28 | 828 | Anrechenbare ausländische Steuer nach § 50d Abs. 7 Satz 2 EStG | betrag_eur_cent | bedingt | Falls Z. 28 (Kz 827) ausgefüllt | ja |

## Erträge aus Kapitalvermögen

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 29 | 132 | Erträge aus Kapitalvermögen i. S. d. § 49 Abs. 1 Nr. 5 EStG (ohne Einnahmen in den Zeilen 31 und 32) | betrag_eur | optional | – | ja |
| 30 | – | Ich beantrage die Günstigerprüfung für die in Zeile 29 erklärten Kapitalerträge. | ankreuzfeld | bedingt | Falls Z. 29 ausgefüllt | ja |
| 31 | 115 | Erträge aus Kapitalvermögen i. S. d. § 49 Abs. 1 Nr. 5 EStG, die der tariflichen Einkommensteuer unterliegen (ohne Einnahmen in Zeile 32) | betrag_eur | optional | – | ja |
| 32 | 134 | Erträge aus Kapitalvermögen i. S. d. § 49 Abs. 1 Nr. 5 EStG aus Versicherungsverträgen (§ 20 Abs. 1 Nr. 6 Satz 2 EStG) | betrag_eur | optional | – | ja |

## Anzurechnende Steuern

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 33 | 147 | Kapitalertragsteuer | betrag_eur_cent | optional | – | ja |
| 33 | 154 | Steuerabzugsbeträge nach § 50a EStG (ohne Betrag in Zeile 35) | betrag_eur_cent | optional | – | ja |
| 34 | 152 | Solidaritätszuschlag zu Zeile 33 | betrag_eur_cent | optional | – | ja |
| 35 | 105 | Steuerabzugsbeträge nach § 50a Abs. 7 EStG laut Rentenbezugsmitteilung | betrag_eur_cent | optional | – | ja |
| 35 | 106 | Solidaritätszuschlag zu § 50a Abs. 7 EStG | betrag_eur_cent | optional | – | ja |

## Beschränkung der Anrechenbarkeit der Kapitalertragsteuer nach § 36a EStG

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 36 | 138 | Ich habe Kapitalerträge erzielt, bei denen die Voraussetzungen für eine volle Anrechnung der Kapitalertragsteuer nach § 36a EStG nicht erfüllt sind. | ankreuzfeld | optional | – | ja |

## Veranlagung nach § 50 Abs. 2 EStG

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 37 | 178 | Ich bin Arbeitnehmer und verpflichtet, eine Einkommensteuererklärung abzugeben (§ 50 Abs. 2 Satz 2 Nr. 4 Buchst. a und / oder c EStG). | ankreuzfeld | optional | – | ja |
| 38 | 179 | Ich bin Arbeitnehmer und Staatsangehöriger – eines EU- / EWR-Staates, habe im Hoheitsgebiet eines dieser Staaten oder in der Schweiz meinen Wohnsitz oder gewöhnlichen Aufenthalt oder – der Schweiz, habe in der Schweiz oder in einem EU-Staat meinen Wohnsitz oder gewöhnlichen Aufenthalt und beantrage die Veranlagung zur Einkommensteuer (§ 50 Abs. 2 Satz 2 Nr. 4 Buchst. b EStG). | ankreuzfeld | optional | – | ja |
| 39 | 157 | Ich bin Arbeitnehmer mit Wohnsitz oder gewöhnlichem Aufenthalt in einem Staat außerhalb der EU / des EWR oder der Schweiz, habe außerordentliche Einkünfte i. S. d. § 34 Abs. 1 und Abs. 2 Nr. 2 und 4 EStG (z. B. Abfindungen, Vergütungen für mehrere Jahre) bezogen und beantrage in diesem Zusammenhang die Veranlagung zur Einkommensteuer (§ 50 Abs. 2 Satz 2 Nr. 4 Buchst. d EStG). | ankreuzfeld | optional | – | ja |
| 40 | – | Ich habe Arbeitslohn aus einer inländischen öffentlichen Kasse bezogen und beantrage zur Anrechnung der ausländischen Steuer die Veranlagung zur Einkommensteuer (§ 50 Abs. 2 Satz 2 Nr. 4 Buchst. e EStG). | ankreuzfeld | optional | Hinweis: Zur Anrechnung der ausländischen Steuer bitte die Zeile 28 ausfüllen (Vordruckhinweis). Im Druck-PDF trägt dieses Kästchen keine Kennzahl. | ja |
| 41 | – | Einkünfte aus nichtselbständiger Arbeit, die im Inland dem Steuerabzug unterliegen, laut Anlage N | ankreuzfeld | bedingt | Falls Zeile 37, 38, 39 oder 40 mit „Ja“ beantwortet wurde | ja |

## Angaben zum Progressionsvorbehalt

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 42 | 123 | Einkünfte, die dem Steuerabzug nach § 50a EStG unterliegen | betrag_eur | optional | – | ja |
| 43 | 124 | Summe der Einkünfte, die nicht der deutschen Einkommensteuer unterliegen (ohne Kapitalerträge, die der Abgeltungsteuer unterliegen oder – im Fall von ausländischen Kapitalerträgen – unterliegen würden) | betrag_eur | optional | – | ja |
| 44 | 177 | In Zeile 43 enthaltene außerordentliche Einkünfte i. S. d. §§ 34, 34b EStG | betrag_eur | optional | – | ja |
| 45 | 120 | Einkommensersatzleistungen aus dem Inland, z. B. Elterngeld, Krankengeld, Mutterschaftsgeld – ohne Beträge laut Zeile 20 der Anlage N – | betrag_eur | optional | Hinweis: Im Vordruck grau hinterlegt und mit dem ELSTER-Symbol gekennzeichnet (Daten liegen im Regelfall vor). | ja |
| 46 | 136 | Leistungen aus einem EU- / EWR-Staat, die mit Einkommensersatzleistungen i. S. d. Zeile 45 vergleichbar sind – ohne Beträge laut Zeile 20 der Anlage N – | betrag_eur | optional | – | ja |
| 47 | 180 | Ich bin Staatsangehöriger eines EU- / EWR-Staates, habe im Hoheitsgebiet eines dieser Staaten meinen Wohnsitz oder gewöhnlichen Aufenthalt und habe Einkünfte i. S. d. § 50a Abs. 1 Nr. 1, 2 oder 4 EStG erzielt und beantrage die Veranlagung zur Einkommensteuer (§ 50 Abs. 2 Satz 2 Nr. 5 EStG). | ankreuzfeld | optional | – | ja |
| 48 | – | Die Einkünfte aus Gewerbebetrieb / selbständiger Arbeit / nichtselbständiger Arbeit / Vermietung und Verpachtung / sonstigen Einkünfte, die im Inland dem Steuerabzug unterliegen, sind erklärt in der Anlage / den Anlagen (Bezeichnung der Anlage(n)) | text | bedingt | Falls Zeile 47 mit „Ja“ beantwortet wurde | ja |

## Antrag auf Festsetzung der Arbeitnehmer-Sparzulage

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 49 | 17 | Für alle vom Anbieter und / oder Arbeitgeber übermittelten elektronischen Vermögensbildungsbescheinigungen wird die Festsetzung der Arbeitnehmer-Sparzulage beantragt. | ankreuzfeld | optional | – | ja |
| 50 | – | Name, Adresse des Arbeitgebers | text | bedingt | Bei Antrag auf Arbeitnehmer-Sparzulage | ja |

## Sonderausgaben

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 51 | – | Gezahlte Versorgungsleistungen aus Renten laut Vertrag: Rechtsgrund, Datum des Vertrags | text | bedingt | Bei gezahlten Versorgungsleistungen aus Renten laut Vertrag | ja |
| 51 | 102 | abziehbar (in %) | prozent | bedingt | Wie Z. 51 | ja |
| 51 | 101 | tatsächlich gezahlt | betrag_eur | bedingt | Wie Z. 51 | ja |
| 52 | – | Name und Geburtsdatum der empfangsberechtigten Person | text | bedingt | Wie Z. 51 | ja |
| 53 | 136 | Identifikationsnummer der empfangsberechtigten Person | identifikationsnummer | bedingt | Wie Z. 51 | ja |
| 53 | 153 | Die empfangsberechtigte Person hat ihren Wohnsitz / gewöhnlichen Aufenthalt im Inland | ja_nein | bedingt | Wie Z. 51 – Hinweis: 1 = Ja, 2 = Nein. | ja |
| 54 | 150 | Gezahlte Versorgungsleistungen aus Renten laut gesonderter und einheitlicher Feststellung – abziehbar (in %) | prozent | bedingt | Bei Feststellung – Hinweis: Z. 54 hat im Vordruck keine eigenen Spaltenköpfe; Zuordnung Kz 150 = abziehbar (%) und Kz 151 = Betrag (EUR) ist nur aus der Spaltenlage unter Z. 51 (Kz 102 / 101) abgeleitet. | nein |
| 54 | 151 | Gezahlte Versorgungsleistungen aus Renten laut gesonderter und einheitlicher Feststellung – Betrag | betrag_eur | bedingt | Bei Feststellung – Hinweis: Spaltenlage wie Kz 101 in Z. 51 („tatsächlich gezahlt“); Zuordnung abgeleitet, nicht ausdrücklich beschriftet. | nein |
| 55 | – | Gezahlte Versorgungsleistungen aus Dauernden Lasten laut Vertrag: Rechtsgrund, Datum des Vertrags | text | bedingt | Bei Dauernden Lasten laut Vertrag | ja |
| 55 | 100 | tatsächlich gezahlte Geldleistungen | betrag_eur | bedingt | Wie Z. 55 | ja |
| 56 | – | Name und Geburtsdatum der empfangsberechtigten Person | text | bedingt | Wie Z. 55 | ja |
| 56 | 161 | tatsächlich erbrachte Sachleistungen | betrag_eur | bedingt | Wie Z. 55 | ja |
| 57 | 144 | Identifikationsnummer der empfangsberechtigten Person | identifikationsnummer | bedingt | Wie Z. 55 | ja |
| 57 | 155 | Die empfangsberechtigte Person hat ihren Wohnsitz / gewöhnlichen Aufenthalt im Inland | ja_nein | bedingt | Wie Z. 55 – Hinweis: 1 = Ja, 2 = Nein. | ja |
| 58 | 152 | Gezahlte Versorgungsleistungen aus Dauernden Lasten laut gesonderter und einheitlicher Feststellung | betrag_eur | bedingt | Bei Feststellung | ja |
| 59 | 123 | Spenden und Mitgliedsbeiträge zur Förderung steuerbegünstigter Zwecke an Empfänger im Inland – laut Bestätigungen | betrag_eur | optional | – | ja |
| 59 | 124 | Spenden und Mitgliedsbeiträge zur Förderung steuerbegünstigter Zwecke an Empfänger im Inland – laut Betriebsfinanzamt | betrag_eur | optional | – | ja |
| 60 | 133 | Spenden und Mitgliedsbeiträge zur Förderung steuerbegünstigter Zwecke an Empfänger im EU- / EWR-Ausland – laut Bestätigungen | betrag_eur | optional | – | ja |
| 60 | 134 | Spenden und Mitgliedsbeiträge zur Förderung steuerbegünstigter Zwecke an Empfänger im EU- / EWR-Ausland – laut Betriebsfinanzamt | betrag_eur | optional | – | ja |
| 61 | 127 | Spenden und Mitgliedsbeiträge an politische Parteien (§§ 34g, 10b EStG) – laut Bestätigungen | betrag_eur | optional | – | ja |
| 61 | 128 | Spenden und Mitgliedsbeiträge an politische Parteien (§§ 34g, 10b EStG) – laut Betriebsfinanzamt | betrag_eur | optional | – | ja |
| 62 | 129 | Spenden und Mitgliedsbeiträge an unabhängige Wählervereinigungen (§ 34g EStG) – laut Bestätigungen | betrag_eur | optional | – | ja |
| 62 | 130 | Spenden und Mitgliedsbeiträge an unabhängige Wählervereinigungen (§ 34g EStG) – laut Betriebsfinanzamt | betrag_eur | optional | – | ja |
| 63 | 220 | Spenden in das zu erhaltende Vermögen (Vermögensstock) einer Stiftung: 2025 geleistete Spenden an Empfänger im Inland – laut Bestätigungen | betrag_eur | optional | – | ja |
| 63 | 221 | Spenden in das zu erhaltende Vermögen (Vermögensstock) einer Stiftung: 2025 geleistete Spenden an Empfänger im Inland – laut Betriebsfinanzamt | betrag_eur | optional | – | ja |
| 64 | 226 | 2025 geleistete Spenden an Empfänger im EU- / EWR-Ausland (Vermögensstock) – laut Bestätigungen | betrag_eur | optional | – | ja |
| 64 | 227 | 2025 geleistete Spenden an Empfänger im EU- / EWR-Ausland (Vermögensstock) – laut Betriebsfinanzamt | betrag_eur | optional | – | ja |
| 65 | 212 | Von den Spenden in den Zeilen 63 und 64 sollen 2025 berücksichtigt werden | betrag_eur | optional | – | ja |
| 66 | 214 | 2025 zu berücksichtigende Spenden aus Vorjahren in das zu erhaltende Vermögen (Vermögensstock) einer Stiftung, die bisher noch nicht berücksichtigt wurden | betrag_eur | optional | – | ja |

## Mitteilung von grenzüberschreitenden Steuergestaltungen

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 67 | 195 | Registriernummer | text | bedingt | Nutzer einer grenzüberschreitenden Steuergestaltung nach den §§ 138d ff. AO, deren steuerlicher Vorteil sich erstmals 2025 auswirken soll | ja |
| 68 | 196 | Offenlegungsnummer | text | bedingt | Wie Z. 67 | ja |
| 69 | 197 | Ich habe im Jahr 2025 mindestens eine grenzüberschreitende Steuergestaltung verwirklicht, für die mir noch keine Registriernummer und Offenlegungsnummer vorliegt. | ankreuzfeld | optional | Hinweis: Erläuterungen in formloser Anlage „Ergänzende Angaben zur Steuererklärung“; in Zeile 90 eine „1“ eintragen (Vordruckhinweis). | ja |

## Weitere Angaben

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 70 | – | Ich war vor Begründung der beschränkten Steuerpflicht unbeschränkt steuerpflichtig. | ja_nein | optional | – | ja |
| 71 | – | Meine unbeschränkte Steuerpflicht hat nach dem 31.12.2014 geendet. | ja_nein | bedingt | Falls Zeile 70 mit „Ja“ beantwortet wurde | ja |
| 72 | – | Datum der Beendigung der unbeschränkten Steuerpflicht | datum | bedingt | Falls Zeile 71 mit „Ja“ beantwortet wurde | ja |
| 72 | – | bisher zuständiges Finanzamt, Steuernummer | text | bedingt | Falls Zeile 71 mit „Ja“ beantwortet wurde | ja |
| 73 | – | Ich war in den letzten 10 Jahren vor diesem Zeitpunkt als Deutscher insgesamt mindestens 5 Jahre unbeschränkt steuerpflichtig. | ja_nein | bedingt | Falls Zeile 71 mit „Ja“ beantwortet wurde | ja |
| 74 | – | Zeitraum der unbeschränkten Steuerpflicht – vom | datum | bedingt | Falls Zeile 73 mit „Ja“ beantwortet wurde | ja |
| 74 | – | Zeitraum der unbeschränkten Steuerpflicht – bis | datum | bedingt | Falls Zeile 73 mit „Ja“ beantwortet wurde | ja |
| 75 | – | Im Zeitraum zwischen Beendigung der unbeschränkten Steuerpflicht bis zur Abgabe der Einkommensteuererklärung 2025 lag mein Wohnsitz zumindest zeitweise in einem niedrig besteuernden Gebiet i. S. d. § 2 Abs. 2 AStG. | ja_nein | bedingt | Falls Zeile 73 mit „Ja“ beantwortet wurde | ja |
| 76 | – | a) Mir gehörte am 1.1.2025 eine Beteiligung i. S. d. § 17 EStG an einer inländischen Kapitalgesellschaft / Genossenschaft. | ja_nein | bedingt | Falls Zeile 73 mit „Ja“ beantwortet wurde | ja |
| 77 | – | Erläuterungen (insbesondere Name, Sitz, Art der Tätigkeit der Gesellschaft, zuständiges Finanzamt) zu a) | text | bedingt | Falls Zeile 76 mit „Ja“ beantwortet wurde | ja |
| 78 | – | b) Ich war am 1.1.2025 an einer ausländischen Personengesellschaft beteiligt, die wesentliche wirtschaftliche Interessen i. S. d. § 2 Abs. 1 Nr. 2 und Abs. 3 AStG hatte. | ja_nein | bedingt | Falls Zeile 73 mit „Ja“ beantwortet wurde | ja |
| 79 | – | Erläuterungen (insbesondere Name, Sitz, Art der Tätigkeit der Gesellschaft, zuständiges Finanzamt) zu b) | text | bedingt | Falls Zeile 78 mit „Ja“ beantwortet wurde | ja |
| 80 | – | c) Ich war im Kalenderjahr 2025 allein oder zusammen mit anderen Personen, die der unbeschränkten oder erweitert beschränkten Steuerpflicht (§ 5 AStG) unterliegen, an einer ausländischen Gesellschaft i. S. d. § 7 AStG beteiligt. | ja_nein | bedingt | Falls Zeile 73 mit „Ja“ beantwortet wurde | ja |
| 81 | – | Erläuterungen (insbesondere Name, Sitz, Art der Tätigkeit der Gesellschaft, zuständiges Finanzamt) zu c) | text | bedingt | Falls Zeile 80 mit „Ja“ beantwortet wurde | ja |

## Bevollmächtigte / Empfangsbevollmächtigte / Vermögensverwalter / Verfügungsberechtigte

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 82 | – | Zur Wahrnehmung der steuerlichen Pflichten und Rechte als Bevollmächtigter ist bestellt (§ 80 AO): | ankreuzfeld | optional | – | ja |
| 82 | – | Zum Empfang von Schriftstücken als inländischer Empfangsbevollmächtigter ist bestellt (§ 123 AO): | ankreuzfeld | optional | – | ja |
| 83 | – | Als inländischer Vermögensverwalter ist tätig (§ 34 AO): | ankreuzfeld | optional | – | ja |
| 83 | – | Als Verfügungsberechtigter ist tätig (§ 35 AO): | ankreuzfeld | optional | – | ja |
| 84 | – | Name / Firmenname | text | bedingt | Falls eine der Zeilen 82/83 angekreuzt wurde – Hinweis: Anschrift der in Z. 82/83 bezeichneten Person. | ja |
| 85 | – | Vorname | text | bedingt | Falls eine der Zeilen 82/83 angekreuzt wurde – Hinweis: Anschrift der in Z. 82/83 bezeichneten Person. | ja |
| 86 | – | Straße | text | bedingt | Falls eine der Zeilen 82/83 angekreuzt wurde – Hinweis: Anschrift der in Z. 82/83 bezeichneten Person. | ja |
| 87 | – | Hausnummer | text | bedingt | Falls eine der Zeilen 82/83 angekreuzt wurde – Hinweis: Anschrift der in Z. 82/83 bezeichneten Person. | ja |
| 87 | – | Hausnummerzusatz | text | bedingt | Falls eine der Zeilen 82/83 angekreuzt wurde – Hinweis: Anschrift der in Z. 82/83 bezeichneten Person. | ja |
| 87 | – | Adressergänzung | text | bedingt | Falls eine der Zeilen 82/83 angekreuzt wurde – Hinweis: Anschrift der in Z. 82/83 bezeichneten Person. | ja |
| 88 | – | Postfach | text | bedingt | Falls eine der Zeilen 82/83 angekreuzt wurde – Hinweis: Anschrift der in Z. 82/83 bezeichneten Person. | ja |
| 89 | – | Postleitzahl | plz | bedingt | Falls eine der Zeilen 82/83 angekreuzt wurde – Hinweis: Anschrift der in Z. 82/83 bezeichneten Person. | ja |
| 89 | – | (Wohn-)Ort | text | bedingt | Falls eine der Zeilen 82/83 angekreuzt wurde – Hinweis: Anschrift der in Z. 82/83 bezeichneten Person. | ja |

## Ergänzende Angaben zur Steuererklärung

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 90 | 500 | In dieser Steuererklärung (1 = konnten steuererhebliche Sachverhalte nicht erklärt werden; 2 = wird bewusst eine von der Verwaltungsauffassung abweichende Rechtsauffassung vertreten; 3 = sollen Sachverhalte personell vertieft geprüft werden; 4 = liegen mehrere der vorgenannten Gründe vor (Mehrfachauswahl)) | auswahl | bedingt | Nur wenn einer der genannten Sachverhalte vorliegt; Erläuterung in gesonderter Anlage „Ergänzende Angaben zur Steuererklärung“ | ja |

## Unterschrift

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 91-92 | – | Ich leiste die Unterschrift als steuerpflichtige Person / als Bevollmächtigter (nur in den Fällen des § 150 Abs. 3 AO) | auswahl | bedingt | Nur in den Fällen des § 150 Abs. 3 AO – Hinweis: Die Zeile „Datum, Unterschrift“ (eigenhändige Unterschrift) ist kein Datenfeld und nicht aufgenommen. | ja |

## Mitwirkung bei der Anfertigung

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 93 | – | Die Steuererklärung wurde unter Mitwirkung einer selbständig und eigenverantwortlich tätigen und zur Hilfeleistung in Steuersachen nach den §§ 3 und 4 des Steuerberatungsgesetzes befugten Person oder Vereinigung angefertigt. | ankreuzfeld | optional | Hinweis: Kanzleivorgabe: leer lassen (Korrektur 13.12.2026) | ja |
| 94 | – | Bei der Anfertigung dieser Steuererklärung hat mitgewirkt: | text | optional | Hinweis: Kanzleivorgabe: leer lassen (Korrektur 13.12.2026) | ja |
