# Gesamtindex – Tax Compliance Wissensbasis

> Dieser Index wird laufend ergänzt, wenn neue Materialien eingestellt werden.

## Deutsches Steuerrecht (`DE/`)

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
_noch keine Dokumente_

### Körperschaftsteuer (KStG)
_noch keine Dokumente_

### Gewerbesteuer (GewStG)
_noch keine Dokumente_

### Umsatzsteuer (UStG)
_noch keine Dokumente_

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
