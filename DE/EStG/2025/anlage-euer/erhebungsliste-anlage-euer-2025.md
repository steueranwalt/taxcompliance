# Erhebungsliste Anlage EÜR 2025

**Stand:** 2026-12-16
**VZ:** 2025
**Maschinenlesbar:** [erhebungsliste-anlage-euer-2025.json](erhebungsliste-anlage-euer-2025.json) · Feldkatalog: [formulardaten-anlage-euer-2025.md](formulardaten-anlage-euer-2025.md)


## Stammdaten des Betriebs

- **Wie lautet der vollständige Name (bei Gesellschaften/Körperschaften die Bezeichnung) und ggf. der Vorname des Betriebsinhabers?** (pflicht)
  - Belege: Gewerbeanmeldung, Steuerbescheid, Handelsregisterauszug (bei Gesellschaften)
  - Felder: z01_name, z02_vorname
- **Unter welcher (Betriebs-)Steuernummer und – falls vorhanden – Wirtschafts-Identifikationsnummer wird der Betrieb geführt?** (pflicht)
  - Erläuterung: Die Wirtschafts-Identifikationsnummer ist nur anzugeben, wenn sie bereits vergeben wurde.
  - Belege: Steuerbescheid, Schreiben des Finanzamts zur Steuernummer, Mitteilung des BZSt zur Wirtschafts-IdNr.
  - Felder: z03_steuernummer, z05_kz101_wirtschafts_idnr
- **Was ist der Schwerpunkt Ihrer betrieblichen Tätigkeit und in welcher Rechtsform führen Sie den Betrieb (z. B. Einzelgewerbetreibender, Freiberufler)?** (pflicht)
  - Belege: Gewerbeanmeldung, Fragebogen zur steuerlichen Erfassung
  - Felder: z06_kz100_art_des_betriebs, z07_rechtsform
- **Handelt es sich um Land- und Forstwirtschaft, einen Gewerbebetrieb oder eine selbständige Tätigkeit (freier Beruf)?** (pflicht)
  - Belege: Fragebogen zur steuerlichen Erfassung, Steuerbescheid Vorjahr
  - Felder: z08_kz103_einkunftsart
- **Wem gehört der Betrieb (Sie allein, Ihr Ehegatte/Lebenspartner oder beide)?** (pflicht)
  - Erläuterung: Grundsätzlich Wert 1; ein anderer Wert kommt nur bei zusammenveranlagten Ehegatten/Lebenspartnern in Betracht.
  - Belege: Gewerbeanmeldung, Fragebogen zur steuerlichen Erfassung
  - Felder: z09_kz104_betriebsinhaber
- **Weicht Ihr Wirtschaftsjahr vom Kalenderjahr ab? Wenn ja: Beginn und Ende.** (bedingt: Nur bei abweichendem Wirtschaftsjahr; bei Land- und Forstwirtschaft immer)
  - Belege: Fragebogen zur steuerlichen Erfassung, Gesellschaftsvertrag
  - Felder: z04_kz131_abweichender_beginn, z04_kz132_abweichendes_ende
- **Wurde der Betrieb 2025 beendet (verkauft, aufgegeben oder unentgeltlich übertragen)?** (bedingt: Nur bei Betriebsbeendigung)
  - Belege: Kaufvertrag, Aufgabeerklärung, Schenkungs-/Übertragungsvertrag
  - Felder: z10_kz111_betrieb_beendet
- **Wurden 2025 Grundstücke oder grundstücksgleiche Rechte aus dem Betrieb entnommen oder verkauft?** (pflicht)
  - Belege: Notarvertrag, Entnahmeerklärung
  - Felder: z11_kz120_grundstuecke_entnommen_veraeussert

## Betriebseinnahmen

- **Sind Sie Kleinunternehmer im Sinne des Umsatzsteuergesetzes (keine Umsatzsteuer ausgewiesen)? Wenn ja: Wie hoch waren die vereinnahmten Betriebseinnahmen 2025 insgesamt, und welcher Teil davon ist nicht steuerbar?** (bedingt: Nur Kleinunternehmer (§ 19 UStG))
  - Belege: Kontoauszüge, Kassenbuch, Ausgangsrechnungen, Einnahmenaufstellung
  - Felder: z12_kz111_kleinunternehmer, z13_kz119_davon_nicht_steuerbar
- **Wenden Sie als Land- oder Forstwirt die Durchschnittssatzbesteuerung (§ 24 UStG) an? Wenn ja: Wie hoch sind die Einnahmen brutto?** (bedingt: Nur Land- und Forstwirte)
  - Belege: Kontoauszüge, Verkaufsbelege, Abrechnungen Abnehmer
  - Felder: z14_kz104_luf_durchschnittssatz
- **Wie hoch waren die Einnahmen 2025, auf die Sie Umsatzsteuer berechnet haben (netto, ohne Umsatzsteuer)?** (bedingt: Nur Regelbesteuerer)
  - Belege: Ausgangsrechnungen, Kontoauszüge, Umsatzsteuer-Voranmeldungen/-Jahreserklärung
  - Felder: z15_kz112_ust_pflichtige_einnahmen
- **Wie hoch waren Einnahmen ohne Umsatzsteuer (steuerfreie Umsätze, nicht steuerbare Einnahmen wie Zuschüsse oder Entschädigungen, Umsätze mit Umsatzsteuerschuld beim Kunden nach § 13b UStG)?** (bedingt: Nur wenn solche Einnahmen vorliegen)
  - Belege: Ausgangsrechnungen, Zuschussbescheide, Kontoauszüge
  - Felder: z16_kz103_ust_freie_einnahmen
- **Wie viel Umsatzsteuer haben Sie 2025 von Ihren Kunden vereinnahmt (inklusive Umsatzsteuer auf Eigenverbrauch/Entnahmen)?** (bedingt: Nur Regelbesteuerer)
  - Belege: Ausgangsrechnungen, Umsatzsteuer-Voranmeldungen
  - Felder: z17_kz140_vereinnahmte_ust
- **Wie viel Umsatzsteuer hat das Finanzamt Ihnen 2025 erstattet oder mit anderen Steuern verrechnet?** (bedingt: Nur wenn Erstattungen/Verrechnungen erfolgt sind)
  - Erläuterung: Zahlungen kurz nach Jahresende/-beginn können abweichend zuzuordnen sein (10-Tage-Regel).
  - Belege: Kontoauszüge, Mitteilungen des Finanzamts, Steuerkonto
  - Felder: z18_kz141_erstattete_ust
- **Haben Sie 2025 Gegenstände des Anlagevermögens verkauft oder privat entnommen (z. B. Maschinen, Fahrzeug)? Zu welchem Preis (ohne Umsatzsteuer)?** (bedingt: Nur bei Verkauf/Entnahme, je Wirtschaftsgut)
  - Belege: Kaufvertrag/Rechnung, Anlageverzeichnis
  - Felder: z19_kz102_veraeusserung_anlagevermoegen
- **Nutzen Sie ein Betriebsfahrzeug auch privat? Wenn ja: Fahrtenbuch oder 1-%-Regelung, Bruttolistenpreis und Anzahl der Monate.** (bedingt: Nur bei privater Nutzung eines Betriebs-Kfz)
  - Belege: Fahrtenbuch, Zulassungsbescheinigung, Kaufvertrag (Bruttolistenpreis)
  - Felder: z20_kz106_private_kfz_nutzung
- **Haben Sie Waren oder Leistungen des Betriebs privat verbraucht oder betriebliche Geräte/Mitarbeiter privat genutzt?** (bedingt: Nur bei Sach-, Nutzungs- oder Leistungsentnahmen)
  - Belege: Warenentnahmeaufstellung, Aufzeichnungen zu Eigenverbrauch
  - Felder: z21_kz108_sonstige_entnahmen

## Betriebsausgaben – Pauschalen und Warenbezug

- **Machen Sie eine Betriebsausgabenpauschale geltend (z. B. 30 %/25 % bei schriftstellerischer, wissenschaftlicher oder künstlerischer Tätigkeit, Kindertagespflege)?** (bedingt: Nur bestimmte Berufsgruppen)
  - Belege: Einnahmenaufstellung, BMF-Schreiben zur Pauschale, Betreuungsverträge (Kindertagespflege)
  - Felder: z24_kz195_pauschale_berufsgruppen
- **Haben Sie einen Weinbaubetrieb (Richtbeträge) oder einen Forstbetrieb (Betriebsausgabenpauschale)?** (bedingt: Nur Weinbau-/Forstbetriebe)
  - Erläuterung: Die Beträge werden aus der Anlage LuF übernommen.
  - Belege: Anlage LuF, Flächenaufstellung/Holzeinschlag
  - Felder: z25_weinbau_richtbetraege, z26_forst_pauschale
- **Wie viel haben Sie 2025 für Waren, Rohstoffe und Hilfsstoffe (inklusive Nebenkosten) bezahlt?** (optional)
  - Belege: Eingangsrechnungen, Kontoauszüge, Kassenbelege
  - Felder: z27_kz100_waren_rohstoffe
- **Wie viel haben Sie für Leistungen Dritter (Subunternehmer, freie Mitarbeiter, Provisionen) bezahlt?** (optional)
  - Belege: Eingangsrechnungen, Honorarabrechnungen
  - Felder: z29_kz110_fremdleistungen
- **Wie hoch waren die Ausgaben für Ihre Arbeitnehmer (Bruttolöhne, Lohnsteuer, Sozialversicherungsbeiträge)?** (optional)
  - Belege: Lohnjournal, Lohnsteuer-Anmeldungen, Beitragsnachweise
  - Felder: z30_kz120_personal

## Betriebsausgaben – Abschreibungen und Anlagevermögen

- **Gibt es Anlagevermögen (Gebäude, Fahrzeuge, Maschinen, Büroausstattung, immaterielle Werte), für das Abschreibung/Sonderabschreibung anfällt oder das 2025 ausgeschieden ist?** (bedingt: Nur bei Anlagevermögen)
  - Belege: Anlageverzeichnis (siehe Erhebungsliste Anlage AVEÜR), AfA-Liste Vorjahr, Anschaffungsrechnungen
  - Felder: z31_kz136_afa_grundstuecke, z32_kz131_afa_immaterielle, z33_kz130_afa_bewegliche, z34_kz134_sonderabschreibungen, z37_kz137_aufloesung_sammelposten, z38_kz135_restbuchwerte_abgaenge
- **Wurden 2025 Investitionsabzugsbeträge nach § 7g in Anspruch genommen/aufgelöst, sodass Anschaffungskosten herabgesetzt werden?** (bedingt: Nur bei Investitionsabzugsbetrag § 7g)
  - Belege: Aufstellung zu § 7g (Erläuterungsblatt), Anschaffungsrechnung
  - Felder: z35_kz138_herabsetzungsbetraege_7g
- **Wie hoch sind die Anschaffungskosten geringwertiger Wirtschaftsgüter, die Sie 2025 sofort als Aufwand erfasst haben (netto bis 800 EUR je Gegenstand)?** (optional)
  - Erläuterung: Sammelposten-Fälle gehören in die Anlage AVEÜR.
  - Belege: Rechnungen, GWG-Aufstellung
  - Felder: z36_kz132_gwg

## Betriebsausgaben – Raumkosten

- **Wie viel Miete/Pacht haben Sie 2025 für Geschäftsräume und betrieblich genutzte Grundstücke gezahlt?** (optional)
  - Belege: Mietvertrag, Kontoauszüge
  - Felder: z39_kz150_miete_pacht_geschaeftsraeume
- **Haben Sie Aufwendungen für eine doppelte Haushaltsführung (z. B. Zweitwohnung am Betriebsort)?** (bedingt: Nur bei doppelter Haushaltsführung)
  - Belege: Mietvertrag Zweitwohnung, Zahlungsnachweise
  - Felder: z40_kz152_doppelte_haushaltsfuehrung
- **Welche sonstigen Kosten hatten Sie für betrieblich genutzte Grundstücke (Nebenkosten, Strom, Reinigung, Instandhaltung; ohne Schuldzinsen und Abschreibung)? Wie viel davon war Instandhaltung?** (optional)
  - Belege: Nebenkostenabrechnung, Handwerkerrechnungen
  - Felder: z41_kz151_sonstige_grundstuecksaufwendungen, z42_kz153_davon_erhaltungsaufwendungen

## Betriebsausgaben – laufende Kosten

- **Wie hoch waren die betrieblichen Telefon-/Internetkosten?** (optional)
  - Erläuterung: Bei gemischter Nutzung nur der betriebliche Anteil.
  - Belege: Telefon-/Internetrechnungen, Aufstellung betrieblicher Anteil
  - Felder: z43_kz280_telekommunikation
- **Welche Übernachtungs- und Reisenebenkosten hatten Sie bei Geschäftsreisen?** (optional)
  - Belege: Hotelrechnungen, Reisekostenaufstellung
  - Felder: z44_kz221_uebernachtung_reisenebenkosten
- **Welche Fortbildungskosten (ohne Reisekosten) hatten Sie?** (optional)
  - Belege: Seminarrechnungen, Teilnahmebescheinigungen
  - Felder: z45_kz281_fortbildung
- **Wie hoch waren die Kosten für Rechts-, Steuerberatung und Buchführung?** (optional)
  - Belege: Rechnungen Steuerberater/Rechtsanwalt
  - Felder: z46_kz194_rechts_steuerberatung
- **Zahlen Sie Miete/Leasing für bewegliche Wirtschaftsgüter (ohne Kfz)?** (optional)
  - Belege: Miet-/Leasingverträge, Kontoauszüge
  - Felder: z47_kz222_miete_leasing_bewegliche
- **Wie hoch waren Reparatur-, Wartungs- und Instandhaltungskosten (ohne Gebäude und Kfz)?** (optional)
  - Belege: Reparaturrechnungen
  - Felder: z48_kz225_erhaltungsaufwendungen
- **Wie hoch waren betriebliche Beiträge, Gebühren, Abgaben und Versicherungen (ohne Gebäude und Kfz)?** (optional)
  - Belege: Versicherungspolicen/-beiträge, Beitragsbescheide (z. B. Kammer)
  - Felder: z49_kz223_beitraege_versicherungen
- **Wie hoch waren die laufenden EDV-Kosten (Software-Abos, Wartung, Beratung)?** (optional)
  - Belege: Rechnungen, Lizenzabrechnungen
  - Felder: z50_kz228_edv_kosten
- **Wie hoch waren Ausgaben für Arbeitsmittel (Bürobedarf, Porto, Fachliteratur)?** (optional)
  - Belege: Kassenbelege, Rechnungen
  - Felder: z51_kz229_arbeitsmittel
- **Wie hoch waren die Kosten für Abfallbeseitigung/Entsorgung und für Verpackung/Transport?** (optional)
  - Belege: Rechnungen Entsorger/Spedition
  - Felder: z52_kz226_abfall_entsorgung, z53_kz227_verpackung_transport
- **Wie hoch waren die Werbekosten?** (optional)
  - Belege: Rechnungen Werbung, Anzeigenbelege
  - Felder: z54_kz224_werbekosten
- **Welche Schuldzinsen haben Sie 2025 für betriebliche Darlehen/Kontokorrent gezahlt – getrennt nach Finanzierung von Anlagevermögen und übrigen Schuldzinsen?** (optional)
  - Erläuterung: Übersteigen die übrigen Schuldzinsen 2.050 EUR, ist zusätzlich die Anlage SZ auszufüllen (Einzelunternehmen).
  - Belege: Darlehensverträge, Zinsbescheinigung der Bank, Kontoauszüge
  - Felder: z55_kz232_schuldzinsen_anlagevermoegen, z56_kz234_uebrige_schuldzinsen
- **Wie hoch waren die gezahlten, abziehbaren Vorsteuerbeträge 2025?** (bedingt: Nur Regelbesteuerer)
  - Belege: Eingangsrechnungen, Umsatzsteuer-Voranmeldungen
  - Felder: z57_kz185_vorsteuer
- **Wie viel Umsatzsteuer haben Sie 2025 an das Finanzamt gezahlt (inklusive Verrechnungen)?** (bedingt: Nur Regelbesteuerer)
  - Belege: Kontoauszüge, Steuerkonto, Umsatzsteuer-Voranmeldungen
  - Felder: z58_kz186_gezahlte_ust
- **Gab es weitere betriebliche Ausgaben, die zu keiner anderen Frage passen (auch zurückgezahlte Corona-Hilfen)?** (optional)
  - Belege: Rechnungen, Kontoauszüge, Rückzahlungsbescheide
  - Felder: z60_kz183_uebrige_betriebsausgaben

## Betriebsausgaben – beschränkt abziehbar

- **Haben Sie Geschenke an Geschäftspartner gemacht? Gesamtbetrag und Betrag der Geschenke je Empfänger über 50 EUR.** (bedingt: Nur bei Geschenken)
  - Belege: Rechnungen, Empfängerliste
  - Felder: z62_kz164_geschenke_nicht_abziehbar, z62_kz174_geschenke_abziehbar
- **Welche Bewirtungsaufwendungen (Restaurant etc. mit Geschäftspartnern) hatten Sie?** (bedingt: Nur bei Bewirtungen)
  - Belege: Bewirtungsbelege mit Anlass und Teilnehmern, Kreditkartenabrechnung
  - Felder: z63_kz165_bewirtung_nicht_abziehbar, z63_kz175_bewirtung_abziehbar
- **Hatten Sie beruflich bedingte Abwesenheiten (Verpflegungsmehraufwand)? Wie viele Tage mit mehr als 8 bzw. 24 Stunden Abwesenheit?** (bedingt: Nur bei Geschäftsreisen)
  - Belege: Reisekostenaufstellung, Fahrtenbuch/Kalender
  - Felder: z64_kz171_verpflegungsmehraufwand
- **Haben Sie ein häusliches Arbeitszimmer (Kosten, Fläche) oder nutzen Sie die Tagespauschale für die Tätigkeit in der häuslichen Wohnung (Anzahl Tage)?** (bedingt: Nur bei häuslichem Arbeitszimmer/Tagespauschale)
  - Belege: Miet-/Kaufvertrag, Nebenkostenabrechnung, Grundriss/Flächenberechnung, Tageaufstellung
  - Felder: z65_kz162_arbeitszimmer_nicht_abziehbar, z65_kz172_arbeitszimmer_abziehbar, z66_kz163_tagespauschale_haeusliche_wohnung
- **Gab es weitere nur beschränkt abziehbare Ausgaben?** (bedingt: Nur wenn vorhanden)
  - Belege: Rechnungen
  - Felder: z67_kz168_sonstige_beschraenkt_nicht_abziehbar, z67_kz177_sonstige_beschraenkt_abziehbar

## Kfz-Kosten und Fahrtkosten

- **Welche Kfz-Kosten hatten Sie: Leasing, Steuern/Versicherung/Maut, sonstige Fahrtkosten (Treibstoff, Reparatur, ÖPNV, Flug), Kosten für privat gehaltene, betrieblich genutzte Fahrzeuge?** (bedingt: Nur bei Fahrzeugnutzung)
  - Erläuterung: AfA und Zinsen des Fahrzeugs stehen in anderen Zeilen.
  - Belege: Leasingvertrag, Versicherungs-/Steuerbescheid, Tankbelege, Reparaturrechnungen, Fahrtenbuch
  - Felder: z68_kz144_kfz_leasing, z69_kz145_kfz_steuern_versicherung_maut, z70_kz146_sonstige_fahrtkosten, z71_kz147_fahrtkosten_nutzungseinlage
- **Wie oft und wie weit fahren Sie von der Wohnung zur ersten Betriebsstätte (einfache Entfernung, Tage) und wie viele Familienheimfahrten hatten Sie?** (bedingt: Nur bei Fahrten Wohnung–Betriebsstätte/Familienheimfahrten)
  - Belege: Fahrtenbuch, Aufstellung Fahrten, Entfernungsnachweis (Routenplaner)
  - Felder: z72_kz142_fahrten_wohnung_betriebsstaette, z73_kz176_entfernungspauschale, z74_kz139_nicht_abziehbare_betraege

## Gewinnkorrekturen

- **Hatten Sie steuerfreie Einnahmen (z. B. Übungsleiter-/Ehrenamtspauschale, Sanierungsgewinne) und dazu gehörende, nicht abziehbare Ausgaben?** (bedingt: Nur bei steuerfreien Einnahmen)
  - Erläuterung: Steuerfreie Einnahmen sind zunächst als Betriebseinnahmen erfasst und werden hier wieder abgezogen.
  - Belege: Zahlungsnachweise, Bescheinigungen, Aufstellung Ausgaben im Zusammenhang
  - Felder: z78_kz240_steuerfrei_3_nr_26, z79_kz241_steuerfrei_3_estg, z80_kz242_steuerfrei_3a_estg, z81_kz243_nicht_abziehbar_3_nr_26, z82_kz244_nicht_abziehbar_3c_abs1, z83_kz245_nicht_abziehbar_3c_abs4
- **Haben Sie Investitionsabzugsbeträge (§ 7g EStG) abgezogen oder früher abgezogene (2022–2024) hinzuzurechnen?** (bedingt: Nur bei Investitionsabzugsbeträgen)
  - Belege: Erläuterungsblatt zu § 7g, Vorjahres-Erklärungen, Anschaffungsrechnungen
  - Felder: z84_kz180_iab_hinzurechnung_2022, z85_kz181_iab_hinzurechnung_2023, z86_kz182_iab_hinzurechnung_2024, z88_kz187_iab_abzug_7g_abs1
- **Gibt es Gewinnzuschläge im Zusammenhang mit Rücklagen/Übertragungen stiller Reserven (§ 6c/§ 6b EStG)?** (bedingt: Nur bei § 6b-Rücklagen)
  - Belege: Aufstellung Rücklagen
  - Felder: z87_kz123_gewinnzuschlag_6c
- **Haben Sie die Gewinnermittlungsart gewechselt (z. B. von Bilanz zu Einnahmenüberschussrechnung oder umgekehrt)?** (bedingt: Nur bei Wechsel der Gewinnermittlungsart)
  - Belege: Übergangsbilanz, Übergangsrechnung
  - Felder: z89_kz250_wechsel_gewinnermittlungsart
- **Sind Sie an Personengesellschaften oder Kostenträgergemeinschaften beteiligt und haben daraus Gewinn-/Verlustanteile in den Betrieb eingebracht?** (bedingt: Nur bei solchen Beteiligungen)
  - Belege: Gewinnfeststellungsbescheid, Gesellschafterbeschluss
  - Felder: z91_kz255_ergebnisanteile_personengesellschaften
- **Sind in den Betriebseinnahmen Erträge aus Investmentfonds (steuerfrei nach InvStG) oder aus Beteiligungen an Kapitalgesellschaften (Teileinkünfteverfahren/§ 8b KStG) enthalten?** (bedingt: Nur bei solchen Erträgen)
  - Belege: Steuerbescheinigung/Jahressteuerbescheinigung der Bank, Ausschüttungsabrechnungen
  - Felder: z93_kz263_invstg_gesamtbetrag, z93_kz264_invstg_korrekturbetrag, z94_kz261_tev_gesamtbetrag, z94_kz262_tev_korrekturbetrag
- **Haben Sie Schuldzinsen in Höhe von mehr als 2.050 EUR (ohne Anlagevermögen) und Überentnahmen? (Ergebnis aus Anlage SZ)** (bedingt: Nur Einzelunternehmen mit Anlage SZ)
  - Belege: Anlage SZ des Vorjahres, Anlage SZ
  - Felder: z96_kz271_hinzurechnungsbetrag_4a

## Rücklagen, Entnahmen und Einlagen

- **Wurden 2025 Rücklagen nach § 6b/6c EStG oder Ausgleichsposten nach § 4g EStG gebildet, auf andere Wirtschaftsgüter übertragen oder aufgelöst?** (bedingt: Nur bei § 6b/§ 4g-Fällen)
  - Belege: Rücklagenspiegel, Erläuterungsblatt, Anschaffungsrechnung des Ersatzgutes
  - Felder: z99_kz187_bildung_ruecklage_6c, z100_kz170_uebertragung_stille_reserven_6c, z101_kz191_bildung_ausgleichsposten_4g, z103_kz120_aufloesung_ruecklage_6c, z104_kz125_aufloesung_ausgleichsposten_4g
- **Wie viel haben Sie 2025 aus dem Betrieb für private Zwecke entnommen (Geld, Waren, Nutzungen) und wie viel privat in den Betrieb eingelegt?** (bedingt: Nur Einzelunternehmen)
  - Belege: Privatkonto/Kontoauszüge, Aufzeichnungen zu Entnahmen/Einlagen
  - Felder: z106_kz122_entnahmen, z107_kz123_einlagen
