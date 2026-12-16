# Anlage AUS – VZ 2025

**Stand:** 2026-12-16
**VZ:** 2025

**Quellen:**

- Anlage AUS 2025 (Vordruckstand Oktober 2025), Formular-Management-System der Bundesfinanzverwaltung – https://www.formulare-bfinv.de/ffw/action/invoke.do?id=034010_25 (Stand: Vordruck 2025, abgerufen 2026-12-16)
- Anleitung zur Anlage AUS 2025 (019_Anleitung_Anlage_AUS_2025.pdf, auf der FMS-Seite verlinkt) – https://www.formulare-bfinv.de/ffw/action/invoke.do?id=034010_25 (Stand: Anleitung 2025, abgerufen 2026-12-16)
- ELSTER-Hilfe, Anlage AUS (Einkommensteuererklärung 2025) – https://www.elster.de/eportal/helpGlobal?themaGlobal=help_est_ufa_10_2025 (Stand: VZ 2025, abgerufen 2026-12-16)

## Zweck

Die Anlage AUS ist für ausländische Einkünfte und Steuern zu verwenden: Anrechnung und Abzug ausländischer Steuern, Hinzurechnungsbesteuerung und Familienstiftungen nach dem AStG, § 2a-EStG-Verluste und nach DBA steuerfreie Einkünfte mit Progressionsvorbehalt (§ 32b EStG). Jeder Ehegatte / Lebenspartner mit ausländischen Einkünften gibt eine eigene Anlage AUS ab (Vordruckhinweis). Bei Auslandssachverhalten besteht eine erhöhte Mitwirkungspflicht; Belege bitte in Kopie einreichen (Vordruck). Rechtsgrundlagen im Einzelnen: Anleitung 2025 (§§ 34c, 34d, 32b, 2a, 50d EStG; §§ 7–15 AStG).

## Aufbau (Vordruck 2025, 3 Seiten, Zeilen 1–52)

- Kopf: Z. 1–3 (Name, Vorname, Steuernummer, lfd. Nr., Person A/B)
- Einkünfte und anzurechnende ausländische Steuern je Staat / Spezial-Investmentfonds (3 Spalten): Z. 4–13
- Nur in der ersten Anlage AUS: Z. 14 (Pauschalierung § 34c Abs. 5), Z. 15–16 (§ 50d Abs. 7), Z. 17–18 (§ 50d Abs. 10), Z. 19–24 (Hinzurechnungsbesteuerung), Z. 25–30 (Familienstiftungen)
- § 2a-Verluste (nicht DBA-steuerfrei): Z. 31–35
- Progressionsvorbehalt (DBA-steuerfrei): Z. 36–47; negative DBA-Einkünfte nach § 2a: Z. 48–52

## Besonderheiten

- Wiederholbare Gruppen im Formular-Schema als Arrays: `staaten` (3), `verluste_2a_inland` (5), `progressionsvorbehalt_32b` (5), `verluste_2a_dba` (5).
- Berechnete Felder (Summenspalten) sind im Katalog als `berechnet` markiert und werden nicht erhoben.
- Der Vordruck enthält keine Mitwirkungs- und E-Mail-Felder.
- Ausfüllpraxis im ELSTER-Portal: [DE/elster/praxis/ausfuellhinweise-portal.md](../../../elster/praxis/ausfuellhinweise-portal.md) (nur Verweis).
- Zusammenhang: [ESt 1 C](../est1c/README.md) (Z. 25 und 28 dort nennen dieselben Kz 824/827/828 für beschränkt Steuerpflichtige).
- ERiC-Pfade: Dokumentation nicht offen, überall null.

## Unverifiziert

- `z44_steuerstundungsmodell_zeile` (Z. 44): Im Vordruck ein kleines Eingabefeld für die Zeilennummer; Datentyp aus dem Seitenbild abgeleitet, Auslassung „…“ im Wortlaut ergänzt.

## Dateien

- [formulardaten-anlage-aus-2025.md](formulardaten-anlage-aus-2025.md)
- [feldkatalog-anlage-aus-2025.json](feldkatalog-anlage-aus-2025.json)
- [anlage-aus-2025.schema.json](anlage-aus-2025.schema.json)
- [erhebungsliste-anlage-aus-2025.json](erhebungsliste-anlage-aus-2025.json)
- [erhebungsliste-anlage-aus-2025.md](erhebungsliste-anlage-aus-2025.md)
