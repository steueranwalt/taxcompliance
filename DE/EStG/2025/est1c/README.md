# ESt 1 C – VZ 2025

**Stand:** 2026-12-16
**VZ:** 2025

**Quellen:**

- Hauptvordruck ESt 1 C 2025 (Vordruckstand September 2025), Formular-Management-System der Bundesfinanzverwaltung – https://www.formulare-bfinv.de/ffw/action/invoke.do?id=034039_25 (Stand: Vordruck 2025, abgerufen 2026-12-16)
- Anleitung zum Hauptvordruck ESt 1 C 2025 (011_Anleitung_Hauptvordruck_ESt1C_2025.pdf, auf derselben FMS-Seite verlinkt) – https://www.formulare-bfinv.de/ffw/action/invoke.do?id=034039_25 (Stand: Anleitung 2025, abgerufen 2026-12-16)

## Zweck

Hauptvordruck der Einkommensteuererklärung für beschränkt steuerpflichtige Personen. Er dient zugleich der Erklärung zur Feststellung des verbleibenden Verlustvortrags, dem Antrag auf Festsetzung der Arbeitnehmer-Sparzulage und der Mobilitätsprämie (so die Kästchen in Zeilen 1 und 2 des Vordrucks). Datenschutzhinweis des Vordrucks nennt als Erhebungsgrundlage die §§ 149, 150 und 181 Abs. 2 AO, §§ 25 und 46 EStG und § 14 Abs. 4 des Fünften Vermögensbildungsgesetzes. Wer zur Abgabe verpflichtet ist bzw. antragsberechtigt ist, ergibt sich aus § 50 Abs. 2 EStG (Zeilen 37–40, 47 des Vordrucks); die Details stehen in der Anleitung.

## Aufbau (Vordruck 2025, 5 Seiten, Zeilen 1–94)

- Kopf, Steuernummer, Finanzamt/BZSt: Z. 1–5
- Allgemeine Angaben (Person, Anschrift, Bankverbindung): Z. 6–24
- Inländische Einkünfte (§ 50d, nichtselbständige Arbeit, Kapitalerträge), anzurechnende Steuern, § 36a, Veranlagung nach § 50 Abs. 2, Progressionsvorbehalt: Z. 25–48
- Arbeitnehmer-Sparzulage: Z. 49–50
- Sonderausgaben (Versorgungsleistungen, Spenden): Z. 51–66
- Grenzüberschreitende Steuergestaltungen: Z. 67–69
- Weitere Angaben (frühere unbeschränkte Steuerpflicht, AStG), Bevollmächtigte: Z. 70–89
- Ergänzende Angaben (Z. 90), Unterschrift (Z. 91–92), Mitwirkung (Z. 93–94)

## Besonderheiten

- Kanzleivorgabe: Mitwirkungsfelder (Z. 93, 94) bleiben leer (Korrektur 13.12.2026); im Katalog optional und in der Erhebungsliste nicht abgefragt. Der Vordruck enthält kein E-Mail-Feld.
- Zeilen mit „e“-Symbol: Daten liegen im Regelfall vor (Vordruckhinweis).
- Zeilennummer steht im Vordruck rechts neben/unter der jeweiligen Beschriftung; die Zuordnung wurde am Seitenbild geprüft.
- Anlagen (z. B. Anlage N, S, AUS, Sonderausgaben) werden getrennt geführt; für Anlage AUS siehe [../anlage-aus/README.md](../anlage-aus/README.md).
- Ausfüllpraxis im ELSTER-Portal: [DE/elster/praxis/ausfuellhinweise-portal.md](../../../elster/praxis/ausfuellhinweise-portal.md) (nur Verweis).
- ERiC-Pfade: Dokumentation nicht offen, überall null.

## Unverifiziert

Folgende Felder sind nicht eindeutig am Vordruck belegt (Zuordnung aus Spaltenlage abgeleitet):

- `z54_kz150_renten_festst_prozent` (Z. 54, Kz 150): Z. 54 hat im Vordruck keine eigenen Spaltenköpfe; Zuordnung Kz 150 = abziehbar (%) und Kz 151 = Betrag (EUR) ist nur aus der Spaltenlage unter Z. 51 (Kz 102 / 101) abgeleitet.
- `z54_kz151_renten_festst_betrag` (Z. 54, Kz 151): Spaltenlage wie Kz 101 in Z. 51 („tatsächlich gezahlt“); Zuordnung abgeleitet, nicht ausdrücklich beschriftet.

## Dateien

- [formulardaten-est1c-2025.md](formulardaten-est1c-2025.md)
- [feldkatalog-est1c-2025.json](feldkatalog-est1c-2025.json)
- [est1c-2025.schema.json](est1c-2025.schema.json)
- [erhebungsliste-est1c-2025.json](erhebungsliste-est1c-2025.json)
- [erhebungsliste-est1c-2025.md](erhebungsliste-est1c-2025.md)
