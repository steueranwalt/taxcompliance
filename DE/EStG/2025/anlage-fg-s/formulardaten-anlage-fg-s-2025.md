# Formulardaten: Anlage FG-S – VZ 2025 (teilweise)

**Stand:** 2026-12-16
**VZ:** 2025

**Quellen:**

- ELSTER-Hilfe: Anleitung zur Erklärung zur gesonderten Feststellung von Grundlagen für die Einkommensbesteuerung 2025 – https://www.elster.de/eportal/helpGlobal?themaGlobal=help_fein_95_2025 (Stand: VZ 2025 (Abgabefrist 31.07.2026), abgerufen 2026-12-16)
- ELSTER: Gesonderte Feststellung von Grundlagen für die Einkommensbesteuerung (ESt 1 D) – https://www.elster.de/eportal/formulare-leistungen/alleformulare/fein95 (Stand: VZ 2025, abgerufen 2026-12-16)

> Unvollständig: Der amtliche Vordruck 2025 war nicht abrufbar. Aufgenommen ist nur, was die ELSTER-Hilfe belegt. Alle Felder mit „verifiziert: nein“ sind nicht am Vordruck geprüft.

## Laufende Einkünfte

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| – | – | Laufende Einkünfte (Gewinn) aus selbständiger Arbeit | betrag_eur | pflicht | – | nein |

## Veräußerungsgewinn bei Veräußerung / Aufgabe

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 12-14 | – | Angaben zur Veräußerung / Aufgabe des ganzen Betriebs, eines Teilbetriebs oder eines Mitunternehmeranteils | text | bedingt | Nur bei Veräußerung oder Aufgabe | ja |

## Tarifbegünstigte Einkünfte / weitere Angaben

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 22 | – | Veräußerungsgewinne nach § 6b Abs. 1 oder Abs. 3 EStG (zu übertragen / überwachen) | betrag_eur | bedingt | Nur bei § 6b-Vorgängen; ohne den Teil nach § 6b Abs. 10 EStG | ja |
| 23 | – | Veräußerungsgewinne nach § 6b Abs. 10 EStG (zu übertragen / überwachen, auch bei Betriebsveräußerung/-aufgabe insgesamt) | betrag_eur | bedingt | Nur bei § 6b Abs. 10 EStG | ja |
| 24 | – | Anteil an den nicht versteuerten stillen Reserven (Veräußerung Mitunternehmeranteil gegen Festpreis und Rente, Wahl nachträgliche Betriebseinnahmen) | betrag_eur | bedingt | Nur bei Veräußerung eines Mitunternehmeranteils mit Festpreis und Leibrente/Zeitrente und entsprechender Wahl | ja |

## Nachversteuerung / Übertragung nach § 34a EStG

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 34 | – | Nachversteuerung / Übertragung des nachversteuerungspflichtigen Betrags nach § 34a EStG | betrag_eur | bedingt | Nur wenn Thesaurierungsbegünstigung nach § 34a EStG betroffen; bei mehreren Gründen einen einschlägigen Wert eintragen und im Hauptvordruck erläutern | ja |

## Hinweise zu Feldern

- `nz_laufende_einkuenfte`: Vor Abzug ausländischer Steuern und vor Teilfreistellung nach §§ 20, 21 InvStG; Teileinkünfte zu 100 % (ELSTER-Hilfe). Zeilen/Kz und Feinaufteilung (Teileinkünfteverfahren, Teilfreistellung, Leistungsvergütungen) nicht belegt.
- `z12_14_veraeusserung_aufgabe`: Zeilen 12 bis 14 laut ELSTER-Hilfe; Einzelfelder (Daten, Gewinne) nicht belegt. Vertragsunterlagen in Kopie einreichen, falls noch nicht vorgelegt.
- `z22_veraeusserungsgewinne_6b`: Zeile und Inhalt laut ELSTER-Hilfe 2025 belegt (Wortlaut sinngemäß); Kz nicht belegt.
- `z23_veraeusserungsgewinne_6b_abs10`: Zeile und Inhalt laut ELSTER-Hilfe 2025 belegt (Wortlaut sinngemäß); Kz nicht belegt.
- `z24_anteil_stille_reserven_rente`: Zeile und Inhalt laut ELSTER-Hilfe 2025 belegt (Wortlaut sinngemäß); Kz nicht belegt.
- `z34_nachversteuerung_34a`: ELSTER-Hilfe nennt 'Zeilen 34'; weitere Zeilen, Kz und Wortlaut nicht belegt.
