# Katalog der deutschen Steuererklärungen und -anmeldungen (Ebene 1)

**Stand:** 2026-12-16
**VZ:** 2025
**Maschinenlesbar:** [`erklaerungen-katalog.json`](erklaerungen-katalog.json), Schema [`erklaerungen-katalog.schema.json`](erklaerungen-katalog.schema.json)
**Umfang:** 123 Einträge, davon 18 `schema_vorhanden`, 105 `geplant`, 10 `verifiziert=false`.

**Quellen** (Einzelnachweise je Eintrag in der JSON-Datei):

- Formular-Management-System der Bundesfinanzverwaltung (amtlich), Vordrucke ESt 2025: `https://www.formulare-bfinv.de/ffw/action/invoke.do?id=<ID>` (Stand: Vordruck 2025, abgerufen 2026-12-16)
- BMF-Schreiben vom 29.08.2025 «Standardisierte Einnahmenüberschussrechnung nach § 60 Absatz 4 EStDV; Anlage EÜR 2025» (Anlage EÜR, AVEÜR, SZ, LuF)
- BMF-Schreiben vom 09.12.2024, III C 3 - S 7344/19/10002 :007 «Muster der Umsatzsteuererklärung 2025» (USt 2 A, Anlage UN, Anlage FV; Original-URL beim BMF inzwischen 404, Archivkopie über Internet Archive)
- ELSTER-Hilfe 2025: `help_fein_2025` (ESt 1 B und Anlagen FB/FE-*), `help_fein_95_2025` (ESt 1 D und Anlagen FG-*)
- ELSTER Formularübersicht: <https://www.elster.de/eportal/formulare-leistungen/alleformulare> (abgerufen 2026-12-16; nennt nur Hauptvordrucke/Verfahren, keine Anlagen)
- Gesetze im Internet: <https://www.gesetze-im-internet.de> (Rechtsgrundlagen-Seiten; Paragrafeninhalt nicht Satz für Satz geprüft)

## Aufbau des Repos in drei Ebenen

1. **Ebene 1 – Katalog** (diese Datei): welche Erklärungen/Anmeldungen/Anlagen es gibt und wofür (wer muss abgeben, Rechtsgrundlage, Abgabeweg, Frist-Grundlage).
2. **Ebene 2 – Feldkatalog + JSON Schema je Vordruck**: welche Werte je Erklärung zu erklären sind (Zeile, Kz, Bezeichnung, Datentyp, Pflicht).
3. **Ebene 3 – Erhebungsliste je Vordruck**: welche Angaben und Belege wir dafür vom Mandanten brauchen; sie steuert Datenerhebungen wie `DE/AO/erfassungs-chat`.

Ablage je Vordruck: `DE/<Steuer>/<VZ>/<formular_id>/` mit
`README.md`, `formulardaten-<formular_id>-<VZ>.md`, `feldkatalog-<formular_id>-<VZ>.json`, `<formular_id>-<VZ>.schema.json`, `erhebungsliste-<formular_id>-<VZ>.json` und `erhebungsliste-<formular_id>-<VZ>.md`.
Gemeinsame Schemas: [`schemas/erklaerung-feldkatalog.schema.json`](schemas/erklaerung-feldkatalog.schema.json) und [`schemas/erklaerung-erhebungsliste.schema.json`](schemas/erklaerung-erhebungsliste.schema.json).
Ein neuer Veranlagungszeitraum erhält einen neuen Jahresordner (Zeilen/Kennzahlen verschieben sich zwischen den Jahren).

**Status:** `schema_vorhanden` = Ordner mit `feldkatalog-*.json` existiert (Link); `geplant` = noch nicht erstellt. `anlage-fg` ist nur ein Befund-Ordner (Vordruck ab VZ 2025 entfallen) und daher `geplant` ohne Pfad. `verifiziert` = Existenz und Bezeichnung des Vordrucks für VZ 2025 in einer amtlichen Quelle belegt (FMS, BMF-Schreiben, ELSTER-Hilfe oder ELSTER-Formularübersicht); die Spalten «Wer/Auslöser» und «Rechtsgrundlage» sind nur dort amtlich belegt, wo der Hinweis es sagt.

Abgrenzung: Anmeldungen (`typ = anmeldung`) sind getrennt von Jahreserklärungen geführt. Kirchensteuer hat keinen eigenen Vordruck. Fristen sind nur als Rechtsgrundlage genannt, keine Kalenderdaten (siehe `DE/Verfahrensrecht/Fristenregister-AO-FGO.md`).

## Einkommensteuer (inkl. Anlagen, Feststellung, Gewinnermittlung)

### Hauptvordrucke und Feststellungserklärungen

| Eintrag | Vordruck | Typ | Wer / Auslöser | Rechtsgrundlage | Abgabeweg | Frist | Status | Verif. |
|---|---|---|---|---|---|---|---|---|
| **Einkommensteuererklärung bei unbeschränkter Steuerpflicht** (`est1a`) | ESt 1 A | erklaerung | Unbeschränkt Steuerpflichtige natürliche Personen (§ 1 Abs. 1 EStG), die zur Veranlagung verpflichtet sind oder sie beantragen (§ 25 Abs. 3, § 46 EStG); Zusammenveranlagung: gemeinsame Erklärung. Ansässigkeit im Inland; Schweiz-Bezug (Wohnsitz CH, Inlandseinkünfte) → ESt 1 C bzw. ggf. § 1 Abs. 3 EStG im Vordruck. | § 25 EStG; § 46 EStG; § 149 AO | ELSTER (ERiC); Papier nur soweit keine Pflicht zur elektronischen Übermittlung besteht (§ 25 Abs. 4 EStG) | Jahreserklärung; Abgabefrist nach § 149 Abs. 2 AO (konkrete Daten nicht geführt, Fristenregister: DE/Verfahrensrecht/Fristenregister-AO-FGO.md) | [schema_vorhanden](EStG/2025/est1a/) | ja |
| **Einkommensteuererklärung bei beschränkter Steuerpflicht** (`est1c`) | ESt 1 C | erklaerung | Beschränkt Steuerpflichtige (§ 1 Abs. 4 EStG, inländische Einkünfte nach § 49 EStG), soweit Veranlagung durchzuführen ist (§ 50 EStG); u. a. Personen mit Wohnsitz im Ausland (inkl. Schweiz). | § 1 EStG; § 49 EStG; § 50 EStG; § 25 EStG; § 149 AO | ELSTER (ERiC); Papier nur soweit keine Pflicht zur elektronischen Übermittlung besteht (§ 25 Abs. 4 EStG) | Jahreserklärung; Abgabefrist nach § 149 Abs. 2 AO (konkrete Daten nicht geführt, Fristenregister: DE/Verfahrensrecht/Fristenregister-AO-FGO.md) | geplant | ja |
| **Gesonderte und einheitliche Feststellung von Grundlagen für die Einkommensbesteuerung** (`est1b`) | ESt 1 B | feststellungserklaerung | Rechtsfähige Personenvereinigungen (GbR, OHG, KG), nachrangig deren Beteiligte; bei nicht rechtsfähigen Personenvereinigungen (Erbengemeinschaften, Bruchteilsgemeinschaften) jedes Mitglied/Gemeinschafter, bei Vermögensmassen der Geschäftsführer. Je Unternehmen/Gesellschaft/Gemeinschaft/Gegenstand der Einkunftserzielung eine Erklärung (ELSTER-Hilfe). | § 180 AO; § 181 AO; § 182 AO | ELSTER (ERiC); elektronische Übermittlungspflicht bei Gewinneinkünften | Jahreserklärung; Abgabefrist VZ 2025: 31.07.2026 (Land-/Forstwirte spätestens 7 Monate nach Ablauf des Wirtschaftsjahres 2025/2026); auf Antrag verlängerbar | geplant | ja |
| **Gesonderte Feststellung von Grundlagen für die Einkommensbesteuerung** (`est1d`) | ESt 1 D | feststellungserklaerung | Einzelunternehmer mit Einkünften aus Land- und Forstwirtschaft, Gewerbebetrieb oder freiberuflicher Tätigkeit, die Wohnsitz und Betrieb in Bezirken verschiedener Finanzämter und Gemeinden haben oder innerhalb derselben Wohnsitzgemeinde Betriebe in Bezirken mehrerer Finanzämter unterhalten (ELSTER-Hilfe). | § 180 AO; § 181 AO | ELSTER (ERiC) | Jahreserklärung; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe); Verlängerung auf Antrag möglich | [schema_vorhanden](EStG/2025/est1d/) | ja |
| **E-Bilanz (Taxonomie-Datensatz nach § 5b EStG)** (`e-bilanz`) | – | erklaerung | Bilanzierende Gewerbetreibende/Körperschaften: Bilanz und GuV elektronisch (§ 5b EStG). | § 5b EStG | ERiC/ELSTER (XBRL-Datensatz, keine Formularmaske) | Mit der Steuererklärung; Frist § 149 AO | geplant | nein |

Hinweise:

- `est1a`: Amtlich belegt: FMS-Titel „005 - Hauptvordruck ESt 1 A (2025)“ (ID 034037_25). Kanzleivorgabe: Mitwirkungs- und E-Mail-Felder leer lassen.
- `est1c`: Amtlich belegt: FMS-Titel „011 - Hauptvordruck ESt 1 C (2025)“ (ID 034039_25). Abzugsbeschränkungen für beschränkt Steuerpflichtige (§ 50 EStG).
- `est1b`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025. ELSTER führt auch Erklärungen nach §§ 10f, 10g EStG und § 35c EStG über ESt 1 B + FB + FE-Steuerbegünstigungen bzw. FE-Energetische Maßnahmen. ESt 1 B ist im Katalog nur ein Eintrag; Feld-Schema geplant.
- `est1d`: Amtlich belegt durch ELSTER-Hilfe help_fein_95_2025 (Pflicht zur Abgabe, Anlagenübersicht). Kanzleivorgabe: Kästchen Zustellbevollmächtigter nie ankreuzen. Anlage FG entfällt ab VZ 2025 (siehe Eintrag anlage-fg).
- `e-bilanz`: Nur Hinweis; kein Vordruck. Taxonomien siehe DE/elster-taxonomien-kataloge.md.

### Anlagen zur ESt 1 A / ESt 1 C und Gewinnermittlung

| Eintrag | Vordruck | Typ | Wer / Auslöser | Rechtsgrundlage | Abgabeweg | Frist | Status | Verif. |
|---|---|---|---|---|---|---|---|---|
| **Anlage N – Einkünfte aus nichtselbständiger Arbeit** (`anlage-n`) | Anlage N | anlage | Arbeitnehmer/Versorgungsempfänger mit Lohneinkünften (je Person). | § 19 EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage N-AUS – Ausländische Einkünfte aus nichtselbständiger Arbeit** (`anlage-n-aus`) | Anlage N-AUS | anlage | Arbeitnehmer mit ausländischen Einkünften aus nichtselbständiger Arbeit (Näheres laut Anleitung zum Vordruck, nicht im Katalog geführt). | § 19 EStG; § 34c EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage N-Doppelte Haushaltsführung – Mehraufwendungen für doppelte Haushaltsführung** (`anlage-n-dhf`) | Anlage N-Doppelte Haushaltsführung | anlage | Arbeitnehmer mit beruflich veranlasster doppelter Haushaltsführung. | § 9 EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage S – Einkünfte aus selbständiger Arbeit** (`anlage-s`) | Anlage S | anlage | Freiberufler/selbständig Tätige. | § 18 EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage G – Einkünfte aus Gewerbebetrieb** (`anlage-g`) | Anlage G | anlage | Gewerbetreibende Einzelunternehmer und Mitunternehmer (Gewinnanteile). | § 15 EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage L – Einkünfte aus Land- und Forstwirtschaft** (`anlage-l`) | Anlage L | anlage | Land- und Forstwirte. | § 13 EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage V – Einkünfte aus Vermietung und Verpachtung** (`anlage-v`) | Anlage V | anlage | Eigentümer/Vermieter vermieteter inländischer und ausländischer Objekte. | § 21 EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | [schema_vorhanden](EStG/2025/anlage-v/) | ja |
| **Anlage KAP – Einkünfte aus Kapitalvermögen** (`anlage-kap`) | Anlage KAP | anlage | Bezieher von Kapitalerträgen, soweit Veranlagung/Günstigerprüfung/fehlender Steuerabzug. | § 20 EStG; § 32d EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage KAP-BET – Einkünfte aus Kapitalvermögen aus Beteiligungen (gesonderte Feststellung)** (`anlage-kap-bet`) | Anlage KAP-BET | anlage | Beteiligte mit Kapitalerträgen aus Personengesellschaften/Gemeinschaften. | § 20 EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage KAP-INV – Investmenterträge** (`anlage-kap-inv`) | Anlage KAP-INV | anlage | Anleger mit Investmenterträgen nach InvStG. | § 20 EStG; § 16 InvStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage AUS – Ausländische Einkünfte und Steuern** (`anlage-aus`) | Anlage AUS | anlage | Steuerpflichtige mit ausländischen Einkünften (Anrechnung/Abzug ausländischer Steuern, Schweiz-Bezug). | § 34c EStG; § 34d EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage SO – Sonstige Einkünfte** (`anlage-so`) | Anlage SO | anlage | Bezieher sonstiger Einkünfte (u. a. private Veräußerungsgeschäfte, Unterhaltsleistungen). | § 22 EStG; § 23 EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage R – Renten und andere Leistungen** (`anlage-r`) | Anlage R | anlage | Rentenbezieher (inländische Renten). | § 22 EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage R-AUS – Renten und andere Leistungen aus dem Ausland** (`anlage-r-aus`) | Anlage R-AUS | anlage | Bezieher ausländischer Renten (u. a. Schweiz). | § 22 EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage R-AV/bAV – Leistungen aus Altersvorsorgeverträgen und betrieblicher Altersversorgung** (`anlage-r-av-bav`) | Anlage R-AV/bAV | anlage | Bezieher von Leistungen aus AV-Verträgen/bAV. | § 22 Nr. 5 EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage AV – Altersvorsorgebeiträge (Zulage/Sonderausgabenabzug)** (`anlage-av`) | Anlage AV | anlage | Personen mit Altersvorsorgeverträgen (Riester). | § 10a EStG; § 79 EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage Kind – Angaben zu Kindern** (`anlage-kind`) | Anlage Kind | anlage | Eltern mit Kindern (je Kind eine Anlage). | § 32 EStG; § 62 EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage Unterhalt – Unterhaltsaufwendungen an bedürftige Personen** (`anlage-unterhalt`) | Anlage Unterhalt | anlage | Steuerpflichtige mit Unterhaltsleistungen nach § 33a Abs. 1 EStG. | § 33a EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage U – Unterhaltsleistungen an den geschiedenen/dauernd getrennt lebenden Ehegatten (Realsplitting)** (`anlage-u`) | Anlage U | anlage | Steuerpflichtige, die Unterhalt an den geschiedenen/getrennt lebenden Ehegatten leisten. | § 10 EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage Sonderausgaben – Sonderausgaben** (`anlage-sonderausgaben`) | Anlage Sonderausgaben | anlage | Steuerpflichtige mit Sonderausgaben (Spenden, Kirchensteuer, Ausbildungskosten u. a.). | § 10 EStG; § 10b EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage Außergewöhnliche Belastungen – Außergewöhnliche Belastungen** (`anlage-agb`) | Anlage Außergewöhnliche Belastungen | anlage | Steuerpflichtige mit außergewöhnlichen Belastungen. | § 33 EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage Haushaltsnahe Aufwendungen – Haushaltsnahe Aufwendungen** (`anlage-haushaltsnahe`) | Anlage Haushaltsnahe Aufwendungen | anlage | Steuerpflichtige mit haushaltsnahen Beschäftigungen/Dienstleistungen/Handwerkerleistungen. | § 35a EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage Vorsorgeaufwand – Vorsorgeaufwendungen** (`anlage-vorsorgeaufwand`) | Anlage Vorsorgeaufwand | anlage | Steuerpflichtige mit Vorsorgeaufwendungen (Kranken-/Pflege-/Rentenversicherung). | § 10 EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage WA-ESt – Weitere Angaben zur Einkommensteuer** (`anlage-wa-est`) | Anlage WA-ESt | anlage | Steuerpflichtige mit zusätzlich erklärungsrelevanten Angaben (Zusatzbogen). | § 25 EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage Energetische Maßnahmen – Steuerermäßigung für energetische Maßnahmen** (`anlage-energetische-massnahmen`) | Anlage Energetische Maßnahmen | anlage | Eigentümer selbst genutzter Wohnimmobilien mit energetischen Maßnahmen. | § 35c EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage Mobilitätsprämie – Mobilitätsprämie** (`anlage-mobilitaetspraemie`) | Anlage Mobilitätsprämie | anlage | Geringverdienende Fernpendler mit Verlust, die die Prämie beantragen (Existenz VZ 2025 prüfen). | § 101 EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage 34a – Begünstigung des nicht entnommenen Gewinns** (`anlage-34a`) | Anlage 34a | anlage | Gewinneinkünfte-Bezieher mit Antrag auf Thesaurierungsbegünstigung. | § 34a EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage EÜR – Einnahmenüberschussrechnung** (`anlage-euer`) | Anlage EÜR | anlage | Gewinnermittler nach § 4 Abs. 3 EStG (Gewerbe, Freiberuf, Land-/Forstwirtschaft), soweit keine Bilanzierung. | § 4 EStG; § 60 EStDV | ELSTER (ERiC); Übermittlungspflicht nach § 60 Abs. 4 EStDV (Härtefall: Papier) | Mit der ESt-/KSt-/Feststellungserklärung; Frist § 149 Abs. 2 AO | [schema_vorhanden](EStG/2025/anlage-euer/) | ja |
| **Anlage AVEÜR – Anlageverzeichnis zur EÜR** (`anlage-aveuer`) | Anlage AVEÜR | anlage | Alle Gewinnermittler nach § 4 Abs. 3 EStG (Anlage AVEÜR ist notwendiger Bestandteil der EÜR). | § 4 EStG; § 7 EStG | Mit der Anlage EÜR (ELSTER/ERiC) | Mit der EÜR | [schema_vorhanden](EStG/2025/anlage-aveuer/) | ja |
| **Anlage SZ – Schuldzinsen zur EÜR** (`anlage-sz`) | Anlage SZ | anlage | Einzelunternehmen, bei denen die im Wirtschaftsjahr angefallenen Schuldzinsen (ohne Schuldzinsen für Darlehen zur Finanzierung von AK/HK des Anlagevermögens) 2.050 Euro übersteigen. | § 4 EStG | Mit der Anlage EÜR (ELSTER/ERiC) | Mit der EÜR | [schema_vorhanden](EStG/2025/anlage-sz/) | ja |
| **Anlage 13a – Ermittlung des Gewinns aus Land- und Forstwirtschaft nach § 13a EStG** (`anlage-13a`) | Anlage 13a | anlage | Land- und Forstwirte mit Gewinnermittlung nach Durchschnittssätzen. | § 13a EStG | ELSTER (ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage Sonstiges – Sonstige Angaben und Anträge** (`anlage-sonstiges`) | Anlage Sonstiges | anlage | Je nach Sachverhalt; Anwendungsbereich laut Anleitung zum Vordruck (nicht im Katalog geführt). | – | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage FW – Förderung des Wohneigentums** (`anlage-fw`) | Anlage FW | anlage | Je nach Sachverhalt; Anwendungsbereich laut Anleitung zum Vordruck (nicht im Katalog geführt). | – | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage N-Gre – Grenzgänger** (`anlage-n-gre`) | Anlage N-Gre | anlage | Je nach Sachverhalt; Anwendungsbereich laut Anleitung zum Vordruck (nicht im Katalog geführt). | – | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage AV13a** (`anlage-av13a`) | Anlage AV13a | anlage | Je nach Sachverhalt; Anwendungsbereich laut Anleitung zum Vordruck (nicht im Katalog geführt). | – | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage 32c – Tarifermäßigung bei Einkünften aus Land- und Forstwirtschaft** (`anlage-32c`) | Anlage 32c | anlage | Je nach Sachverhalt; Anwendungsbereich laut Anleitung zum Vordruck (nicht im Katalog geführt). | § 32c EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage 34b – Einkünfte aus außerordentlichen Holznutzungen** (`anlage-34b`) | Anlage 34b | anlage | Je nach Sachverhalt; Anwendungsbereich laut Anleitung zum Vordruck (nicht im Katalog geführt). | § 34b EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage Zinsschranke** (`anlage-zinsschranke`) | Anlage Zinsschranke | anlage | Je nach Sachverhalt; Anwendungsbereich laut Anleitung zum Vordruck (nicht im Katalog geführt). | § 4h EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | geplant | ja |
| **Anlage V-FeWo – Einkünfte aus Vermietung von Ferienwohnungen** (`anlage-v-fewo`) | Anlage V-FeWo | anlage | Eigentümer/Vermieter; Abgrenzung zur Anlage V laut Anleitung zum Vordruck. | § 21 EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | [schema_vorhanden](EStG/2025/anlage-v-fewo/) | ja |
| **Anlage V-Sonstige – Sonstige Einkünfte aus Vermietung und Verpachtung** (`anlage-v-sonstige`) | Anlage V-Sonstige | anlage | Eigentümer/Vermieter; Abgrenzung zur Anlage V laut Anleitung zum Vordruck. | § 21 EStG | Mit dem Hauptvordruck (ELSTER/ERiC) | Mit der ESt-Erklärung; Frist § 149 Abs. 2 AO | [schema_vorhanden](EStG/2025/anlage-v-sonstige/) | ja |
| **Anlage LuF (zur Anlage EÜR)** (`anlage-luf`) | Anlage LuF | anlage | Land-/Forstwirte mit Gewinnermittlung nach § 4 Abs. 3 EStG, soweit Richtbeträge für Weinbaubetriebe bzw. pauschale Betriebsausgaben für Holznutzungen nach § 51 EStDV geltend gemacht werden. | § 4 EStG; § 51 EStDV; § 60 EStDV | ELSTER (ERiC); Übermittlungspflicht nach § 60 Abs. 4 EStDV | Mit der EÜR; Frist § 149 Abs. 2 AO | geplant | ja |

Hinweise:

- `anlage-n`: Amtlich belegt: FMS-Titel „055 - Anlage N (2025) - für Einkünfte aus nichtselbständiger Arbeit“ (Vordruck 2025, ID 034027_25).
- `anlage-n-aus`: Amtlich belegt: FMS-Titel „057 - Anlage N-AUS (2025) - Ausländische Einkünfte aus nichtselbständiger Arbeit“ (Vordruck 2025, ID 034099_25).
- `anlage-n-dhf`: Amtlich belegt: FMS-Titel „056 - Anlage N-Doppelte Haushaltsführung (2025) – Mehraufwendungen für doppelte Haushaltsführung bei Einkünften aus nichtselbständiger Arbeit“ (Vordruck 2025, ID 034027d_25).
- `anlage-s`: Amtlich belegt: FMS-Titel „064 - Anlage S (2025) - Einkünfte aus selbständiger Arbeit“ (Vordruck 2025, ID 034095_25).
- `anlage-g`: Amtlich belegt: FMS-Titel „031 - Anlage G (2025) - für Einkünfte aus Gewerbebetrieb“ (Vordruck 2025, ID 034094_25).
- `anlage-l`: Amtlich belegt: FMS-Titel „050 - Anlage L (2025) - für Einkünfte aus Land- und Forstwirtschaft“ (Vordruck 2025, ID 034026_25).
- `anlage-v`: Amtlich belegt: FMS-Titel „080 - Anlage V (2025) - für Einkünfte aus Vermietung und Verpachtung“ (Vordruck 2025, ID 034032_25).
- `anlage-kap`: Amtlich belegt: FMS-Titel „040 - Anlage KAP (2025) - für Einkünfte aus Kapitalvermögen / Anrechnung von Steuern“ (Vordruck 2025, ID 034024_25).
- `anlage-kap-bet`: Amtlich belegt: FMS-Titel „041 - Anlage KAP-BET (2025) - Einkünfte aus Kapitalvermögen / Anrechnung von Steuern lt. gesonderter und einheitlicher Feststellung (Beteiligungen)“ (Vordruck 2025, ID 035003_25).
- `anlage-kap-inv`: Amtlich belegt: FMS-Titel „042 - Anlage KAP-INV (2025) – Investmenterträge, die nicht dem inländischen Steuerabzug unterlegen haben“ (Vordruck 2025, ID 035004_25).
- `anlage-aus`: Amtlich belegt: FMS-Titel „019 - Anlage AUS (2025) – Ausländische Einkünfte und Steuern“ (Vordruck 2025, ID 034010_25).
- `anlage-so`: Amtlich belegt: FMS-Titel „065 - Anlage SO (2025) - für sonstige Einkünfte (ohne Renten und ohne Leistungen aus Altersvorsorgeverträgen)“ (Vordruck 2025, ID 034029_25).
- `anlage-r`: Amtlich belegt: FMS-Titel „060 - Anlage R (2025) – Renten und andere Leistungen aus dem Inland (ohne Leistungen aus Altersvorsorgeverträgen und aus der betrieblichen Altersversorgung)“ (Vordruck 2025, ID 034028_25).
- `anlage-r-aus`: Amtlich belegt: FMS-Titel „061 - Anlage R-AUS (2025) - Renten und andere Leistungen aus ausländischen Versicherungen / ausländischen Rentenverträgen / ausländischen betrieblichen Versorgungseinrichtungen“ (Vordruck 2025, ID 035011_25).
- `anlage-r-av-bav`: Amtlich belegt: FMS-Titel „062 - Anlage R-AV / bAV (2025) - Leistungen aus zertifizierten Altersvorsorgeverträgen und aus der inländischen betrieblichen Altersversorgung“ (Vordruck 2025, ID 035012_25).
- `anlage-av`: Amtlich belegt: FMS-Titel „020 - Anlage AV (2025) – Angaben zur steuerlichen Förderung von Altersvorsorgebeiträgen (sog. Riester-Verträge)“ (Vordruck 2025, ID 034011_25).
- `anlage-kind`: Amtlich belegt: FMS-Titel „045 - Anlage Kind (2025)“ (Vordruck 2025, ID 034025_25).
- `anlage-unterhalt`: Amtlich belegt: FMS-Titel „075 - Anlage Unterhalt (2025) - für Unterhaltsleistungen an bedürftige Personen“ (Vordruck 2025, ID 034031_25).
- `anlage-u`: Amtlich belegt: FMS-Titel „070 - Anlage U (2025) - für Unterhaltsleistungen an den geschiedenen oder dauernd getrennt lebenden Ehegatten / Lebenspartner“ (Vordruck 2025, ID 034047_25).
- `anlage-sonderausgaben`: Amtlich belegt: FMS-Titel „013 - Anlage Sonderausgaben (2025) - Angaben zu Sonderausgaben wie Kirchensteuer, Zuwendungen (Spenden und Mitgliedsbeiträge), Berufsausbildungskosten und weitere Aufwendungen“ (Vordruck 2025, ID 035006_25).
- `anlage-agb`: Amtlich belegt: FMS-Titel „012 - Anlage Außergewöhnliche Belastungen (2025) - Außergewöhnliche Belastungen, Behinderten-Pauschbetrag, Hinterbliebenen-Pauschbetrag, Pflege-Pauschbetrag“ (Vordruck 2025, ID 035007_25).
- `anlage-haushaltsnahe`: Amtlich belegt: FMS-Titel „014 - Anlage Haushaltsnahe Aufwendungen (2025) – Haushaltsnahe Beschäftigungsverhältnisse, Dienstleistungen und Handwerkerleistungen“ (Vordruck 2025, ID 035009_25).
- `anlage-vorsorgeaufwand`: Amtlich belegt: FMS-Titel „083 - Anlage Vorsorgeaufwand (2025) - Angaben zu Vorsorgeaufwendungen“ (Vordruck 2025, ID 034098_25).
- `anlage-wa-est`: Amtlich belegt: FMS-Titel „017 - Anlage WA-ESt (2025) - Weitere Angaben und Anträge in Fällen mit Auslandsbezug“ (Vordruck 2025, ID 034138_25).
- `anlage-energetische-massnahmen`: Amtlich belegt: FMS-Titel „015 - Anlage Energetische Maßnahmen (2025) - Aufwendungen für energetische Maßnahmen bei zu eigenen Wohnzwecken genutzten Gebäuden“ (Vordruck 2025, ID 035010_25).
- `anlage-mobilitaetspraemie`: Amtlich belegt: FMS-Titel „135 - Anlage Mobilitätsprämie (2025) - Angaben zum Antrag auf Festsetzung der Mobilitätsprämie“ (Vordruck 2025, ID 035014_25). Rechtsgrundlage § 101 EStG nicht erneut geprüft.
- `anlage-34a`: Amtlich belegt: FMS-Titel „115 Anlage 34a (2025) – Begünstigung des nicht entnommenen Gewinns (§ 34 a EStG)“ (Vordruck 2025, ID 034096_25).
- `anlage-euer`: Amtlich belegt: BMF-Schreiben vom 29.08.2025 „Standardisierte Einnahmenüberschussrechnung nach § 60 Absatz 4 EStDV; Anlage EÜR 2025“. Körperschaften übermitteln auf der Anlage EÜR nur die Betriebseinnahmen/-ausgaben bis Zeile 75 (Rest auf Anlage GK). Härtefall: Papiervordruck auf Antrag.
- `anlage-aveuer`: Amtlich belegt (BMF-Schreiben 29.08.2025): „notwendiger Bestandteil der Einnahmenüberschussrechnung“.
- `anlage-sz`: Amtlich belegt (BMF-Schreiben 29.08.2025): Angaben der Anlage SZ sind bei Überschreiten von 2.050 Euro notwendiger Bestandteil der EÜR.
- `anlage-13a`: Amtlich belegt: FMS-Titel „052 - Anlage 13a (2025) Gewinnermittlung nach Durchschnittssätzen“ (Vordruck 2025, ID 035002_25).
- `anlage-sonstiges`: Amtlich belegt: FMS-Titel „016 - Anlage Sonstiges (2025) - Sonstige Angaben und Anträge“ (Vordruck 2025, ID 035008_25). Rechtsgrundlage/Anwendungsbereich nicht gegen die Anleitung geprüft.
- `anlage-fw`: Amtlich belegt: FMS-Titel „030 - Anlage FW (2025) - zur Förderung des Wohneigentums“ (Vordruck 2025, ID 034022_25). Rechtsgrundlage/Anwendungsbereich nicht gegen die Anleitung geprüft.
- `anlage-n-gre`: Amtlich belegt: FMS-Titel „058 - Anlage N-Gre 2025 Grenzgänger“ (Vordruck 2025, ID 034049_25). Rechtsgrundlage/Anwendungsbereich nicht gegen die Anleitung geprüft.
- `anlage-av13a`: Amtlich belegt: FMS-Titel „053 - Anlage AV13a (2025)“ (Vordruck 2025, ID 035001_25). Rechtsgrundlage/Anwendungsbereich nicht gegen die Anleitung geprüft.
- `anlage-32c`: Amtlich belegt: FMS-Titel „051 - Anlage 32c (2025) – Tarifermäßigung bei Einkünften aus Land- und Forstwirtschaft“ (Vordruck 2025, ID 035015_25). Rechtsgrundlage/Anwendungsbereich nicht gegen die Anleitung geprüft.
- `anlage-34b`: Amtlich belegt: FMS-Titel „120 – Anlage 34b (2025) – Einkünfte aus außerordentlichen Holznutzungen nach § 34b EStG“ (Vordruck 2025, ID 035005_25). Rechtsgrundlage/Anwendungsbereich nicht gegen die Anleitung geprüft.
- `anlage-zinsschranke`: Amtlich belegt: FMS-Titel „125 - Anlage Zinsschranke (2025)“ (Vordruck 2025, ID 034097_25). Rechtsgrundlage/Anwendungsbereich nicht gegen die Anleitung geprüft. Auch Anlage FG-Zinsschranke (ESt 1 D) / FE-Zinsschranke (ESt 1 B) beachten.
- `anlage-v-fewo`: Amtlich belegt: FMS-Titel „081 - Anlage V-FeWo (2025)“ (Vordruck 2025, ID 034032f_25). Rechtsgrundlage nicht gegen die Anleitung geprüft.
- `anlage-v-sonstige`: Amtlich belegt: FMS-Titel „082 - Anlage V - Sonstige (2025)“ (Vordruck 2025, ID 034032s_25). Rechtsgrundlage nicht gegen die Anleitung geprüft.
- `anlage-luf`: Amtlich belegt durch BMF-Schreiben vom 29.08.2025 (Anlage EÜR 2025): „In der Anlage LuF können die Richtbeträge für Weinbaubetriebe und pauschale Betriebsausgaben für Holznutzungen nach § 51 EStDV geltend gemacht werden.“ Daneben gibt es Sonder- und Ergänzungsrechnungen für Mitunternehmerschaften (nicht einzeln geführt).

### Anlagen zur ESt 1 B

| Eintrag | Vordruck | Typ | Wer / Auslöser | Rechtsgrundlage | Abgabeweg | Frist | Status | Verif. |
|---|---|---|---|---|---|---|---|---|
| **Anlage FB – Angaben zu den Feststellungsbeteiligten** (`anlage-fb`) | Anlage FB | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-L – Einkünfte aus Land- und Forstwirtschaft** (`anlage-fe-l`) | Anlage FE-L | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO; § 13 EStG | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-G – Einkünfte aus Gewerbebetrieb** (`anlage-fe-g`) | Anlage FE-G | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO; § 15 EStG | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-S – Einkünfte aus selbständiger Arbeit** (`anlage-fe-s`) | Anlage FE-S | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO; § 18 EStG | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-KAP – Aufteilung Kapitalvermögen / Anrechnung von Steuern** (`anlage-fe-kap`) | Anlage FE-KAP | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO; § 20 EStG | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-KAP-INV – Investmenterträge ohne inländischen Steuerabzug** (`anlage-fe-kap-inv`) | Anlage FE-KAP-INV | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO; § 20 EStG | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-V – Einkünfte aus Vermietung und Verpachtung** (`anlage-fe-v`) | Anlage FE-V | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO; § 21 EStG | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-V-Objekt** (`anlage-fe-v-objekt`) | Anlage FE-V-Objekt | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO; § 21 EStG | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-V-FeWo** (`anlage-fe-v-fewo`) | Anlage FE-V-FeWo | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO; § 21 EStG | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-V-Sonstige** (`anlage-fe-v-sonstige`) | Anlage FE-V-Sonstige | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO; § 21 EStG | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-SO – Sonstige Einkünfte** (`anlage-fe-so`) | Anlage FE-SO | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO; § 22 EStG | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-Sonstiges** (`anlage-fe-sonstiges`) | Anlage FE-Sonstiges | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-Steuerbegünstigungen (§§ 10f, 10g EStG)** (`anlage-fe-steuerbeguenstigungen`) | Anlage FE-Steuerbegünstigungen | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO; § 10f EStG; § 10g EStG | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-Energetische Maßnahmen (§ 35c EStG)** (`anlage-fe-energetische-massnahmen`) | Anlage FE-Energetische Maßnahmen | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO; § 35c EStG | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-Zinsschranke** (`anlage-fe-zinsschranke`) | Anlage FE-Zinsschranke | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO; § 4h EStG | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-34b – Einkünfte aus außerordentlichen Holznutzungen** (`anlage-fe-34b`) | Anlage FE-34b | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO; § 34b EStG | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-L-AUS – Ausländische Einkünfte und Steuern Land- und Forstwirtschaft** (`anlage-fe-l-aus`) | Anlage FE-L-AUS | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-G-AUS – Ausländische Einkünfte und Steuern Gewerbebetrieb** (`anlage-fe-g-aus`) | Anlage FE-G-AUS | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-S-AUS – Ausländische Einkünfte und Steuern selbständige Arbeit** (`anlage-fe-s-aus`) | Anlage FE-S-AUS | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-V-AUS – Ausländische Einkünfte und Steuern Vermietung und Verpachtung** (`anlage-fe-v-aus`) | Anlage FE-V-AUS | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-SO-AUS – Ausländische Einkünfte und Steuern sonstige Einkünfte** (`anlage-fe-so-aus`) | Anlage FE-SO-AUS | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-K (Körperschaften als Beteiligte)** (`anlage-fe-k`) | Anlage FE-K | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-K-Bet (Körperschaften als Beteiligte)** (`anlage-fe-k-bet`) | Anlage FE-K-Bet | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FE-OT – Aufteilung bei Mitunternehmerschaften mit Organgesellschaften** (`anlage-fe-ot`) | Anlage FE-OT | anlage | Gesellschaften/Gemeinschaften bzw. Feststellungsbeteiligte im Rahmen der ESt 1 B (Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 181 AO; § 14 KStG | ELSTER (ERiC) | Mit der ESt 1 B; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |

Hinweise:

- `anlage-fb`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-l`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-g`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-s`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-kap`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-kap-inv`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-v`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-v-objekt`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-v-fewo`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-v-sonstige`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-so`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-sonstiges`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-steuerbeguenstigungen`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-energetische-massnahmen`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-zinsschranke`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-34b`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-l-aus`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-g-aus`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-s-aus`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-v-aus`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-so-aus`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-k`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-k-bet`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fe-ot`: Amtlich belegt durch ELSTER-Hilfe help_fein_2025 (Anlagenübersicht ESt 1 B, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.

### Anlagen zur ESt 1 D

| Eintrag | Vordruck | Typ | Wer / Auslöser | Rechtsgrundlage | Abgabeweg | Frist | Status | Verif. |
|---|---|---|---|---|---|---|---|---|
| **Anlage FG-L – Einkünfte aus Land- und Forstwirtschaft** (`anlage-fg-l`) | Anlage FG-L | anlage | Einzelunternehmer im Rahmen der ESt 1 D (je Betrieb/Tätigkeit; Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 13 EStG | ELSTER (ERiC) | Mit der ESt 1 D; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FG-G – Einkünfte aus Gewerbebetrieb** (`anlage-fg-g`) | Anlage FG-G | anlage | Einzelunternehmer im Rahmen der ESt 1 D (je Betrieb/Tätigkeit; Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 15 EStG | ELSTER (ERiC) | Mit der ESt 1 D; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FG-S – Einkünfte aus selbständiger Arbeit** (`anlage-fg-s`) | Anlage FG-S | anlage | Einzelunternehmer im Rahmen der ESt 1 D (je Betrieb/Tätigkeit; Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 18 EStG | ELSTER (ERiC) | Mit der ESt 1 D; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | [schema_vorhanden](EStG/2025/anlage-fg-s/) | ja |
| **Anlage FG-Sonstiges – Spenden, De-minimis, § 7b EStG, anzurechnende Steuern, § 3a EStG, Familienstiftungen** (`anlage-fg-sonstiges`) | Anlage FG-Sonstiges | anlage | Einzelunternehmer im Rahmen der ESt 1 D (je Betrieb/Tätigkeit; Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO | ELSTER (ERiC) | Mit der ESt 1 D; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FG-34b – Einkünfte aus außerordentlichen Holznutzungen** (`anlage-fg-34b`) | Anlage FG-34b | anlage | Einzelunternehmer im Rahmen der ESt 1 D (je Betrieb/Tätigkeit; Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 34b EStG | ELSTER (ERiC) | Mit der ESt 1 D; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FG-Zinsschranke – Betriebsausgabenabzug für Zinsaufwendungen** (`anlage-fg-zinsschranke`) | Anlage FG-Zinsschranke | anlage | Einzelunternehmer im Rahmen der ESt 1 D (je Betrieb/Tätigkeit; Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO; § 4h EStG | ELSTER (ERiC) | Mit der ESt 1 D; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FG-L-AUS – Ausländische Einkünfte und Steuern Land- und Forstwirtschaft** (`anlage-fg-l-aus`) | Anlage FG-L-AUS | anlage | Einzelunternehmer im Rahmen der ESt 1 D (je Betrieb/Tätigkeit; Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO | ELSTER (ERiC) | Mit der ESt 1 D; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FG-G-AUS – Ausländische Einkünfte und Steuern Gewerbebetrieb** (`anlage-fg-g-aus`) | Anlage FG-G-AUS | anlage | Einzelunternehmer im Rahmen der ESt 1 D (je Betrieb/Tätigkeit; Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO | ELSTER (ERiC) | Mit der ESt 1 D; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FG-S-AUS – Ausländische Einkünfte und Steuern selbständige Arbeit** (`anlage-fg-s-aus`) | Anlage FG-S-AUS | anlage | Einzelunternehmer im Rahmen der ESt 1 D (je Betrieb/Tätigkeit; Voraussetzungen laut Anleitung zum Vordruck). | § 180 AO | ELSTER (ERiC) | Mit der ESt 1 D; Abgabefrist VZ 2025: 31.07.2026 (ELSTER-Hilfe) | geplant | ja |
| **Anlage FG (bis VZ 2024) – ab VZ 2025 entfallen** (`anlage-fg`) | Anlage FG | anlage | Bis VZ 2024: Einzelunternehmer im Rahmen der ESt 1 D. Ab VZ 2025 entfallen. | § 180 AO | – | – | geplant | ja |

Hinweise:

- `anlage-fg-l`: Amtlich belegt durch ELSTER-Hilfe help_fein_95_2025 (Anlagenübersicht ESt 1 D, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fg-g`: Amtlich belegt durch ELSTER-Hilfe help_fein_95_2025 (Anlagenübersicht ESt 1 D, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fg-s`: Amtlich belegt durch ELSTER-Hilfe help_fein_95_2025 (Anlagenübersicht ESt 1 D, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fg-sonstiges`: Amtlich belegt durch ELSTER-Hilfe help_fein_95_2025 (Anlagenübersicht ESt 1 D, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fg-34b`: Amtlich belegt durch ELSTER-Hilfe help_fein_95_2025 (Anlagenübersicht ESt 1 D, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fg-zinsschranke`: Amtlich belegt durch ELSTER-Hilfe help_fein_95_2025 (Anlagenübersicht ESt 1 D, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fg-l-aus`: Amtlich belegt durch ELSTER-Hilfe help_fein_95_2025 (Anlagenübersicht ESt 1 D, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fg-g-aus`: Amtlich belegt durch ELSTER-Hilfe help_fein_95_2025 (Anlagenübersicht ESt 1 D, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fg-s-aus`: Amtlich belegt durch ELSTER-Hilfe help_fein_95_2025 (Anlagenübersicht ESt 1 D, VZ 2025). Aufbau und Abgabepflicht der Anlage nicht einzeln gegen den Vordruck geprüft.
- `anlage-fg`: Entfallen ab VZ 2025: Laut ELSTER-Hilfe (Gegenüberstellung bisher/neu) ersetzt durch FG-L, FG-G, FG-S, FG-Sonstiges, FG-34b, FG-Zinsschranke und FG-L/G/S-AUS. Kein Schema; nur Befund in DE/EStG/2025/anlage-fg/README.md. Auch „Anlage Corona-Hilfen“ ist entfallen.


## Körperschaftsteuer

| Eintrag | Vordruck | Typ | Wer / Auslöser | Rechtsgrundlage | Abgabeweg | Frist | Status | Verif. |
|---|---|---|---|---|---|---|---|---|
| **Körperschaftsteuererklärung** (`kst1`) | KSt 1 | erklaerung | Unbeschränkt und beschränkt steuerpflichtige Körperschaften, Personenvereinigungen und Vermögensmassen (§§ 1, 2 KStG), z. B. GmbH, AG, Genossenschaften, Auslandsgesellschaften mit Inlandsbezug. | § 31 KStG; § 25 EStG; § 149 AO | ELSTER (ERiC); Papier nur Härtefall | Jahreserklärung; § 149 Abs. 2 AO | geplant | ja |
| **Anlage WA zur KSt 1 – Weitere Angaben (Zusatzbogen)** (`kst-anlage-wa`) | Anlage WA | anlage | Körperschaften je nach Sachverhalt. | § 31 KStG | ELSTER (ERiC) | Mit der KSt-Erklärung | geplant | nein |
| **Anlage GK zur KSt 1 – Gemeinnützige Körperschaften / Angaben zur Steuerbefreiung (Bezeichnung prüfen)** (`kst-anlage-gk`) | Anlage GK | anlage | Körperschaften je nach Sachverhalt. | § 31 KStG | ELSTER (ERiC) | Mit der KSt-Erklärung | geplant | nein |
| **Anlage ZVE zur KSt 1 – Ermittlung des zu versteuernden Einkommens (Bezeichnung prüfen)** (`kst-anlage-zve`) | Anlage ZVE | anlage | Körperschaften je nach Sachverhalt. | § 31 KStG | ELSTER (ERiC) | Mit der KSt-Erklärung | geplant | nein |
| **Antrag auf Option zur Körperschaftsbesteuerung / Rückoption** (`kst-option-1a`) | – | antrag | Personenhandels-/Partnerschaftsgesellschaften, die zur Körperschaftsbesteuerung optieren oder zurückoptieren. | § 1a KStG | ELSTER (ERiC) | Antragsfristen nach § 1a KStG | geplant | ja |
| **Antrag auf Feststellung der Einlagenrückgewähr** (`kst-einlagenrueckgewaehr`) | – | antrag | Körperschaften mit Einlagenrückgewähr aus dem steuerlichen Einlagekonto (Nicht-EU-Gesellschaften u. a.). | § 27 KStG | ELSTER (ERiC) | Nach § 27 Abs. 8 KStG | geplant | ja |
| **Erklärung zur gesonderten Feststellung nach §§ 27, 28, 37, 38 KStG (KSt 1 F)** (`kst1f`) | KSt 1 F | feststellungserklaerung | Kapitalgesellschaften: Einlagekonto, Körperschaftsteuerguthaben/-erhöhung. | § 27 KStG; § 28 KStG; § 37 KStG; § 38 KStG | ELSTER (ERiC) | § 27 Abs. 2 KStG i. V. m. § 149 AO | geplant | nein |

Hinweise:

- `kst1`: Bestätigt in ELSTER-Formularübersicht. Anlagen: Existenz 2025 nicht gegen Vordruck geprüft.
- `kst-anlage-wa`: Anlage zum Hauptvordruck; Existenz/Bezeichnung für VZ 2025 nicht gegen den amtlichen Vordruck geprüft. Bezeichnung aus Auftragsvorgabe, nicht amtlich belegt.
- `kst-anlage-gk`: Anlage zum Hauptvordruck; Existenz/Bezeichnung für VZ 2025 nicht gegen den amtlichen Vordruck geprüft. Bezeichnung aus Auftragsvorgabe, nicht amtlich belegt.
- `kst-anlage-zve`: Anlage zum Hauptvordruck; Existenz/Bezeichnung für VZ 2025 nicht gegen den amtlichen Vordruck geprüft. Bezeichnung aus Auftragsvorgabe, nicht amtlich belegt.
- `kst-option-1a`: Bestätigt in ELSTER-Formularübersicht.
- `kst-einlagenrueckgewaehr`: Bestätigt in ELSTER-Formularübersicht (Absatz im Vordruck prüfen).
- `kst1f`: Bezeichnung KSt 1 F aus Auftragsvorgabe; nicht in der ELSTER-Übersicht als eigener Eintrag gefunden.

## Gewerbesteuer

| Eintrag | Vordruck | Typ | Wer / Auslöser | Rechtsgrundlage | Abgabeweg | Frist | Status | Verif. |
|---|---|---|---|---|---|---|---|---|
| **Gewerbesteuererklärung** (`gewst1a`) | GewSt 1 A | erklaerung | Gewerbebetriebe im Inland (§ 2 GewStG), Erklärungspflicht nach § 14a GewStG. | § 14a GewStG; § 2 GewStG; § 149 AO | ELSTER (ERiC); Papier nur Härtefall | Jahreserklärung; § 14a GewStG i. V. m. § 149 Abs. 2 AO | geplant | ja |
| **Erklärung für die Zerlegung des Gewerbesteuermessbetrages** (`gewst1d`) | GewSt 1 D | erklaerung | Gewerbebetriebe mit Betriebsstätten in mehreren Gemeinden. | § 28 GewStG; § 14a GewStG | ELSTER (ERiC) | Jahreserklärung; Frist nach § 14a GewStG | geplant | ja |

Hinweise:

- `gewst1a`: Bestätigt in ELSTER-Formularübersicht. Anlagen (z. B. GewSt 1 A-Anlagen) nicht einzeln geführt.
- `gewst1d`: Bestätigt in ELSTER-Formularübersicht.

## Umsatzsteuer

| Eintrag | Vordruck | Typ | Wer / Auslöser | Rechtsgrundlage | Abgabeweg | Frist | Status | Verif. |
|---|---|---|---|---|---|---|---|---|
| **Umsatzsteuererklärung (Jahreserklärung)** (`ust2a`) | USt 2 A | erklaerung | Unternehmer (§ 2 UStG) für das Kalenderjahr; Ausnahme bei Kleinunternehmern im Rahmen des § 19 UStG; ausländische Unternehmer mit Inlandsumsätzen. | § 18 UStG; § 149 AO | ELSTER (ERiC); Pflicht zur elektronischen Übermittlung (§ 18 Abs. 3 UStG) | Jahreserklärung; § 18 Abs. 3 UStG i. V. m. § 149 Abs. 2 AO | [schema_vorhanden](UStG/2025/ust2a/) | ja |
| **Anlage UN zur USt 2 A** (`anlage-un`) | Anlage UN | anlage | Nur im Ausland ansässige Unternehmer (laut Vordruckanleitung zur USt 2 A). | § 18 UStG | Mit der USt 2 A (ELSTER/ERiC) | Mit der USt-Erklärung | [schema_vorhanden](UStG/2025/anlage-un/) | ja |
| **Anlage FV zur USt 2 A** (`anlage-fv-ust`) | Anlage FV | anlage | Nur Fiskalvertreter im Sinne des § 22a UStG. | § 22a UStG; § 18 UStG | Mit der USt 2 A | Mit der USt-Erklärung | geplant | ja |
| **Umsatzsteuererklärung für die Fahrzeugeinzelbesteuerung** (`ust-fahrzeugeinzelbesteuerung`) | – | erklaerung | Erwerber neuer Fahrzeuge im innergemeinschaftlichen Erwerb ohne Unternehmereigenschaft. | § 16 UStG; § 18 UStG | ELSTER (ERiC) | Nach § 18 Abs. 5a UStG | geplant | ja |
| **Antrag auf Umsatzsteuer-Vergütung nach § 4a UStG** (`ust-verguetung-4a`) | – | antrag | Steuerbegünstigte Körperschaften u. a. mit Vergütungsanspruch. | § 4a UStG | ELSTER (ERiC) | Antragsfrist nach § 4a UStG | geplant | ja |
| **Umsatzsteuer-Voranmeldung** (`ustva`) | USt 1 A | anmeldung | Unternehmer (§ 18 Abs. 1, 2 UStG); Voranmeldungszeitraum Monat/Quartal nach § 18 Abs. 2 UStG. | § 18 UStG | ELSTER (ERiC); Pflicht zur elektronischen Übermittlung | Voranmeldungszeitraum; Frist § 18 Abs. 1 UStG (10. Tag nach Ablauf), Dauerfristverlängerung § 46 UStDV | geplant | ja |
| **Dauerfristverlängerung / Sondervorauszahlung (monatlich bzw. vierteljährlich)** (`ust-dauerfrist`) | USt 1 H | antrag | Unternehmer, die die Abgabefrist der UStVA um einen Monat verlängern wollen. | § 18 UStG | ELSTER (ERiC) | Antrag; Fristen nach UStDV (§§ 46 ff.) | geplant | ja |
| **Zusammenfassende Meldung** (`zm`) | – | anmeldung | Unternehmer mit innergemeinschaftlichen Lieferungen/Leistungen (§ 18a UStG). | § 18a UStG | BZSt Online-Portal bzw. ELSTER | Meldezeitraum nach § 18a UStG | geplant | ja |
| **Meldung bei innergemeinschaftlichen Lieferungen neuer Fahrzeuge** (`ust-fahrzeuglieferung`) | – | mitteilung | Lieferer neuer Fahrzeuge in das übrige Gemeinschaftsgebiet (§ 18c UStG). | § 18c UStG | ELSTER (ERiC) | Frist nach § 18c UStG | geplant | ja |

Hinweise:

- `ust2a`: Amtlich belegt: BMF-Schreiben vom 09.12.2024 (III C 3 - S 7344/19/10002 :007) „Muster der Umsatzsteuererklärung 2025“ (Original-URL dort 404; Archivkopie über Internet Archive). Anleitungen: USt 2 E (Hauptvordruck), USt 6 E (Anlage UN). Übermittlung nach amtlich vorgeschriebenem Datensatz authentifiziert (§ 18 Abs. 3 UStG, § 87a Abs. 6 AO).
- `anlage-un`: Amtlich belegt (BMF-Schreiben 09.12.2024). Ab 2025 entfällt die Angabe anrechenbarer Sicherheitsleistungen (§ 18 Abs. 12 UStG a. F., JStG 2024). Anleitung: USt 6 E.
- `anlage-fv-ust`: Amtlich belegt (BMF-Schreiben 09.12.2024): „Die Anlage FV ist nur von Fiskalvertretern im Sinne des § 22a UStG zu übermitteln.“
- `ust-fahrzeugeinzelbesteuerung`: Bestätigt in ELSTER-Formularübersicht.
- `ust-verguetung-4a`: Bestätigt in ELSTER-Formularübersicht.
- `ustva`: Bestätigt in ELSTER-Formularübersicht.
- `ust-dauerfrist`: Bestätigt in ELSTER-Formularübersicht; Vordruckkürzel USt 1 H nicht gegen Vordruck geprüft.
- `zm`: Bestätigt in ELSTER-Formularübersicht.
- `ust-fahrzeuglieferung`: Bestätigt in ELSTER-Formularübersicht.

## Lohnsteuer

| Eintrag | Vordruck | Typ | Wer / Auslöser | Rechtsgrundlage | Abgabeweg | Frist | Status | Verif. |
|---|---|---|---|---|---|---|---|---|
| **Lohnsteuer-Anmeldung** (`lst-anmeldung`) | – | anmeldung | Arbeitgeber (§ 38 EStG). | § 41a EStG | ELSTER (ERiC); Pflicht elektronisch | Anmeldezeitraum nach § 41a Abs. 2 EStG | geplant | ja |
| **Lohnsteuerbescheinigung** (`lstb`) | – | mitteilung | Arbeitgeber (§ 41b EStG). | § 41b EStG | ELSTER (ERiC) | Nach § 41b EStG; Übermittlungsweg und Versionsstände (bis 2025/ab 2026) siehe ELSTER-Übersicht | geplant | ja |

Hinweise:

- `lst-anmeldung`: Bestätigt in ELSTER-Formularübersicht.
- `lstb`: Bestätigt in ELSTER-Formularübersicht; siehe DE/elster/elsterlohn-lstb.md.

## Kapitalertragsteuer

| Eintrag | Vordruck | Typ | Wer / Auslöser | Rechtsgrundlage | Abgabeweg | Frist | Status | Verif. |
|---|---|---|---|---|---|---|---|---|
| **Kapitalertragsteuer-Anmeldung nach Einkommensteuergesetz** (`kapertst-anmeldung`) | – | anmeldung | Schuldner/Abzugsverpflichtete von Kapitalerträgen (§ 44 EStG). | § 44 EStG; § 45a EStG | ELSTER (ERiC) | Nach § 44 Abs. 1 EStG (Abführung bis zum 10. des Folgemonats) | geplant | ja |
| **Kapitalertragsteuer-Anmeldung nach Investmentsteuergesetz** (`kapertst-anmeldung-invstg`) | – | anmeldung | Abzugsverpflichtete bei Investmenterträgen. | § 50 InvStG | ELSTER (ERiC) | Nach InvStG (Vorschrift im Vordruck prüfen) | geplant | ja |

Hinweise:

- `kapertst-anmeldung`: Bestätigt in ELSTER-Formularübersicht.
- `kapertst-anmeldung-invstg`: Bestätigt in ELSTER-Formularübersicht („Kapitalertragsteuer-Anmeldung nach Investmentsteuergesetz“); Rechtsgrundlage nicht Satz für Satz geprüft.

## Abzugsteuern (§ 50a, § 48a EStG)

| Eintrag | Vordruck | Typ | Wer / Auslöser | Rechtsgrundlage | Abgabeweg | Frist | Status | Verif. |
|---|---|---|---|---|---|---|---|---|
| **Anmeldung über den Steuerabzug nach § 50a EStG** (`abzugsteuer-50a`) | – | anmeldung | Vergütungsschuldner bei beschränkt steuerpflichtigen Künstlern, Sportlern, Lizenzgebern u. a.; Anmeldung beim BZSt. | § 50a EStG; § 73e EStDV | BZSt Online-Portal (nicht ELSTER-Portal) | Vierteljährlich nach § 73e EStDV | geplant | nein |
| **Anmeldung über den Steuerabzug zur Sicherung des Steueranspruchs bei beschränkt Steuerpflichtigen (§ 50a Abs. 7 EStG)** (`abzugsteuer-50a-abs7`) | – | anmeldung | Finanzamtlich angeordneter Sicherungsabzug gegenüber beschränkt Steuerpflichtigen. | § 50a EStG | ELSTER (ERiC) | Nach Anordnung des Finanzamts | geplant | ja |
| **Anmeldung über den Steuerabzug bei Bauleistungen** (`bauabzug-48a`) | – | anmeldung | Leistungsempfänger von Bauleistungen (Unternehmer/juristische Personen des öffentlichen Rechts). | § 48a EStG | ELSTER (ERiC) | Vierteljährlich nach § 48a Abs. 1 EStG | geplant | ja |

Hinweise:

- `abzugsteuer-50a`: Regelverfahren nicht in ELSTER-Übersicht, Weg nicht amtlich geprüft.
- `abzugsteuer-50a-abs7`: Bestätigt in ELSTER-Formularübersicht.
- `bauabzug-48a`: Bestätigt in ELSTER-Formularübersicht; Antrag auf Erstattung nach § 48c Abs. 2 EStG separat.

## Erbschaft-/Schenkungsteuer

| Eintrag | Vordruck | Typ | Wer / Auslöser | Rechtsgrundlage | Abgabeweg | Frist | Status | Verif. |
|---|---|---|---|---|---|---|---|---|
| **Erbschaftsteuererklärung** (`erbschaftsteuererklaerung`) | – | erklaerung | Erwerber von Todes wegen auf Aufforderung des Finanzamts; Anzeigepflicht § 30 ErbStG. | § 30 ErbStG; § 31 ErbStG | ELSTER (ERiC) | Anzeige binnen drei Monaten (§ 30 ErbStG); Erklärung nach Aufforderung (§ 31 ErbStG) | geplant | ja |
| **Schenkungsteuererklärung** (`schenkungsteuererklaerung`) | – | erklaerung | Beschenkte/Schenker bei Schenkung unter Lebenden; Anzeigepflicht § 30 ErbStG. | § 30 ErbStG; § 31 ErbStG | ELSTER (ERiC) | Anzeige binnen drei Monaten (§ 30 ErbStG); Erklärung nach Aufforderung (§ 31 ErbStG) | geplant | ja |

Hinweise:

- `erbschaftsteuererklaerung`: Bestätigt in ELSTER-Formularübersicht; Vordruckkürzel („Erb 1 …“) nicht belegt.
- `schenkungsteuererklaerung`: Bestätigt in ELSTER-Formularübersicht; Vordruckkürzel nicht belegt.

## Grundsteuer

| Eintrag | Vordruck | Typ | Wer / Auslöser | Rechtsgrundlage | Abgabeweg | Frist | Status | Verif. |
|---|---|---|---|---|---|---|---|---|
| **Erklärung zur Feststellung der Grundsteuerwerte (Bundesmodell, andere Bundesländer)** (`grundsteuer-bundesmodell`) | GW 1, GW 2 | feststellungserklaerung | Eigentümer von Grundbesitz in Ländern mit Bundesmodell; Hauptfeststellung/Neuerklärung bei Änderungen. | § 228 BewG; § 181 AO | ELSTER (ERiC); Pflicht elektronisch | Hauptfeststellungszeitpunkte nach BewG; keine Fristdaten geführt | geplant | nein |
| **Grundsteuererklärung nach Landesmodell (BW, BY, HH, HE, NI)** (`grundsteuer-landesmodelle`) | – | feststellungserklaerung | Eigentümer von Grundbesitz in Baden-Württemberg, Bayern, Hamburg, Hessen, Niedersachsen. | Landesgrundsteuergesetze der Länder | ELSTER (ERiC) | Nach Landesrecht | geplant | ja |
| **Grundsteueränderungsanzeige (je Landesmodell bzw. Bundesmodell)** (`grundsteuer-aenderungsanzeige`) | – | mitteilung | Eigentümer bei Änderungen der Verhältnisse (Eigentum, Nutzung, Fläche). | § 228 BewG; § 181 AO | ELSTER (ERiC) | Nach Landes-/Bundesrecht | geplant | ja |

Hinweise:

- `grundsteuer-bundesmodell`: ELSTER führt „Grundsteuer für andere Bundesländer“; Vordruckkürzel GW 1/GW 2 aus Auftragsvorgabe, nicht belegt.
- `grundsteuer-landesmodelle`: ELSTER führt je Land einen eigenen Eintrag; Rechtsgrundlagen je Land nicht erfasst.
- `grundsteuer-aenderungsanzeige`: ELSTER führt Änderungsanzeigen für BW, BY, HH, HE, NI und andere Länder.

## Bewertung (BewG)

| Eintrag | Vordruck | Typ | Wer / Auslöser | Rechtsgrundlage | Abgabeweg | Frist | Status | Verif. |
|---|---|---|---|---|---|---|---|---|
| **Feststellungen nach dem Bewertungsgesetz (Bedarfsbewertung u. a.)** (`bewg-feststellungen`) | – | feststellungserklaerung | Erwerber/Beteiligte bei Erb-/Schenkungsfällen mit Grundbesitz, Betriebsvermögen, Anteilen (§ 151 BewG). | § 151 BewG | nicht in ELSTER-Übersicht; Papier/Vordrucke der Länder | Nach Aufforderung des Finanzamts | geplant | nein |

Hinweise:

- `bewg-feststellungen`: Nicht belegt; Platzhalter für Ebene-1-Planung.

## Außensteuerrecht (AStG)

| Eintrag | Vordruck | Typ | Wer / Auslöser | Rechtsgrundlage | Abgabeweg | Frist | Status | Verif. |
|---|---|---|---|---|---|---|---|---|
| **Gesonderte und einheitliche Feststellung nach § 18 AStG** (`astg-18`) | – | feststellungserklaerung | Inländische Gesellschafter von Zwischengesellschaften/Auslandsgesellschaften (Hinzurechnungsbesteuerung). | § 18 AStG | ELSTER (ERiC) | Nach § 18 AStG i. V. m. § 149 AO | geplant | ja |
| **Mitteilung nach § 6 AStG (Wegzugsbesteuerung)** (`astg-6-mitteilung`) | – | mitteilung | Steuerpflichtige mit gestundeter Wegzugsteuer. | § 6 AStG | ELSTER (ERiC) | Jährliche Bestätigung/Ereignismitteilung nach § 6 AStG | [schema_vorhanden](AStG/formulardaten-mitteilung-6-astg.md) | nein |

Hinweise:

- `astg-18`: Bestätigt in ELSTER-Formularübersicht; Vordruckkürzel („ASt 1 B“) nicht belegt.
- `astg-6-mitteilung`: Bezug auf Repo-Auswertung (BMF-Schreiben v. 12.12.2025); nicht erneut am Vordruck geprüft.

## Investmentsteuer (InvStG)

| Eintrag | Vordruck | Typ | Wer / Auslöser | Rechtsgrundlage | Abgabeweg | Frist | Status | Verif. |
|---|---|---|---|---|---|---|---|---|
| **Gesonderte und einheitliche Feststellung von Besteuerungsgrundlagen nach § 51 InvStG** (`invstg-51`) | – | feststellungserklaerung | Investmentfonds/Verwahrstellen und Feststellungsbeteiligte. | § 51 InvStG | ELSTER (ERiC) | Nach § 51 InvStG | geplant | ja |
| **Gesonderte Feststellung des Gewinns aus der fiktiven Veräußerung von Alt-Anteilen zum 31.12.2017** (`invstg-56-5`) | InvSt VG | feststellungserklaerung | Anleger mit Alt-Anteilen. | § 56 InvStG | ELSTER (ERiC) | Nach § 56 Abs. 5 InvStG | geplant | ja |

Hinweise:

- `invstg-51`: Bestätigt in ELSTER-Formularübersicht; siehe DE/elster/invstg51-feststellung-anhang.md.
- `invstg-56-5`: Bestätigt in ELSTER-Formularübersicht.

## Steuerliche Erfassung / Mitteilungen (AO)

| Eintrag | Vordruck | Typ | Wer / Auslöser | Rechtsgrundlage | Abgabeweg | Frist | Status | Verif. |
|---|---|---|---|---|---|---|---|---|
| **Fragebogen zur steuerlichen Erfassung für Einzelunternehmen** (`erfassung-einzelunternehmen`) | – | erfassung | Beginn einer gewerblichen/selbständigen/land- und forstwirtschaftlichen Tätigkeit bzw. Gründung; Auslandsgesellschaften mit Inlandsbezug. | § 138 AO | ELSTER-Portal (Formular-UI); keine ERiC-Doku im Repo | Einmalig bei Eröffnung/Gründung; Frist nach § 138 Abs. 1 AO | [schema_vorhanden](AO/formulardaten-roherfassung.md) | ja |
| **Fragebogen zur steuerlichen Erfassung: Kapitalgesellschaft bzw. Genossenschaft** (`erfassung-kapg`) | – | erfassung | Beginn einer gewerblichen/selbständigen/land- und forstwirtschaftlichen Tätigkeit bzw. Gründung; Auslandsgesellschaften mit Inlandsbezug. | § 138 AO | ELSTER-Portal (Formular-UI); keine ERiC-Doku im Repo | Einmalig bei Eröffnung/Gründung; Frist nach § 138 Abs. 1 AO | [schema_vorhanden](AO/formulardaten-roherfassung.md) | ja |
| **Fragebogen zur steuerlichen Erfassung: Personengesellschaft / -gemeinschaft** (`erfassung-persg`) | – | erfassung | Beginn einer gewerblichen/selbständigen/land- und forstwirtschaftlichen Tätigkeit bzw. Gründung; Auslandsgesellschaften mit Inlandsbezug. | § 138 AO | ELSTER-Portal (Formular-UI); keine ERiC-Doku im Repo | Einmalig bei Eröffnung/Gründung; Frist nach § 138 Abs. 1 AO | [schema_vorhanden](AO/formulardaten-roherfassung.md) | ja |
| **Fragebogen zur steuerlichen Erfassung: Körperschaft nach ausländischem Recht** (`erfassung-auslandskoerperschaft`) | – | erfassung | Beginn einer gewerblichen/selbständigen/land- und forstwirtschaftlichen Tätigkeit bzw. Gründung; Auslandsgesellschaften mit Inlandsbezug. | § 138 AO | ELSTER-Portal (Formular-UI); keine ERiC-Doku im Repo | Einmalig bei Eröffnung/Gründung; Frist nach § 138 Abs. 1 AO | [schema_vorhanden](AO/formulardaten-roherfassung.md) | ja |
| **Fragebogen zur steuerlichen Erfassung: Verein oder andere Körperschaft des privaten Rechts** (`erfassung-verein`) | – | erfassung | Beginn einer gewerblichen/selbständigen/land- und forstwirtschaftlichen Tätigkeit bzw. Gründung; Auslandsgesellschaften mit Inlandsbezug. | § 138 AO | ELSTER-Portal (Formular-UI); keine ERiC-Doku im Repo | Einmalig bei Eröffnung/Gründung; Frist nach § 138 Abs. 1 AO | geplant | ja |
| **Mitteilung über Sachverhalte mit Auslandsbezug (BZSt2)** (`bzst2-138-ao`) | BZSt2 | mitteilung | Steuerpflichtige mit Auslandsbeteiligungen/-betrieben (§ 138 Abs. 2 AO). | § 138 AO | ELSTER (ERiC) | Frist nach § 138 Abs. 5 AO | [schema_vorhanden](AO/formulardaten-roherfassung.md) | ja |
| **Mitteilung der Wirtschafts-Identifikationsnummer (W-IdNr.), erneute Mitteilung** (`widnr-mitteilung`) | W-IdNr. | mitteilung | Wirtschaftlich Tätige bei Mitteilung der W-IdNr. | § 139c AO | ELSTER (ERiC) | Nach Aufforderung | [schema_vorhanden](AO/formulardaten-widnr-erneute-mitteilung.md) | nein |

Hinweise:

- `erfassung-einzelunternehmen`: Bestätigt in ELSTER-Formularübersicht; Feldkatalog/Pflichtlogik siehe DE/AO/formulardaten-roherfassung.md und DE/elster/erfassungsformulare.json.
- `erfassung-kapg`: Bestätigt in ELSTER-Formularübersicht; Feldkatalog/Pflichtlogik siehe DE/AO/formulardaten-roherfassung.md und DE/elster/erfassungsformulare.json.
- `erfassung-persg`: Bestätigt in ELSTER-Formularübersicht; Feldkatalog/Pflichtlogik siehe DE/AO/formulardaten-roherfassung.md und DE/elster/erfassungsformulare.json.
- `erfassung-auslandskoerperschaft`: Bestätigt in ELSTER-Formularübersicht; Feldkatalog/Pflichtlogik siehe DE/AO/formulardaten-roherfassung.md und DE/elster/erfassungsformulare.json.
- `erfassung-verein`: Bestätigt in ELSTER-Formularübersicht; im Repo (erfassungsformulare.json) noch nicht abgebildet.
- `bzst2-138-ao`: Bestätigt in ELSTER-Formularübersicht; Feldkatalog in DE/AO/formulardaten-roherfassung.md.
- `widnr-mitteilung`: Bezug auf Repo-Auswertung (DE/AO/quellen/FRM_WIdNr_erneute_Mitteilung.xml); nicht in ELSTER-Übersicht geprüft.

## Sonstige

| Eintrag | Vordruck | Typ | Wer / Auslöser | Rechtsgrundlage | Abgabeweg | Frist | Status | Verif. |
|---|---|---|---|---|---|---|---|---|
| **Mindeststeuererklärung** (`mindeststeuererklaerung`) | – | erklaerung | Gruppenträger/Geschäftseinheiten großer Unternehmensgruppen nach dem Mindeststeuergesetz. | MinStG | ELSTER (ERiC) | Nach MinStG | geplant | ja |

Hinweise:

- `mindeststeuererklaerung`: Bestätigt in ELSTER-Formularübersicht; Rechtsgrundlagen-Paragrafen nicht erfasst.

## Nicht (mehr) als eigener Eintrag geführt

- Anlage GSE: in der amtlichen FMS-Titelliste ESt 2025 nicht enthalten; für VZ 2025 gibt es Anlage G, S und L getrennt.
- Anlage FE (Sammelanlage) und Anlage FV zur ESt 1 B: ab VZ 2025 ersetzt durch die Anlagen FE-* (ELSTER-Hilfe help_fein_2025); Anlage FV existiert 2025 nur zur USt 2 A (Fiskalvertreter).
- Anlage Corona-Hilfen: laut ELSTER-Hilfe ab 2025 entfallen.

## Unverifiziert

10 von 123 Einträgen sind `verifiziert=false` (in keiner der amtlichen Quellen oben als Vordruck 2025 belegt):

- `e-bilanz` (E-Bilanz (Taxonomie-Datensatz nach § 5b EStG))
- `kst-anlage-wa` (Anlage WA zur KSt 1 – Weitere Angaben (Zusatzbogen))
- `kst-anlage-gk` (Anlage GK zur KSt 1 – Gemeinnützige Körperschaften / Angaben zur Steuerbefreiung (Bezeichnung prüfen))
- `kst-anlage-zve` (Anlage ZVE zur KSt 1 – Ermittlung des zu versteuernden Einkommens (Bezeichnung prüfen))
- `kst1f` (Erklärung zur gesonderten Feststellung nach §§ 27, 28, 37, 38 KStG (KSt 1 F))
- `abzugsteuer-50a` (Anmeldung über den Steuerabzug nach § 50a EStG)
- `grundsteuer-bundesmodell` (Erklärung zur Feststellung der Grundsteuerwerte (Bundesmodell, andere Bundesländer))
- `bewg-feststellungen` (Feststellungen nach dem Bewertungsgesetz (Bedarfsbewertung u. a.))
- `astg-6-mitteilung` (Mitteilung nach § 6 AStG (Wegzugsbesteuerung))
- `widnr-mitteilung` (Mitteilung der Wirtschafts-Identifikationsnummer (W-IdNr.), erneute Mitteilung)

Weitere Vorbehalte:

- Bei Anlagen aus der FMS-Titelliste (2025) ist nur Existenz und Titel amtlich belegt; Abgabepflicht («Wer/Auslöser») und Rechtsgrundlage stammen teils aus dem bisherigen Katalog und sind nicht Satz für Satz gegen die Anleitung geprüft. Bei Anlage FW, AV13a, N-Gre, Sonstiges ist die Rechtsgrundlage bewusst leer.
- Grundsteuer: ELSTER führt je Bundesland eigene Formulare (BW, BY, HH, HE, NI, «andere Bundesländer»); `GW 1`/`GW 2` (Bundesmodell) sind nicht belegt.
- ERiC-Details sind nicht offen zugänglich und hier nicht geführt.
