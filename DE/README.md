# ELSTER-Infrastruktur: Schnittstellenbeschreibungen und Taxonomien

Generische Transport-, Verwaltungs- und Nebenverfahrens-Infrastruktur von ELSTER, auf der jedes Fachverfahren (ESt, KSt, USt, GewSt, ErbSt, Lohnsteuer …) aufsetzt. Ausgewertet aus dem Ordner `01 Projekte/ELSTER-Entwickler` (11 Schnittstellenpakete + Referenzdaten), Stand der Pakete 2026-01 bis 2026-07-24, Sichtung 19.9.2026.

**Wichtige Abgrenzung:** Die eigentlichen Formular-Schnittstellen der Steuererklärungen (ESt, KSt, USt-VA, GewSt, ErbSt mit ihren Kennziffern-Katalogen) liegen **nicht** in den gesichteten Unterlagen, sondern im separaten ERiC-/Vordruck-Entwicklerpaket. Die hier dokumentierte Infrastruktur ist die Schicht darunter (Transport, Authentifizierung, Datenabholung, Dokumenttyp- und Fehlercode-Kataloge).

## Dokumente

| Dokument | Inhalt |
|---|---|
| [`elster-transportschicht-und-verfahren.md`](elster-transportschicht-und-verfahren.md) | ElsterXML-Grundaufbau (TransferHeader/NutzdatenHeader), Authentifizierung/Verschlüsselung, Online-/Offline-Verfahren, Verfahren-Datenart-Vorgang-Taxonomie je Paket (ElsterDatenabholung, ElsterKontoabfrage, ElsterObjektspeicher/OTTER, RABE, ElsterLohn, LAVENDEL/HMS) — fachliche Übersicht |
| [`elster-taxonomien-kataloge.md`](elster-taxonomien-kataloge.md) | DIVA-Schlüsselkatalog „Art des Schreibens", Fehlerliste/Klassifizierung, Bescheidnummern-Kataloge (ESt/GSt/USt), Prüfziffernverfahren, Finanzamtsdaten — fachliche Übersicht |
| [`elster/`](elster/README.md) | **Detailseite je Paket/Formular/Katalog** (Zweck, Verfahren/Datenart/Vorgang, Taxonomie, Quellen, Gaps), Rohinventar [`elster/inventar.json`](elster/inventar.json), explizite ERiC-/Portal-Lücken (ElsterLohn-ZIP, VaSt-ZIP, ERiC-Formularpakete) |

## Bezug zu den übrigen `DE/AO`- und `DE/AStG`-Dokumenten

Feldkatalog und Pflichtlogik der Erfassungsfragebögen und der BZSt2-/AStG-Meldungen stehen separat in [`AO/formulardaten-roherfassung.md`](AO/formulardaten-roherfassung.md), [`AO/Einheitliches-Datenmodell-steuerliche-Erfassung-DE-Auslandsbezug.md`](AO/Einheitliches-Datenmodell-steuerliche-Erfassung-DE-Auslandsbezug.md) und [`AStG/formulardaten-mitteilung-6-astg.md`](AStG/formulardaten-mitteilung-6-astg.md). Die dort verwendeten Katalogwerte (z. B. DIVA-`DateibezeichnungID`, Finanzamtsnummern) sind hier definiert — siehe [`elster/kataloge/`](elster/kataloge/).

**Hinweis zur ERiC-Lücke:** Die eigentlichen Formularfeldkataloge dieser Dokumente (steuerliche Erfassung, BZSt2, § 6 AStG, W-IdNr.) beruhen **nicht** auf einem ELSTER-Entwicklerpaket, sondern auf separat ausgewerteten Formularen; ein zugehöriges ELSTER-/ERiC-Entwicklerpaket liegt für diese Formulare nicht vor (siehe [`elster/README.md`](elster/README.md) Abschnitt 3.1).

**Betriebsablauf für den Kanzlei-Bot** (Formularvorschlag → Datenerfassung → ELSTER-Anmeldung HH/ZH → Absenden nur mit Freigabe → Übermittlungsprotokoll ablegen): siehe [`elster/elster-formularausfuellung-ablauf.md`](elster/elster-formularausfuellung-ablauf.md) mit der Vorschlagsliste [`elster/erfassungsformulare.json`](elster/erfassungsformulare.json). Portal- und Formularpraxis (ESt 1 C/1 D, EÜR, USt): [`elster/praxis/ausfuellhinweise-portal.md`](elster/praxis/ausfuellhinweise-portal.md).

Die SharePoint-Listenplanung (Inhaltstypen, Spalten, Forms, Pilot-Site) liegt im Repo `steuerkanzlei` unter `sharepoint-architektur/elster-listen/`.

## Steuererklärungen: Katalog, Feldkataloge, Erhebungslisten

Für die Jahreserklärungen und Anlagen gibt es eine eigene, dreistufige Ablage (Stand VZ 2025):

- **Ebene 1 – Katalog:** [`erklaerungen-katalog.md`](erklaerungen-katalog.md) ([JSON](erklaerungen-katalog.json), [Schema](erklaerungen-katalog.schema.json)) — welche Erklärungen/Anlagen es gibt, Rechtsgrundlage, Abgabeweg.
- **Ebene 2 – Feldkatalog je Vordruck:** Zeile, Kennzahl, Bezeichnung, Datentyp, Pflicht; Schema [`schemas/erklaerung-feldkatalog.schema.json`](schemas/erklaerung-feldkatalog.schema.json). Ablage unter [`EStG/`](EStG/README.md) und [`UStG/`](UStG/README.md) (`<Steuer>/<VZ>/<formular_id>/`).
- **Ebene 3 – Erhebungsliste je Vordruck:** welche Angaben und Belege wir vom Mandanten brauchen; Schema [`schemas/erklaerung-erhebungsliste.schema.json`](schemas/erklaerung-erhebungsliste.schema.json).

Die Feldkataloge beruhen auf amtlichen Vordrucken, Anleitungen und der ELSTER-Hilfe, nicht auf einem ERiC-Paket (siehe [`elster/README.md`](elster/README.md) Abschnitt 3.1). Verwendung im Ablauf: [`elster/elster-formularausfuellung-ablauf.md`](elster/elster-formularausfuellung-ablauf.md).
