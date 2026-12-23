# Gesamtindex – Tax Compliance Wissensbasis

> Dieser Index wird laufend ergänzt, wenn neue Materialien eingestellt werden.

## Deutsches Steuerrecht (`DE/`)

### Steuererklärungen: Katalog und Schemas

- [Katalog der Steuererklärungen und -anmeldungen (Ebene 1)](DE/erklaerungen-katalog.md) — Übersicht aller Erklärungen/Anlagen mit Rechtsgrundlage und Abgabeweg; maschinenlesbar [`DE/erklaerungen-katalog.json`](DE/erklaerungen-katalog.json), Schema [`DE/erklaerungen-katalog.schema.json`](DE/erklaerungen-katalog.schema.json)
- [`DE/schemas/erklaerung-feldkatalog.schema.json`](DE/schemas/erklaerung-feldkatalog.schema.json) — gemeinsames Schema der Feldkataloge (Ebene 2)
- [`DE/schemas/erklaerung-erhebungsliste.schema.json`](DE/schemas/erklaerung-erhebungsliste.schema.json) — gemeinsames Schema der Erhebungslisten (Ebene 3)

### ELSTER-Infrastruktur

- Übersicht: [`DE/README.md`](DE/README.md)
- [ELSTER-Transportschicht und Verfahrenstaxonomie](DE/elster-transportschicht-und-verfahren.md) — ElsterXML-Grundaufbau, Authentifizierung, Verfahren/Datenart/Vorgang je Paket
- [ELSTER-Taxonomien und Referenzkataloge](DE/elster-taxonomien-kataloge.md) — DIVA, Fehlerliste, Bescheidnummern, Prüfziffern, Finanzamtsdaten
- [`DE/elster/`](DE/elster/README.md) — eine Seite je Paket/Formular/Katalog (Zweck, Daten, Taxonomie, Quellen, Gaps), Rohinventar `DE/elster/inventar.json`, explizite ERiC-/Portal-Lücken
- [ELSTER-Formularausfüllung: Betriebsablauf (Kanzlei-Bot)](DE/elster/elster-formularausfuellung-ablauf.md) — Formularvorschlag → Datenerfassung → ELSTER-Anmeldung HH/ZH → Absenden nur mit Freigabe → Übermittlungsprotokoll; Formularliste [`DE/elster/erfassungsformulare.json`](DE/elster/erfassungsformulare.json), Verfahren/Datenarten-Katalog [`DE/elster/katalog-verfahren-datenarten.json`](DE/elster/katalog-verfahren-datenarten.json)
- [ELSTER-Portal: Ausfüllhinweise aus der Praxis](DE/elster/praxis/ausfuellhinweise-portal.md) — Speichern und Prüfen, Freitextgrenzen, typische Prüffehler, Hinweise zu ESt 1 C / Anlage S, ESt 1 D / FG bzw. FG-S, EÜR, USt 2 A / UN; Muster CH-Ansässigkeit mit Inlandstätigkeit

### Abgabenordnung (AO)

- [Einheitliches Datenmodell: steuerliche Erfassung DE und Auslandsbezug](DE/AO/Einheitliches-Datenmodell-steuerliche-Erfassung-DE-Auslandsbezug.md) — Pflichtlogik, Objekte, Forms-/Übergabe-Architektur
- [Formulardaten: Rohfassung](DE/AO/formulardaten-roherfassung.md) — Feld-/Kz-Katalog (ELSTER + BZSt2)
- [W-IdNr.: erneute Mitteilung](DE/AO/formulardaten-widnr-erneute-mitteilung.md) — separates FMS-Formular
- [`DE/AO/sharepoint-forms/`](DE/AO/sharepoint-forms/README.md) — PnP-Skript + Forms-Spezifikation für die 11 SharePoint-Listen
- [`DE/AO/erfassungs-chat/`](DE/AO/erfassungs-chat/README.md) — Prototyp: geführter Mandanten-Chat (Azure OpenAI, Managed Identity), Schema automatisch aus dem PnP-Skript abgeleitet; nur Testdaten, nicht deployt
- Übersicht: [`DE/AO/README.md`](DE/AO/README.md)

### Einkommensteuer (EStG)

- Übersicht: [`DE/EStG/README.md`](DE/EStG/README.md) — drei Ebenen, Ordnerstruktur, Zahlen, bekannte Lücken (Anlage S, Anlage FG)
- [Anlage AUS (VZ 2025)](DE/EStG/2025/anlage-aus/README.md) — Ausländische Einkünfte und Steuern; 61 Felder, 14 Erhebungsfragen ([Feldkatalog](DE/EStG/2025/anlage-aus/formulardaten-anlage-aus-2025.md), [Erhebungsliste](DE/EStG/2025/anlage-aus/erhebungsliste-anlage-aus-2025.md))
- [Anlage AVEÜR (VZ 2025)](DE/EStG/2025/anlage-aveuer/README.md) — Anlageverzeichnis / Umlaufvermögen zur EÜR; 96 Felder, 19 Erhebungsfragen ([Feldkatalog](DE/EStG/2025/anlage-aveuer/formulardaten-anlage-aveuer-2025.md), [Erhebungsliste](DE/EStG/2025/anlage-aveuer/erhebungsliste-anlage-aveuer-2025.md))
- [Anlage EÜR (VZ 2025)](DE/EStG/2025/anlage-euer/README.md) — Einnahmenüberschussrechnung (§ 4 Abs. 3 EStG); 114 Felder, 59 Erhebungsfragen ([Feldkatalog](DE/EStG/2025/anlage-euer/formulardaten-anlage-euer-2025.md), [Erhebungsliste](DE/EStG/2025/anlage-euer/erhebungsliste-anlage-euer-2025.md))
- [Anlage FG-S (VZ 2025)](DE/EStG/2025/anlage-fg-s/README.md) — Feststellung der Einkünfte aus selbständiger Arbeit; 6 Felder, 5 Erhebungsfragen ([Feldkatalog](DE/EStG/2025/anlage-fg-s/formulardaten-anlage-fg-s-2025.md), [Erhebungsliste](DE/EStG/2025/anlage-fg-s/erhebungsliste-anlage-fg-s-2025.md))
- [Anlage SZ (VZ 2025)](DE/EStG/2025/anlage-sz/README.md) — Nicht abziehbare Schuldzinsen (zur EÜR); 30 Felder, 8 Erhebungsfragen ([Feldkatalog](DE/EStG/2025/anlage-sz/formulardaten-anlage-sz-2025.md), [Erhebungsliste](DE/EStG/2025/anlage-sz/erhebungsliste-anlage-sz-2025.md))
- [Anlage V-FeWo (VZ 2025)](DE/EStG/2025/anlage-v-fewo/README.md) — Ferienwohnungen / kurzfristige Vermietung; 52 Felder, 17 Erhebungsfragen ([Feldkatalog](DE/EStG/2025/anlage-v-fewo/formulardaten-anlage-v-fewo-2025.md), [Erhebungsliste](DE/EStG/2025/anlage-v-fewo/erhebungsliste-anlage-v-fewo-2025.md))
- [Anlage V-Sonstige (VZ 2025)](DE/EStG/2025/anlage-v-sonstige/README.md) — Weitere Einkünfte aus Vermietung/Verpachtung; 65 Felder, 9 Erhebungsfragen ([Feldkatalog](DE/EStG/2025/anlage-v-sonstige/formulardaten-anlage-v-sonstige-2025.md), [Erhebungsliste](DE/EStG/2025/anlage-v-sonstige/erhebungsliste-anlage-v-sonstige-2025.md))
- [Anlage V (VZ 2025)](DE/EStG/2025/anlage-v/README.md) — Vermietung/Verpachtung bebauter Grundstücke; 168 Felder, 38 Erhebungsfragen ([Feldkatalog](DE/EStG/2025/anlage-v/formulardaten-anlage-v-2025.md), [Erhebungsliste](DE/EStG/2025/anlage-v/erhebungsliste-anlage-v-2025.md))
- [ESt 1 A (VZ 2025)](DE/EStG/2025/est1a/README.md) — Hauptvordruck, unbeschränkt Steuerpflichtige; 65 Felder, 22 Erhebungsfragen ([Feldkatalog](DE/EStG/2025/est1a/formulardaten-est1a-2025.md), [Erhebungsliste](DE/EStG/2025/est1a/erhebungsliste-est1a-2025.md))
- [ESt 1 C (VZ 2025)](DE/EStG/2025/est1c/README.md) — Hauptvordruck, beschränkt Steuerpflichtige; 126 Felder, 28 Erhebungsfragen ([Feldkatalog](DE/EStG/2025/est1c/formulardaten-est1c-2025.md), [Erhebungsliste](DE/EStG/2025/est1c/erhebungsliste-est1c-2025.md))
- [ESt 1 D (VZ 2025)](DE/EStG/2025/est1d/README.md) — Gesonderte Feststellung (Einzelunternehmer, mehrere Finanzämter); 11 Felder, 5 Erhebungsfragen ([Feldkatalog](DE/EStG/2025/est1d/formulardaten-est1d-2025.md), [Erhebungsliste](DE/EStG/2025/est1d/erhebungsliste-est1d-2025.md))

### Körperschaftsteuer (KStG)
_noch keine Dokumente_

### Gewerbesteuer (GewStG)
_noch keine Dokumente_

### Umsatzsteuer (UStG)

- Übersicht: [`DE/UStG/README.md`](DE/UStG/README.md) — drei Ebenen, Ordnerstruktur, Zahlen, bekannte Lücken
- [Anlage UN (VZ 2025)](DE/UStG/2025/anlage-un/README.md) — Umsatzsteuererklärung für im Ausland ansässige Unternehmer; 25 Felder, 9 Erhebungsfragen ([Feldkatalog](DE/UStG/2025/anlage-un/formulardaten-anlage-un-2025.md), [Erhebungsliste](DE/UStG/2025/anlage-un/erhebungsliste-anlage-un-2025.md))
- [USt 2 A (VZ 2025)](DE/UStG/2025/ust2a/README.md) — Umsatzsteuererklärung; 155 Felder, 54 Erhebungsfragen ([Feldkatalog](DE/UStG/2025/ust2a/formulardaten-ust2a-2025.md), [Erhebungsliste](DE/UStG/2025/ust2a/erhebungsliste-ust2a-2025.md))

### Erbschaft- und Schenkungsteuer (ErbStG)
_noch keine Dokumente_

### Außensteuergesetz (AStG)

- [Formulardaten: ASt-Mitteilung nach § 6 AStG](DE/AStG/formulardaten-mitteilung-6-astg.md) — Wegzugsbesteuerung / Stundungsmitteilung (ggf. InvStG)
- Übersicht: [`DE/AStG/README.md`](DE/AStG/README.md)

### Substanzprüfung Holding-KG

- [Einheitliches Datenmodell: Substanzprüfung Holding-KG (Version 3)](DE/Substanz-Holding-KG/Einheitliches-Datenmodell-Substanzpruefung-Holding-KG.md) — Tagesgeschäft statt Einzelvorgang, 24 gemeinsame Listen + Dokumentbibliothek + `InterneBewertungen_<Standort>`, Listensplit-Begründungen, Wiederverwendung AO-Listen, Erfassungsreferenz-Schutz, Berechtigungskonzept `InterneBewertungen_ZH`/`InterneBewertungen_HH`, Änderungsprotokoll V2→V3 und Update 2→Update 3
- [Fragenkatalog (Version 3)](DE/Substanz-Holding-KG/Fragenkatalog-Substanzpruefung-Holding-KG.md) — alle Fragen (S/H/T/D/V/K/G/P/Z/O/R/A/C/N) mit stabilen IDs, Mandantensicht/interner Hinweis getrennt
- [Feldkatalog (maschinenlesbar, SchemaVersion 3)](DE/Substanz-Holding-KG/feldkatalog/feldkatalog.json) — Formular/Frage-ID/Antworttyp/Auswahlcode/ZielListe/ZielSpalte + Codebooks
- SharePoint-Umsetzung (Listen, Forms): [`DE/Substanz-Holding-KG/sharepoint-forms/`](DE/Substanz-Holding-KG/sharepoint-forms/README.md)
- Übersicht: [`DE/Substanz-Holding-KG/README.md`](DE/Substanz-Holding-KG/README.md)

---

## Schweizer Steuerrecht (`CH/`)

### Direkte Bundessteuer (DBG)

- [Quellensteuer: Tarifformat](CH/DBG/quellensteuer-tarifformat.md) — ESTV-Satzarten, Feldlayout, Lookup
- [Quellensteuer: Aktualisierung](CH/DBG/quellensteuer-aktualisierung.md) — Bezugskalender 2026, Weiterverbreitung ja
- [QSt-Tarifcodes](CH/DBG/qst-tarifcodes.csv) — maschinenlesbare Codeliste
- [Tarife 2026](CH/DBG/tarife/2026/) — Manifest und Schweiz-ZIP (Löhne + übrige Einkünfte, 26 Kantone)

### Steuerharmonisierungsgesetz (StHG)
_noch keine Dokumente_

### EasyGov / Unternehmensgründung

- [Feldinventar EasyGov-Unternehmensgründung](CH/EasyGov/README.md) — Portal-Feldkatalog, Meldepflichten-Matrix, Wertelisten, SharePoint-Listen (Stand 15.11.2026)
- [Handelsregisteranmeldung Einzelunternehmen](CH/Handelsregister/handelsregister_einzelunternehmen_formularfelder_lp_beratung.md) — anonymisierte Felderanalyse eines EasyGov-Ausdrucks (Formularstand 11.8.2025)

### Mehrwertsteuer (MWSTG)
_noch keine Dokumente_

### Verrechnungssteuer (VStG)
_noch keine Dokumente_

### Stempelabgaben (StG)
_noch keine Dokumente_

---

## Grenzüberschreitend DE–CH (`DE-CH/`)

### Doppelbesteuerungsabkommen DE–CH
- Praxis-Formularmuster (ESt 1 D / ESt 1 C, Art. 14 DBA DE–CH, Kostenaufteilung) in [ELSTER-Portal: Ausfüllhinweise](DE/elster/praxis/ausfuellhinweise-portal.md) Abschnitt 9; fachliche DBA-Seiten stehen noch aus

### Wegzug / Zuzug
_noch keine Dokumente_

---

## Arbeitsmaterialien (`Arbeitsmaterialien/`)

### Checklisten
_noch keine Dokumente_

### Muster / Vorlagen
_noch keine Dokumente_

### Rechtsprechungsübersichten
_noch keine Dokumente_

---

## OneNote-Export (`Notizbuch-fuer-Wissen/`)

Export des SharePoint-Notizbuchs **Notizbuch für Wissen** (Site `Wissen`). Pro Abschnitt ein Ordner.

| Abschnitt | Status |
|---|---|
| [`Diverses/`](Notizbuch-fuer-Wissen/Diverses/) | fertig |
| [`International/`](Notizbuch-fuer-Wissen/International/) | DBA-DE-CH + Internationales Steuerrecht fertig; Transferpricing weitgehend |
| [`Recht-allgemein/`](Notizbuch-fuer-Wissen/Recht-allgemein/) | Datenschutz, Diverse, Schwarzarbeit, Steuerstrafrecht (läuft) |
| [`Jagen_Sammeln/`](Notizbuch-fuer-Wissen/Jagen_Sammeln/) | leer / ohne Seiten |
| Steuern CH, Steuern DE | ausstehend (Graph-Throttling) |

Details: [`Notizbuch-fuer-Wissen/README.md`](Notizbuch-fuer-Wissen/README.md) — bislang ~1300 Markdown-Seiten.

---

## Implementierung Tax Legal Knowledge System (`docs/implementation/`)

Steuerung der maschinenlesbaren Schicht (Phase 0 ff.). Keine zweite juristische Bibliothek.

| Datei | Inhalt |
|---|---|
| [`INVENTORY.md`](docs/implementation/INVENTORY.md) | Bestandsregister |
| [`GAP_ANALYSIS.md`](docs/implementation/GAP_ANALYSIS.md) | Lücken gegen die neun Zielgebiete |
| [`IMPLEMENTATION_PLAN.md`](docs/implementation/IMPLEMENTATION_PLAN.md) | PR-Reihenfolge |
| [`DECISIONS.md`](docs/implementation/DECISIONS.md) | Entscheidungen Nils und offene Fragen |
| [`STATUS.md`](docs/implementation/STATUS.md) | Fortschritt |

Maschinenlesbare Schicht (Phase 1): [`schema/lkg/`](schema/lkg/README.md), Instanzen unter [`data/lkg/examples/`](data/lkg/examples/valid-ao-171.json), Validator [`tools/lkg-validate/`](tools/lkg-validate/package.json).

## Verrechnungspreise (`TP/`)

- [`TP/README.md`](TP/README.md): Abgrenzung der Ablagen (Technik, Fachwissen, Qualitätsstandard)
- [FAR-Gestaltungsfall: Fachwissen für das Gutachten](TP/far-gestaltungsfall-fachwissen.md): Rollen-/Scope-Treue, DEMPE, Methodenwahl, Durchlaufkosten, Residualgewinn, Dokumentation und Fristen
- [FAR Stufe 1: Fachmodell, Pflichtdaten und Datenbeschaffung](TP/far-stufe1-fachmodell-und-datenbeschaffung.md): Sechs-Ebenen-Sachverhalt, Soll-Prozess, FAR-Inventar E0 bis E4, Revisionsbedingungen, Pflichtdaten-Katalog, zweistufige FiBu-Datenbeschaffung, Mandatssite mit fünf SharePoint-Listen
