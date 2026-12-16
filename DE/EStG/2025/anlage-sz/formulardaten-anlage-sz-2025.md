# Feldkatalog Anlage SZ 2025 (Formulardaten)

**Stand:** 2026-12-16
**VZ:** 2025
**Quelle:** BMF-Schreiben vom 29.08.2025 mit Vordruck und Anleitung 2025 (Vordruckstand August 2025), siehe [README.md](README.md). Maschinenlesbar: [feldkatalog-anlage-sz-2025.json](feldkatalog-anlage-sz-2025.json).

Zeilennummern und Kennzahlen gelten nur für VZ 2025. „Pflicht“ ist die Einordnung der Kanzlei (der amtliche Vordruck verlangt, nicht betroffene Zeilen leer zu lassen). Felder ohne Kz: „–“. ERiC-Pfade: nicht öffentlich belegt (im JSON `null`).


## Kopf

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 1 | – | Name des Steuerpflichtigen | text | pflicht | – |
| 2 | – | Vorname | text | pflicht | – |
| 3 | – | (Betriebs-)Steuernummer | steuernummer | pflicht | Hinweis: Nur Ziffernanzahl im Formular-Schema angenommen (10–13) |
| 4 | – | Wirtschafts-Identifikationsnummer | text | bedingt | Nur wenn vergeben – Hinweis: Vordruck: vorgedrucktes „DE“, Bindestrich, Ziffernfelder; im Vordruck ohne Kz |

## 1. Ermittlung des maßgeblichen Gewinns/Verlusts für Zwecke des § 4 Abs. 4a EStG

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 5 | – | Betriebseinnahmen (Übertrag aus Zeile 23 der Anlage EÜR) | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Übertrag aus Anlage EÜR |
| 6 | – | abzüglich Betriebsausgaben (Übertrag aus Zeile 75 der Anlage EÜR) | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „−“; Übertrag aus Anlage EÜR |
| 7 | 151 | zuzüglich steuerfreie Gewinne, die nicht in der Anlage EÜR enthalten sind | betrag_eur_cent | optional | Hinweis: Vordruck: „+“ |
| 8 | 152 | abzüglich nicht abziehbare Betriebsausgaben | betrag_eur_cent | optional | Hinweis: Vordruck: „−“; Fußnote 1: sind den Zeilen 62 bis 67, 72 (abzüglich Zeile 73) und ggf. Zeile 74 der Anlage EÜR zu entnehmen |
| 9 | 153 | zuzüglich Gewinne bzw. abzüglich Verluste aus Beteiligungen an vermögensverwaltenden Personengesellschaften und abzüglich Ergebnisanteile aus Kostenträgergemeinschaften (in Zeile 91 der Anlage EÜR enthalten) | betrag_eur_cent | optional | Hinweis: Vordruck: „+/−“; Wert aus Z. 91 der Anlage EÜR außer Gewinn-/Verlustanteilen aus Mitunternehmerschaften (Anleitung) |
| 10 | 154 | zuzüglich Veräußerungs-/Aufgabegewinn bzw. abzüglich Veräußerungs-/Aufgabeverlust und zuzüglich Hinzu- bzw. abzüglich Abrechnungen beim Wechsel der Gewinnermittlungsart | betrag_eur_cent | optional | Hinweis: Vordruck: „+/−“; Fußnote 2: Hinzu-/Abrechnungen beim Wechsel sind Zeile 89 der Anlage EÜR zu entnehmen |
| 11 | – | Maßgeblicher Gewinn/Verlust für Zwecke des § 4 Abs. 4a EStG (in Zeile 13 eintragen) | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |

## 2. Ermittlung der Über-/Unterentnahmen

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 12 | 100 | Entnahmen (Übertrag aus Zeile 106 der Anlage EÜR) | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „+“; Übertrag aus Anlage EÜR |
| 13 | – | abzüglich Gewinn/zuzüglich Verlust (Betrag aus Zeile 11) | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „−/+“ |
| 14 | 210 | Einlagen (Übertrag aus Zeile 107 der Anlage EÜR) | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „−“; Übertrag aus Anlage EÜR |
| 15 | – | Über-/Unterentnahme des laufenden Wirtschaftsjahres | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |
| 16 | 315 | zuzüglich Über-/abzüglich Unterentnahmen der vorangegangenen Wirtschaftsjahre (Betrag aus Zeile 17 der Anlage SZ des Vorjahres) | betrag_eur_cent | optional | Hinweis: Vordruck: „+/−“; Fußnote 3: Wurde im Vorjahr keine Anlage SZ übermittelt, sind die Beträge aus den Vorjahren zu ermitteln |
| 17 | – | Kumulierte Über-/Unterentnahmen | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |

## 3. Ermittlung des Entnahmenüberschusses

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 18 | – | Entnahmen des laufenden Wirtschaftsjahres (Betrag aus Zeile 12) | betrag_eur_cent | optional | berechnet/Übertrag |
| 19 | 325 | Entnahmen der vorangegangenen Wirtschaftsjahre (Betrag aus Zeile 20 der Anlage SZ des Vorjahres) | betrag_eur_cent | optional | Hinweis: Vordruck: „+“; Fußnote 3: Wurde im Vorjahr keine Anlage SZ übermittelt, sind die Beträge aus den Vorjahren zu ermitteln |
| 20 | – | Kumulierte Entnahmen | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |
| 21 | – | Einlagen des laufenden Wirtschaftsjahres (Betrag aus Zeile 14) | betrag_eur_cent | optional | berechnet/Übertrag |
| 22 | 335 | Einlagen der vorangegangenen Wirtschaftsjahre (Betrag aus Zeile 23 der Anlage SZ des Vorjahres) | betrag_eur_cent | optional | Hinweis: Vordruck: „+“; Fußnote 3: Wurde im Vorjahr keine Anlage SZ übermittelt, sind die Beträge aus den Vorjahren zu ermitteln |
| 23 | – | Kumulierte Einlagen | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“, danach „−“ (Abzug von Zeile 20) |
| 24 | – | Kumulierter Entnahmenüberschuss | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |

## 4. Nicht abziehbare Schuldzinsen

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 25 | – | 6 % des niedrigeren Betrags aus Zeile 17 oder 24 (Ergibt sich in Zeile 17 oder 24 ein negativer Betrag, ist hier der Wert „0“ einzutragen.) | betrag_eur_cent | optional | berechnet/Übertrag |
| 26 | – | Übrige Schuldzinsen (Übertrag aus Zeile 56 der Anlage EÜR) | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Übertrag aus Anlage EÜR |
| 27 | 405 | Korrekturbetrag zu den übrigen Schuldzinsen (siehe Anleitung zur Anlage EÜR) | betrag_eur_cent | optional | Hinweis: Vordruck: „−“; Anleitung: weitere abziehbare übrige Schuldzinsen aus anderen Zeilen als Z. 56 der Anlage EÜR sowie Korrekturen z. B. wegen Teilabzugsverbot |
| 28 | – | Kürzungsbetrag gem. § 4 Abs. 4a Satz 4 EStG | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „−“; im Vordruck mit 2.050,00 EUR vorbelegt |
| 29 | – | Höchstbetrag der nicht abziehbaren Schuldzinsen (Ergibt sich ein negativer Betrag, ist hier der Wert „0“ einzutragen.) | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |

## 5. Hinzurechnungsbetrag nach § 4 Abs. 4a EStG

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 30 | – | Niedrigerer Betrag aus Zeile 25 oder 29 (Übertrag in Zeile 96 der Anlage EÜR) | betrag_eur_cent | optional | berechnet/Übertrag |
