# Formulardaten: ESt 1 A – Einkommensteuererklärung 2025 (unbeschränkt Steuerpflichtige)

**Stand der Auswertung:** 16.12.2026

**VZ:** 2025

**Quellen:**

- Hauptvordruck ESt 1 A (2025), Stand September 2025 (FMS der Bundesfinanzverwaltung, Druck-PDF, abgerufen 2026-12-16): <https://www.formulare-bfinv.de/ffw/action/invoke.do?id=034037_25>
- Anleitung 2025 zum Hauptvordruck ESt 1 A (FMS, PDF-Version 2025/4.1.1.0, Oktober 2025, abgerufen 2026-12-16): <https://www.formulare-bfinv.de/ffw/action/invoke.do?id=034036_25anl>

Maschinenlesbar: [`feldkatalog-est1a-2025.json`](feldkatalog-est1a-2025.json). Zeilen und Kennzahlen gelten nur für VZ 2025. Datentypen wie im Feldkatalog-Schema. „Hinweis“ steht in der Spalte Bedingung. Kz ist „–“, wo der Vordruck keine Kennzahl ausdruckt.

Mitwirkungsfelder (Zeilen 39, 40): Kanzleivorgabe: leer lassen (Korrektur 13.12.2026).


## Kopf / Art der Erklärung

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 1 | – | Einkommensteuererklärung | ankreuzfeld | bedingt | Mindestens ein Kästchen in den Zeilen 1 bis 3 ankreuzen (je nach abzugebender Erklärung / beantragter Leistung) | `z01_est_erklaerung` |
| 1 | – | Festsetzung der Arbeitnehmer-Sparzulage | ankreuzfeld | bedingt | Mindestens ein Kästchen in den Zeilen 1 bis 3 ankreuzen (je nach abzugebender Erklärung / beantragter Leistung) – Hinweis: Laut Anleitung in Zeile 1 anzukreuzen, wenn der Antrag auf Arbeitnehmer-Sparzulage gestellt wird (siehe Zeile 34). | `z01_arbeitnehmer_sparzulage` |
| 2 | – | Erklärung zur Festsetzung der Kirchensteuer auf Kapitalerträge | ankreuzfeld | bedingt | Mindestens ein Kästchen in den Zeilen 1 bis 3 ankreuzen (je nach abzugebender Erklärung / beantragter Leistung) – Hinweis: Laut Anleitung in Zeile 2 anzukreuzen (z. B. bei Sperrvermerk zur Kirchensteuer auf Kapitalerträge). | `z02_kirchensteuer_kapitalertraege` |
| 2 | – | Erklärung zur Feststellung des verbleibenden Verlustvortrags | ankreuzfeld | bedingt | Mindestens ein Kästchen in den Zeilen 1 bis 3 ankreuzen (je nach abzugebender Erklärung / beantragter Leistung) | `z02_verlustvortrag_feststellung` |
| 3 | – | Festsetzung der Mobilitätsprämie | ankreuzfeld | bedingt | Mindestens ein Kästchen in den Zeilen 1 bis 3 ankreuzen (je nach abzugebender Erklärung / beantragter Leistung) – Hinweis: Laut Anleitung zusätzlich Anlage Mobilitätsprämie ausfüllen und einreichen. | `z03_mobilitaetspraemie` |
| 4 | – | Steuernummer | steuernummer | bedingt | Soweit bereits vergeben (bei erstmaliger Abgabe ggf. noch nicht vorhanden) – Hinweis: Ziffernanzahl der Steuernummer ist im Vordruck nicht vorgegeben; Schema erlaubt 10 bis 13 Ziffern (nicht amtlich belegt). | `z04_steuernummer` |
| 5 | – | An das Finanzamt | text | Pflicht |  | `z05_finanzamt` |
| 6 | – | Bei Wohnsitzwechsel: bisheriges Finanzamt | text | bedingt | Nur bei Wohnsitzwechsel | `z06_bisheriges_finanzamt` |

## Allgemeine Angaben – Telefon

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 7 | – | Telefonische Rückfragen tagsüber unter Nummer | text | optional |  | `z07_telefon_rueckfragen` |

## Allgemeine Angaben – Steuerpflichtige Person (Ehemann / Person A)

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 8 | – | Identifikationsnummer | identifikationsnummer | Pflicht | Hinweis: Person: Steuerpflichtige Person / Ehemann / Person A. 11 Ziffern. | `z08_idnr_a` |
| 8 | – | Geburtsdatum | datum | Pflicht | Hinweis: Person: Steuerpflichtige Person / Ehemann / Person A. | `z08_geburtsdatum_a` |
| 8 | – | im Sterbefall: Sterbedatum | datum | bedingt | Nur im Sterbefall – Hinweis: Person: Steuerpflichtige Person / Ehemann / Person A. Laut Anleitung zusätzlich Aufstellung der Erben und ggf. Kopie des Erbscheins einreichen und in Zeile 37 eine „1“ eintragen. | `z08_sterbedatum_a` |
| 9 | – | Name | text | Pflicht | Hinweis: Person: Steuerpflichtige Person / Ehemann / Person A. | `z09_name_a` |
| 10 | – | Vorname | text | Pflicht | Hinweis: Person: Steuerpflichtige Person / Ehemann / Person A. | `z10_vorname_a` |
| 11 | – | Titel, akademischer Grad | text | optional | Hinweis: Person: Steuerpflichtige Person / Ehemann / Person A. | `z11_titel_a` |
| 11 | – | Religion am 31.12.2025 | text | Pflicht | Hinweis: Person: Steuerpflichtige Person / Ehemann / Person A. Religionsschlüssel: Evangelisch = EV, Römisch-Katholisch = RK, nicht kirchensteuerpflichtig = VD, weitere laut Anleitung (u. a. AK, FA, FB, FG, FM, FS, IB, IL, IS, IW, JD, JH). Maßgebend ist der Schlüssel am 31.12.2025. | `z11_religion_a` |
| 12 | – | Ausgeübter Beruf | text | optional | Hinweis: Person: Steuerpflichtige Person / Ehemann / Person A. | `z12_beruf_a` |
| 12 | – | Änderung der Religion im Jahr 2025 | auswahl | bedingt | Nur wenn sich die Religionszugehörigkeit 2025 geändert hat – Hinweis: Person: Steuerpflichtige Person / Ehemann / Person A. – Werte: 1 = Austritt; 2 = Wechsel; 3 = Eintritt | `z12_religionsaenderung_a` |
| 13 | – | Straße (derzeitige Adresse) | text | Pflicht |  | `z13_strasse` |
| 14 | – | Hausnummer | text | bedingt | Soweit vorhanden | `z14_hausnummer` |
| 14 | – | Hausnummerzusatz | text | bedingt | Soweit vorhanden | `z14_hausnummerzusatz` |
| 14 | – | Adressergänzung | text | optional |  | `z14_adressergaenzung` |
| 15 | – | Postleitzahl (Inland) | plz | bedingt | Bei Anschrift im Inland (entweder Inland oder Ausland) | `z15_plz_inland` |
| 15 | – | Postleitzahl (Ausland) | text | bedingt | Bei Anschrift im Ausland (entweder Inland oder Ausland) | `z15_plz_ausland` |
| 16 | – | Wohnort | text | Pflicht |  | `z16_wohnort` |
| 17 | – | Staat (falls Anschrift im Ausland) | staat | bedingt | Nur bei Anschrift im Ausland | `z17_staat` |
| 18 | – | Verheiratet / Lebenspartnerschaft begründet seit dem | datum | bedingt | Nur bei verheirateten / verpartnerten Personen (Anleitung zu Zeile 18) | `z18_verheiratet_seit` |
| 18 | – | Verwitwet seit dem | datum | bedingt | Nur wenn die verheiratete / verpartnerte Person verstorben ist | `z18_verwitwet_seit` |
| 18 | – | Geschieden / Lebenspartnerschaft aufgehoben seit dem | datum | bedingt | Nur bei Scheidung / Aufhebung; laut Anleitung zusätzlich Trennungsdatum im Feld „Dauernd getrennt lebend“ eintragen | `z18_geschieden_seit` |
| 18 | – | Dauernd getrennt lebend (Tag der Trennung) | datum | bedingt | Nur bei dauernder Trennung (nicht bei nur vorübergehendem Getrenntleben) | `z18_dauernd_getrennt_seit` |

## Allgemeine Angaben – Veranlagungsart

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 19 | – | Zusammenveranlagung | ankreuzfeld | bedingt | Nur bei Ehegatten / Lebenspartnern, die 2025 im Inland zusammengelebt haben (Anleitung zu Zeile 19) – Hinweis: Ohne Erklärung zur Veranlagungsart unterstellt das Finanzamt laut Anleitung Zusammenveranlagung. | `z19_zusammenveranlagung` |
| 19 | – | Einzelveranlagung von Ehegatten / Lebenspartnern | ankreuzfeld | bedingt | Nur bei Ehegatten / Lebenspartnern, die 2025 im Inland zusammengelebt haben (Anleitung zu Zeile 19) – Hinweis: Bei Einzelveranlagung gibt jede Person eine eigene Erklärung ab. | `z19_einzelveranlagung` |
| 19 | – | Wir haben Gütergemeinschaft vereinbart | ankreuzfeld | bedingt | Nur bei Ehegatten / Lebenspartnern, die 2025 im Inland zusammengelebt haben (Anleitung zu Zeile 19) | `z19_guetergemeinschaft` |

## Allgemeine Angaben – Ehefrau oder Person B

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 20 | – | Identifikationsnummer | identifikationsnummer | bedingt | Nur bei Zusammenveranlagung – Hinweis: Person: Ehefrau / Person B. 11 Ziffern. | `z20_idnr_b` |
| 20 | – | Geburtsdatum | datum | bedingt | Nur bei Zusammenveranlagung – Hinweis: Person: Ehefrau / Person B. | `z20_geburtsdatum_b` |
| 20 | – | im Sterbefall: Sterbedatum | datum | bedingt | Nur im Sterbefall (und bei Zusammenveranlagung) – Hinweis: Person: Ehefrau / Person B. Laut Anleitung zusätzlich Aufstellung der Erben und ggf. Kopie des Erbscheins einreichen und in Zeile 37 eine „1“ eintragen. | `z20_sterbedatum_b` |
| 21 | – | Name | text | bedingt | Nur bei Zusammenveranlagung – Hinweis: Person: Ehefrau / Person B. | `z21_name_b` |
| 22 | – | Vorname | text | bedingt | Nur bei Zusammenveranlagung – Hinweis: Person: Ehefrau / Person B. | `z22_vorname_b` |
| 23 | – | Titel, akademischer Grad | text | optional | Nur bei Zusammenveranlagung – Hinweis: Person: Ehefrau / Person B. | `z23_titel_b` |
| 23 | – | Religion am 31.12.2025 | text | bedingt | Nur bei Zusammenveranlagung – Hinweis: Person: Ehefrau / Person B. Religionsschlüssel: Evangelisch = EV, Römisch-Katholisch = RK, nicht kirchensteuerpflichtig = VD, weitere laut Anleitung (u. a. AK, FA, FB, FG, FM, FS, IB, IL, IS, IW, JD, JH). Maßgebend ist der Schlüssel am 31.12.2025. | `z23_religion_b` |
| 24 | – | Ausgeübter Beruf | text | optional | Nur bei Zusammenveranlagung – Hinweis: Person: Ehefrau / Person B. | `z24_beruf_b` |
| 24 | – | Änderung der Religion im Jahr 2025 | auswahl | bedingt | Nur wenn sich die Religionszugehörigkeit 2025 geändert hat – Hinweis: Person: Ehefrau / Person B. – Werte: 1 = Austritt; 2 = Wechsel; 3 = Eintritt | `z24_religionsaenderung_b` |

## Abweichende Anschrift der Ehefrau oder Person B

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 25 | – | Straße | text | bedingt | Nur wenn die Anschrift von den Zeilen 13 bis 17 abweicht – Hinweis: Person: Ehefrau oder Person B. | `z25_strasse_b` |
| 26 | – | Hausnummer | text | bedingt | Nur wenn die Anschrift von den Zeilen 13 bis 17 abweicht – Hinweis: Person: Ehefrau oder Person B. | `z26_hausnummer_b` |
| 26 | – | Hausnummerzusatz | text | bedingt | Nur wenn die Anschrift von den Zeilen 13 bis 17 abweicht – Hinweis: Person: Ehefrau oder Person B. | `z26_hausnummerzusatz_b` |
| 26 | – | Adressergänzung | text | bedingt | Nur wenn die Anschrift von den Zeilen 13 bis 17 abweicht – Hinweis: Person: Ehefrau oder Person B. | `z26_adressergaenzung_b` |
| 27 | – | Postleitzahl (Inland) | plz | bedingt | Nur wenn die Anschrift von den Zeilen 13 bis 17 abweicht (Inland) – Hinweis: Person: Ehefrau oder Person B. | `z27_plz_inland_b` |
| 27 | – | Postleitzahl (Ausland) | text | bedingt | Nur wenn die Anschrift von den Zeilen 13 bis 17 abweicht (Ausland) – Hinweis: Person: Ehefrau oder Person B. | `z27_plz_ausland_b` |
| 28 | – | Wohnort | text | bedingt | Nur wenn die Anschrift von den Zeilen 13 bis 17 abweicht – Hinweis: Person: Ehefrau oder Person B. | `z28_wohnort_b` |
| 29 | – | Staat (falls Anschrift im Ausland) | staat | bedingt | Nur wenn die abweichende Anschrift im Ausland liegt – Hinweis: Person: Ehefrau oder Person B. | `z29_staat_b` |

## Bankverbindung

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 30 | – | IBAN (inländisches Geldinstitut) | iban | bedingt | Entweder Zeile 30 oder Zeile 31 („Bankverbindung – Bitte stets angeben –“) – Hinweis: Im Vordruck ist „DE“ vorgedruckt. | `z30_iban_inland` |
| 31 | – | IBAN (ausländisches Geldinstitut) | iban | bedingt | Entweder Zeile 30 oder Zeile 31 („Bankverbindung – Bitte stets angeben –“) | `z31_iban_ausland` |
| 32 | – | BIC zur IBAN des ausländischen Geldinstituts | bic | bedingt | Laut Anleitung zusätzlich bei Erstattungen in Länder außerhalb des EU- / EWR-Raums | `z32_bic_ausland` |
| 33 | – | Kontoinhaber/-in: Steuerpflichtige Person / Ehemann / Person A | ankreuzfeld | bedingt | Kontoinhaber/-in angeben (Anleitung): Kästchen A, Kästchen B und / oder Name | `z33_kontoinhaber_a` |
| 33 | – | Kontoinhaber/-in: Ehefrau / Person B | ankreuzfeld | bedingt | Kontoinhaber/-in angeben (Anleitung): Kästchen A, Kästchen B und / oder Name | `z33_kontoinhaber_b` |
| 33 | – | oder: Name (im Fall der Abtretung bitte amtlichen Abtretungsvordruck einreichen) | text | bedingt | Nur wenn der Kontoinhaber eine andere Person ist (z. B. Abtretung) | `z33_kontoinhaber_name` |

## Antrag auf Festsetzung der Arbeitnehmer-Sparzulage

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 34 | 17 | Für alle vom Anbieter und / oder Arbeitgeber übermittelten elektronischen Vermögensbildungsbescheinigungen wird die Festsetzung der Arbeitnehmer-Sparzulage beantragt. – Steuerpflichtige Person / Ehemann / Person A | ankreuzfeld | bedingt | Nur wenn der Antrag auf Festsetzung der Arbeitnehmer-Sparzulage gestellt wird – Hinweis: 1 = Ja | `z34_kz17_sparzulage_a` |
| 34 | 18 | Für alle vom Anbieter und / oder Arbeitgeber übermittelten elektronischen Vermögensbildungsbescheinigungen wird die Festsetzung der Arbeitnehmer-Sparzulage beantragt. – Ehefrau / Person B | ankreuzfeld | bedingt | Nur wenn der Antrag auf Festsetzung der Arbeitnehmer-Sparzulage gestellt wird (und bei Person B) – Hinweis: 1 = Ja | `z34_kz18_sparzulage_b` |

## Einkommensersatzleistungen

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 35 | 120 | Einkommensersatzleistungen, die dem Progressionsvorbehalt unterliegen, z. B. Arbeitslosengeld, Elterngeld, Insolvenzgeld, Krankengeld, Mutterschaftsgeld, Verdienstausfallentschädigung (Infektionsschutzgesetz) – Steuerpflichtige Person / Ehemann / Person A | betrag_eur | optional | e-Zeile: Daten liegen im Regelfall elektronisch vor; Eintrag nur nötig, wenn Leistungsbeträge nicht elektronisch übermittelt wurden oder abweichen (Anleitung zu Zeilen 35 und 36) – Hinweis: Ohne Beträge laut Zeile 20 der Anlage N. EUR, volle Euro. | `z35_kz120_ersatzleistungen_a` |
| 35 | 121 | Einkommensersatzleistungen, die dem Progressionsvorbehalt unterliegen, z. B. Arbeitslosengeld, Elterngeld, Insolvenzgeld, Krankengeld, Mutterschaftsgeld, Verdienstausfallentschädigung (Infektionsschutzgesetz) – Ehefrau / Person B | betrag_eur | optional | e-Zeile: Daten liegen im Regelfall elektronisch vor; Eintrag nur nötig, wenn Leistungsbeträge nicht elektronisch übermittelt wurden oder abweichen (Anleitung zu Zeilen 35 und 36) – Hinweis: Ohne Beträge laut Zeile 20 der Anlage N. EUR, volle Euro. | `z35_kz121_ersatzleistungen_b` |
| 36 | 136 | Leistungen aus einem EU- / EWR-Staat oder der Schweiz, die mit Einkommensersatzleistungen i. S. d. Zeile 35 vergleichbar sind – Steuerpflichtige Person / Ehemann / Person A | betrag_eur | optional | Nur bei vergleichbaren Leistungen aus einem EU- / EWR-Staat oder der Schweiz – Hinweis: Ohne Beträge laut Zeile 20 der Anlage N. EUR, volle Euro. | `z36_kz136_vergleichbar_a` |
| 36 | 137 | Leistungen aus einem EU- / EWR-Staat oder der Schweiz, die mit Einkommensersatzleistungen i. S. d. Zeile 35 vergleichbar sind – Ehefrau / Person B | betrag_eur | optional | Nur bei vergleichbaren Leistungen aus einem EU- / EWR-Staat oder der Schweiz – Hinweis: Ohne Beträge laut Zeile 20 der Anlage N. EUR, volle Euro. | `z36_kz137_vergleichbar_b` |

## Ergänzende Angaben zur Steuererklärung

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 37 | 500 | In dieser Steuererklärung | auswahl | bedingt | Nur wenn einer der genannten Sachverhalte vorliegt; Sachverhalte dann in gesonderter Anlage „Ergänzende Angaben zur Steuererklärung“ erläutern – Hinweis: Laut Anleitung auch „1“ bei Sterbefall (Zeilen 8 / 20) und bei Empfangsvollmacht in Papierform. Der Vordruck nennt „Mehrfachauswahl“ nur für Wert 4. – Werte: 1 = konnten steuererhebliche Sachverhalte nicht erklärt werden.; 2 = wird bewusst eine von der Verwaltungsauffassung abweichende Rechtsauffassung vertreten.; 3 = sollen Sachverhalte personell vertieft geprüft werden.; 4 = liegen mehrere der vorgenannten Gründe vor (Mehrfachauswahl). | `z37_kz500_ergaenzende_angaben` |

## Unterschrift / Mitwirkung

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 39 | – | Die Steuererklärung wurde unter Mitwirkung einer selbständig und eigenverantwortlich tätigen und zur Hilfeleistung in Steuersachen nach den §§ 3 und 4 des Steuerberatungsgesetzes befugten Person oder Vereinigung angefertigt. | ankreuzfeld | optional | Hinweis: Kanzleivorgabe: leer lassen (Korrektur 13.12.2026). 1 = Ja | `z39_mitwirkung_ja` |
| 40 | – | Bei der Anfertigung dieser Steuererklärung hat mitgewirkt: | text | optional | Hinweis: Kanzleivorgabe: leer lassen (Korrektur 13.12.2026). | `z40_mitgewirkt_hat` |
