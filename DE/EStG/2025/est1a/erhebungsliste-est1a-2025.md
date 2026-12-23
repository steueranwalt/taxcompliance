# Erhebungsliste ESt 1 A 2025 (Hauptvordruck)

**Stand:** 2026-12-16 · **VZ:** 2025 · Maschinenlesbar: [`erhebungsliste-est1a-2025.json`](erhebungsliste-est1a-2025.json) · Feldkatalog: [`feldkatalog-est1a-2025.json`](feldkatalog-est1a-2025.json)

Mitwirkungs- und E-Mail-Angaben werden nicht abgefragt (Kanzleivorgabe). Zeile 38 (Unterschrift) erfolgt handschriftlich bzw. über ELSTER.


## Art der Erklärung / Anträge

- **Was soll das Finanzamt für das Jahr 2025 bearbeiten?** (Pflicht)
  - Hinweis: Mehrfachauswahl möglich. Die Einkommensteuererklärung ist in der Regel anzukreuzen; weitere Kästchen nur bei den jeweiligen Anträgen.
  - Belege: Steuerbescheid des Vorjahres, Aufforderung zur Abgabe des Finanzamts (falls vorhanden)
  - Speist: `z01_est_erklaerung`, `z01_arbeitnehmer_sparzulage`, `z02_kirchensteuer_kapitalertraege`, `z02_verlustvortrag_feststellung`, `z03_mobilitaetspraemie`

## Finanzamt und Steuernummer

- **Wie lautet Ihre Steuernummer? (Falls Ihnen noch keine vergeben wurde, geben Sie das bitte an.)** (bedingt; Falls bereits vergeben)
  - Belege: Letzter Steuerbescheid, Schreiben des Finanzamts
  - Speist: `z04_steuernummer`
- **Welches Finanzamt ist für Sie zuständig?** (Pflicht)
  - Hinweis: Zuständig ist in der Regel das Finanzamt Ihres Wohnsitzes; bei mehreren Wohnungen gelten Sonderregeln (Anleitung „Zuständiges Finanzamt“).
  - Belege: Letzter Steuerbescheid, Schreiben des Finanzamts
  - Speist: `z05_finanzamt`
- **Sind Sie umgezogen und hat sich dadurch das zuständige Finanzamt geändert? Wenn ja: welches war bisher zuständig?** (bedingt; Nur bei Wohnsitzwechsel)
  - Belege: Letzter Steuerbescheid, Meldebescheinigung
  - Speist: `z06_bisheriges_finanzamt`

## Persönliche Angaben

- **Unter welcher Telefonnummer sind Sie tagsüber für Rückfragen erreichbar?** (optional)
  - Belege: –
  - Speist: `z07_telefon_rueckfragen`
- **Wie lauten Ihre steuerliche Identifikationsnummer (11 Ziffern) und Ihr Geburtsdatum?** (Pflicht)
  - Hinweis: Bei Zusammenveranlagung ist „Person A“ die Person, deren Nachname alphabetisch zuerst kommt (bei Gleichheit Vorname, dann das höhere Alter).
  - Belege: Schreiben des Bundeszentralamts für Steuern zur Identifikationsnummer, Lohnsteuerbescheinigung, Steuerbescheid, Personalausweis
  - Speist: `z08_idnr_a`, `z08_geburtsdatum_a`
- **Wird die Erklärung für eine verstorbene Person abgegeben? Wenn ja: Sterbedatum?** (bedingt; Nur im Sterbefall)
  - Belege: Sterbeurkunde, Erbschein (falls vorhanden), Aufstellung der Erben
  - Speist: `z08_sterbedatum_a`
- **Wie lauten Ihr Name, Vorname, ggf. akademischer Titel und Ihr ausgeübter Beruf?** (Pflicht)
  - Belege: Personalausweis, Lohnsteuerbescheinigung
  - Speist: `z09_name_a`, `z10_vorname_a`, `z11_titel_a`, `z12_beruf_a`
- **Welcher Religionsgemeinschaft gehörten Sie am 31.12.2025 an (z. B. evangelisch, römisch-katholisch, keine)? Hat sich das im Jahr 2025 geändert (Austritt, Wechsel, Eintritt)?** (Pflicht)
  - Hinweis: Schlüssel: EV, RK, VD (nicht kirchensteuerpflichtig), weitere laut Anleitung. Änderung nur angeben, wenn sich 2025 etwas geändert hat.
  - Belege: Lohnsteuerbescheinigung (Kirchensteuermerkmal), Kirchenaustritts- / Eintrittsbescheinigung
  - Speist: `z11_religion_a`, `z12_religionsaenderung_a`

## Anschrift

- **Wie lautet Ihre aktuelle Anschrift (Straße, Hausnummer, Zusatz, Adressergänzung, PLZ, Wohnort; bei Wohnsitz im Ausland auch der Staat)?** (Pflicht)
  - Belege: Meldebescheinigung, Personalausweis
  - Speist: `z13_strasse`, `z14_hausnummer`, `z14_hausnummerzusatz`, `z14_adressergaenzung`, `z15_plz_inland`, `z15_plz_ausland`, `z16_wohnort`, `z17_staat`

## Familienstand und Veranlagung

- **Sind oder waren Sie verheiratet bzw. verpartnert? Seit wann verheiratet/verpartnert, verwitwet, geschieden/aufgehoben oder dauernd getrennt (jeweils Datum)?** (bedingt; Nur bei verheirateten / verpartnerten Personen)
  - Hinweis: Bei Scheidung/Aufhebung bitte auch den Tag der Trennung angeben. Nur vorübergehendes Getrenntleben (z. B. auswärtige Tätigkeit) zählt nicht.
  - Belege: Heiratsurkunde / Urkunde zur Lebenspartnerschaft, Scheidungsbeschluss, Sterbeurkunde, Nachweis zum Datum der Trennung
  - Speist: `z18_verheiratet_seit`, `z18_verwitwet_seit`, `z18_geschieden_seit`, `z18_dauernd_getrennt_seit`
- **Haben Sie 2025 mit Ihrem Ehegatten / Lebenspartner im Inland zusammengelebt? Wenn ja: Zusammenveranlagung oder Einzelveranlagung? Haben Sie Gütergemeinschaft vereinbart?** (bedingt; Nur bei Ehegatten / Lebenspartnern)
  - Hinweis: Zusammenveranlagung gilt nur, wenn beide sie wählen; bei Einzelveranlagung gibt jede Person eine eigene Erklärung ab.
  - Belege: Ehevertrag (bei Gütergemeinschaft)
  - Speist: `z19_zusammenveranlagung`, `z19_einzelveranlagung`, `z19_guetergemeinschaft`

## Ehegatte / Lebenspartner

- **Wie lauten die Identifikationsnummer (11 Ziffern) und das Geburtsdatum Ihres Ehegatten / Lebenspartners (Person B)? Bei Sterbefall: Sterbedatum.** (bedingt; Nur bei Zusammenveranlagung)
  - Belege: Schreiben des Bundeszentralamts für Steuern, Lohnsteuerbescheinigung, Sterbeurkunde (im Sterbefall)
  - Speist: `z20_idnr_b`, `z20_geburtsdatum_b`, `z20_sterbedatum_b`
- **Wie lauten Name, Vorname, ggf. akademischer Titel und ausgeübter Beruf von Person B?** (bedingt; Nur bei Zusammenveranlagung)
  - Belege: Personalausweis, Lohnsteuerbescheinigung
  - Speist: `z21_name_b`, `z22_vorname_b`, `z23_titel_b`, `z24_beruf_b`
- **Welcher Religionsgemeinschaft gehörte Person B am 31.12.2025 an? Hat sich das 2025 geändert (Austritt, Wechsel, Eintritt)?** (bedingt; Nur bei Zusammenveranlagung)
  - Belege: Lohnsteuerbescheinigung (Kirchensteuermerkmal), Kirchenaustritts- / Eintrittsbescheinigung
  - Speist: `z23_religion_b`, `z24_religionsaenderung_b`
- **Wohnt Person B an einer anderen Adresse als Sie? Wenn ja: Straße, Hausnummer, Zusatz, Adressergänzung, PLZ, Wohnort, ggf. Staat.** (bedingt; Nur bei Zusammenveranlagung und abweichender Anschrift)
  - Belege: Meldebescheinigung
  - Speist: `z25_strasse_b`, `z26_hausnummer_b`, `z26_hausnummerzusatz_b`, `z26_adressergaenzung_b`, `z27_plz_inland_b`, `z27_plz_ausland_b`, `z28_wohnort_b`, `z29_staat_b`

## Bankverbindung

- **Auf welches Konto sollen Steuererstattungen überwiesen werden? Bitte IBAN (inländisch oder ausländisch), bei ausländischem Konto außerhalb des EU-/EWR-Raums auch die BIC.** (Pflicht)
  - Belege: Kontoauszug, Bankkarte
  - Speist: `z30_iban_inland`, `z31_iban_ausland`, `z32_bic_ausland`
- **Wem gehört das Konto (Sie, Person B oder jemand anderes – z. B. bei Abtretung des Erstattungsanspruchs)?** (Pflicht)
  - Belege: Kontoauszug, Abtretungsvordruck (bei Abtretung)
  - Speist: `z33_kontoinhaber_a`, `z33_kontoinhaber_b`, `z33_kontoinhaber_name`

## Arbeitnehmer-Sparzulage

- **Haben Sie vermögenswirksame Leistungen (z. B. Bausparvertrag, Fondssparplan) und möchten Sie dafür die Arbeitnehmer-Sparzulage beantragen? (Person A und/oder Person B)** (bedingt; Nur wenn der Antrag gestellt werden soll)
  - Hinweis: Ein Anspruch besteht in der Regel nur bis zu einem zu versteuernden Einkommen von 40.000 € (einzeln) bzw. 80.000 € (zusammen veranlagt). Bei Neuverträgen ab 26.05.2018 ist eine Einwilligung zur Datenübermittlung nötig.
  - Belege: Vermögensbildungsbescheinigung (wird von Anbieter / Arbeitgeber elektronisch übermittelt), Vertragsunterlagen zu vermögenswirksamen Leistungen
  - Speist: `z34_kz17_sparzulage_a`, `z34_kz18_sparzulage_b`

## Lohnersatzleistungen

- **Haben Sie 2025 Lohn-/Entgeltersatzleistungen erhalten (z. B. Arbeitslosengeld, Elterngeld, Krankengeld, Mutterschaftsgeld, Insolvenzgeld)? Welcher Betrag laut Bescheinigung – und gab es vergleichbare Leistungen aus einem EU-/EWR-Staat oder der Schweiz?** (optional; Nur wenn Leistungen bezogen wurden und nicht elektronisch gemeldet sind)
  - Hinweis: Die Beträge werden meist elektronisch gemeldet und müssen dann nicht eingetragen werden; nötig nur, wenn Sie eine Bescheinigung erhalten haben, weil die Übermittlung nicht möglich war, oder die Daten abweichen.
  - Belege: Leistungsnachweis / Bescheinigung der Agentur für Arbeit, Krankenkasse, Elterngeldstelle o. Ä., Bescheid des ausländischen Trägers
  - Speist: `z35_kz120_ersatzleistungen_a`, `z36_kz136_vergleichbar_a`
- **Dieselbe Frage für Person B: Lohn-/Entgeltersatzleistungen 2025 und vergleichbare Leistungen aus EU/EWR/Schweiz (Betrag laut Bescheinigung)?** (optional; Nur bei Zusammenveranlagung und bezogenen, nicht elektronisch gemeldeten Leistungen)
  - Belege: Leistungsnachweis / Bescheinigung des Leistungsträgers, Bescheid des ausländischen Trägers
  - Speist: `z35_kz121_ersatzleistungen_b`, `z36_kz137_vergleichbar_b`

## Besonderheiten

- **Gibt es Besonderheiten, die das Finanzamt wissen sollte – z. B. Sachverhalte, die Sie nicht erklären konnten, eine bewusst abweichende Rechtsauffassung, oder einen Sterbefall? (Nur nach Rücksprache mit der Kanzlei beantworten.)** (bedingt; Nur wenn ein entsprechender Sachverhalt vorliegt)
  - Hinweis: Nur ausfüllen, wenn einer der Sachverhalte vorliegt; die Angaben werden gesondert geprüft und können die Bearbeitung verlängern.
  - Belege: Gesonderte Anlage „Ergänzende Angaben zur Steuererklärung“, Aufstellung der Erben / Erbschein (bei Sterbefall)
  - Speist: `z37_kz500_ergaenzende_angaben`
