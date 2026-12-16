# Formulardaten: ESt 1 D – VZ 2025 (teilweise)

**Stand:** 2026-12-16
**VZ:** 2025

**Quellen:**

- ELSTER-Hilfe: Anleitung zur Erklärung zur gesonderten Feststellung von Grundlagen für die Einkommensbesteuerung 2025 – https://www.elster.de/eportal/helpGlobal?themaGlobal=help_fein_95_2025 (Stand: VZ 2025 (Abgabefrist 31.07.2026), abgerufen 2026-12-16)
- ELSTER: Gesonderte Feststellung von Grundlagen für die Einkommensbesteuerung (ESt 1 D) – https://www.elster.de/eportal/formulare-leistungen/alleformulare/fein95 (Stand: VZ 2025, abgerufen 2026-12-16)

> Unvollständig: Der amtliche Vordruck 2025 war nicht abrufbar. Aufgenommen ist nur, was die ELSTER-Hilfe belegt. Alle Felder mit „verifiziert: nein“ sind nicht am Vordruck geprüft.

## Allgemeine Angaben

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 3 | – | Wirtschafts-Identifikationsnummer | text | bedingt | Nur wenn dem Betrieb/der Tätigkeit vom BZSt bereits eine W-IdNr zugeteilt wurde (DE + 9 Ziffern, ggf. 5-stelliges Unterscheidungsmerkmal) | ja |

## Anschrift des Unternehmens

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| – | – | Bezeichnung des Betriebs / der Tätigkeit | text | pflicht | – | nein |
| – | – | Anschrift des Betriebs / der Tätigkeit | text | pflicht | – | nein |
| – | – | Art des Betriebs / der Tätigkeit | text | pflicht | – | nein |

## Angaben zum Unternehmer

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 13-23 | – | Private Wohnanschrift | text | pflicht | – | ja |
| 24 | – | Wohnsitzfinanzamt | text | pflicht | – | ja |
| 25 | – | Steuernummer beim Wohnsitzfinanzamt | steuernummer | pflicht | – | ja |
| 25 | – | Identifikationsnummer | identifikationsnummer | pflicht | – | ja |

## Bei der Anfertigung dieser Steuererklärung hat mitgewirkt

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| – | – | Angaben zur Mitwirkung bei der Erstellung (beratende Person) | text | optional | – | nein |

## Zusendung des Feststellungsbescheides

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| – | – | Zustellbevollmächtigter (Kästchen) | ankreuzfeld | optional | – | nein |

## Ergänzende Angaben zur Feststellungserklärung

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 34 | – | Ergänzende Angaben zur Feststellungserklärung | text | bedingt | Wenn in den Anlagen FG-L/-G/-S mehrere Gründe für Nachversteuerung/Übertragung nach § 34a EStG vorliegen: Erläuterung als fließender Text ohne Absätze | ja |

## Hinweise zu Feldern

- `z03_wirtschafts_idnr`: Bezeichnung 'Wirtschafts-Identifikationsnummer' und Zeile 3 laut ELSTER-Hilfe; Kz nicht belegt.
- `nz_betrieb_bezeichnung`: Zeilennummer nicht belegt. Zeile und Inhalt laut ELSTER-Hilfe 2025 belegt (Wortlaut sinngemäß); Kz nicht belegt.
- `nz_betrieb_anschrift`: Zeilennummer nicht belegt. Zeile und Inhalt laut ELSTER-Hilfe 2025 belegt (Wortlaut sinngemäß); Kz nicht belegt.
- `nz_betrieb_art`: Zeilennummer nicht belegt. Zeile und Inhalt laut ELSTER-Hilfe 2025 belegt (Wortlaut sinngemäß); Kz nicht belegt.
- `z13_23_wohnanschrift`: Zeilen 13 bis 23 laut ELSTER-Hilfe; Einzelfelder (Name, Anschrift) nicht belegt. Hier als ein Block geführt.
- `z24_wohnsitzfinanzamt`: Zeile und Inhalt laut ELSTER-Hilfe 2025 belegt (Wortlaut sinngemäß); Kz nicht belegt.
- `z25_steuernummer_wohnsitz`: Zeile und Inhalt laut ELSTER-Hilfe 2025 belegt (Wortlaut sinngemäß); Kz nicht belegt.
- `z25_idnr`: Zeile und Inhalt laut ELSTER-Hilfe 2025 belegt (Wortlaut sinngemäß); Kz nicht belegt.
- `nz_mitwirkung`: Kanzleivorgabe: leer lassen (Korrektur 13.12.2026). Teilseite 2 laut ELSTER-Hilfe; Einzelfelder/Zeilen nicht belegt.
- `nz_zustellbevollmaechtigter`: Kanzleivorgabe: Kästchen Zustellbevollmächtigter wird nie angekreuzt. Teilseite 3 'Zusendung des Feststellungsbescheides' laut ELSTER-Hilfe; Existenz und Wortlaut des Kästchens nicht am Vordruck belegt.
- `z34_ergaenzende_angaben`: Zeile 34 laut ELSTER-Hilfe; Auswahlwerte des Grundfeldes nicht belegt. Zeile und Inhalt laut ELSTER-Hilfe 2025 belegt (Wortlaut sinngemäß); Kz nicht belegt.
