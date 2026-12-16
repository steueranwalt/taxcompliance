# Feldkatalog Anlage AVEÜR 2025 (Formulardaten)

**Stand:** 2026-12-16
**VZ:** 2025
**Quelle:** BMF-Schreiben vom 29.08.2025 mit Vordruck und Anleitung 2025 (Vordruckstand August 2025), siehe [README.md](README.md). Maschinenlesbar: [feldkatalog-anlage-aveuer-2025.json](feldkatalog-anlage-aveuer-2025.json).

Zeilennummern und Kennzahlen gelten nur für VZ 2025. „Pflicht“ ist die Einordnung der Kanzlei (der amtliche Vordruck verlangt, nicht betroffene Zeilen leer zu lassen). Felder ohne Kz: „–“. ERiC-Pfade: nicht öffentlich belegt (im JSON `null`).


## Kopf

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 1 | – | Name des Steuerpflichtigen bzw. der Gesellschaft/Gemeinschaft/Körperschaft | text | pflicht | – |
| 2 | – | (Betriebs-)Steuernummer | steuernummer | pflicht | Hinweis: Nur Ziffernanzahl im Formular-Schema angenommen (10–13) |
| 3 | – | Wirtschafts-Identifikationsnummer | text | bedingt | Nur wenn vergeben – Hinweis: Vordruck: vorgedrucktes „DE“, Bindestrich, Ziffernfelder; im Vordruck ohne Kz |

## Grundstücke und grundstücksgleiche Rechte – Grund und Boden

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 4 | 100 | Summe Anschaffungs-/Herstellungskosten/Einlagewerte | betrag_eur_cent | optional | – |
| 5 | 101 | Summe Buchwerte zu Beginn des Gewinnermittlungszeitraums | betrag_eur_cent | optional | – |
| 6 | 102 | Summe Zugänge | betrag_eur_cent | optional | Hinweis: Vordruck: „+“ |
| 7 | 105 | Summe Abgänge (zu erfassen in Zeile 38 der Anlage EÜR) | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 8 | 106 | Summe Buchwerte am Ende des Gewinnermittlungszeitraums | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |

## Grundstücke und grundstücksgleiche Rechte – Gebäude

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 9 | 110 | Summe Anschaffungs-/Herstellungskosten/Einlagewerte | betrag_eur_cent | optional | – |
| 10 | 111 | Summe Buchwerte zu Beginn des Gewinnermittlungszeitraums | betrag_eur_cent | optional | – |
| 11 | 112 | Summe Zugänge | betrag_eur_cent | optional | Hinweis: Vordruck: „+“ |
| 12 | 113 | Summe Sonderabschreibungen nach § 7b EStG (zu erfassen in Zeile 34 der Anlage EÜR) | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 13 | 114 | Summe AfA | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 14 | 115 | Summe Abgänge (zu erfassen in Zeile 38 der Anlage EÜR) | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 15 | 116 | Summe Buchwerte am Ende des Gewinnermittlungszeitraums | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |

## Grundstücke und grundstücksgleiche Rechte – Andere (z. B. grundstücksgleiche Rechte)

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 16 | 120 | Summe Anschaffungs-/Herstellungskosten/Einlagewerte | betrag_eur_cent | optional | – |
| 17 | 121 | Summe Buchwerte zu Beginn des Gewinnermittlungszeitraums | betrag_eur_cent | optional | – |
| 18 | 122 | Summe Zugänge | betrag_eur_cent | optional | Hinweis: Vordruck: „+“ |
| 19 | 124 | Summe AfA | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 20 | 125 | Summe Abgänge (zu erfassen in Zeile 38 der Anlage EÜR) | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 21 | 126 | Summe Buchwerte am Ende des Gewinnermittlungszeitraums | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |

## Grundstücke und grundstücksgleiche Rechte – Summe

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 22 | 190 | Summe AfA aller Grundstücke/grundstücksgleichen Rechte (Summe der Zeilen 13 und 19; Übertrag in Zeile 31 der Anlage EÜR) | betrag_eur_cent | optional | berechnet/Übertrag |

## Häusliches Arbeitszimmer – Anteil Grund und Boden

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 23 | 200 | Summe Anschaffungs-/Herstellungskosten/Einlagewerte | betrag_eur_cent | optional | – |
| 24 | 201 | Summe Buchwerte zu Beginn des Gewinnermittlungszeitraums | betrag_eur_cent | optional | – |
| 25 | 202 | Summe Zugänge | betrag_eur_cent | optional | Hinweis: Vordruck: „+“ |
| 26 | 205 | Summe Abgänge (zu erfassen in Zeile 38 der Anlage EÜR) | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 27 | 206 | Summe Buchwerte am Ende des Gewinnermittlungszeitraums | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |

## Häusliches Arbeitszimmer – Gebäudeteil

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 28 | 210 | Summe Anschaffungs-/Herstellungskosten/Einlagewerte | betrag_eur_cent | optional | – |
| 29 | 211 | Summe Buchwerte zu Beginn des Gewinnermittlungszeitraums | betrag_eur_cent | optional | – |
| 30 | 212 | Summe Zugänge | betrag_eur_cent | optional | Hinweis: Vordruck: „+“ |
| 31 | 214 | Summe AfA (zu erfassen in Zeile 65 der Anlage EÜR) | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 32 | 215 | Summe Abgänge (zu erfassen in Zeile 38 der Anlage EÜR) | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 33 | 216 | Summe Buchwerte am Ende des Gewinnermittlungszeitraums | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |

## Immaterielle Wirtschaftsgüter (z. B. erworbene Firmen-, Geschäfts- oder Praxiswerte)

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 34 | 320 | Summe Anschaffungs-/Herstellungskosten/Einlagewerte | betrag_eur_cent | optional | – |
| 35 | 321 | Summe Buchwerte zu Beginn des Gewinnermittlungszeitraums | betrag_eur_cent | optional | – |
| 36 | 322 | Summe Zugänge | betrag_eur_cent | optional | Hinweis: Vordruck: „+“ |
| 37 | 324 | Summe AfA (Übertrag in Zeile 32 der Anlage EÜR) | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 38 | 325 | Summe Abgänge (zu erfassen in Zeile 38 der Anlage EÜR) | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 39 | 326 | Summe Buchwerte am Ende des Gewinnermittlungszeitraums | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |

## Bewegliche Wirtschaftsgüter (ohne geringwertige Wirtschaftsgüter) – Kfz

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 40 | 400 | Summe Anschaffungs-/Herstellungskosten/Einlagewerte | betrag_eur_cent | optional | – |
| 41 | 401 | Summe Buchwerte zu Beginn des Gewinnermittlungszeitraums | betrag_eur_cent | optional | – |
| 42 | 402 | Summe Zugänge | betrag_eur_cent | optional | Hinweis: Vordruck: „+“ |
| 43 | 403 | Summe Sonderabschreibungen nach § 7g Abs. 5 und 6 EStG | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 44 | 404 | Summe AfA | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 45 | 405 | Summe Abgänge (zu erfassen in Zeile 38 der Anlage EÜR) | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 46 | 406 | Summe Buchwerte am Ende des Gewinnermittlungszeitraums | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |
| 47 | 407 | Es ist mindestens ein Elektro- oder extern aufladbares Hybridelektrofahrzeug vorhanden. | auswahl | bedingt | Nur wenn Kfz im Anlagevermögen vorhanden – Hinweis: Neu im Vordruck 2025 laut Pressemeldungen (nicht gegen Vordruck 2024 abgeglichen) – Werte: 1 = Ja; 2 = Nein |

## Bewegliche Wirtschaftsgüter (ohne geringwertige Wirtschaftsgüter) – Büroausstattung

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 48 | 410 | Summe Anschaffungs-/Herstellungskosten/Einlagewerte | betrag_eur_cent | optional | – |
| 49 | 411 | Summe Buchwerte zu Beginn des Gewinnermittlungszeitraums | betrag_eur_cent | optional | – |
| 50 | 412 | Summe Zugänge | betrag_eur_cent | optional | Hinweis: Vordruck: „+“ |
| 51 | 413 | Summe Sonderabschreibungen nach § 7g Abs. 5 und 6 EStG | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 52 | 414 | Summe AfA | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 53 | 415 | Summe Abgänge (zu erfassen in Zeile 38 der Anlage EÜR) | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 54 | 416 | Summe Buchwerte am Ende des Gewinnermittlungszeitraums | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |

## Bewegliche Wirtschaftsgüter (ohne geringwertige Wirtschaftsgüter) – Andere

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 55 | 420 | Summe Anschaffungs-/Herstellungskosten/Einlagewerte | betrag_eur_cent | optional | – |
| 56 | 421 | Summe Buchwerte zu Beginn des Gewinnermittlungszeitraums | betrag_eur_cent | optional | – |
| 57 | 422 | Summe Zugänge | betrag_eur_cent | optional | Hinweis: Vordruck: „+“ |
| 58 | 423 | Summe Sonderabschreibungen nach § 7g Abs. 5 und 6 EStG | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 59 | 424 | Summe AfA | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 60 | 425 | Summe Abgänge (zu erfassen in Zeile 38 der Anlage EÜR) | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 61 | 426 | Summe Buchwerte am Ende des Gewinnermittlungszeitraums | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |

## Bewegliche Wirtschaftsgüter – Summe

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 62 | 480 | Summe Sonderabschreibungen nach § 7g Abs. 5 und 6 EStG aller beweglichen Wirtschaftsgüter (Summe der Zeilen 43, 51 und 58; zu erfassen in Zeile 34 der Anlage EÜR) | betrag_eur_cent | optional | berechnet/Übertrag |
| 63 | 490 | Summe AfA aller beweglichen Wirtschaftsgüter (Summe der Zeilen 44, 52 und 59; Übertrag in Zeile 33 der Anlage EÜR) | betrag_eur_cent | optional | berechnet/Übertrag |

## Sammelposten aus 2025

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 64 | 432 | Bildung | betrag_eur_cent | optional | – |
| 65 | 434 | Auflösungsbetrag | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 66 | 436 | Buchwert am Ende des Gewinnermittlungszeitraums | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |

## Sammelposten aus 2024

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 67 | 440 | Anschaffungs-/Herstellungskosten/Einlagewert | betrag_eur_cent | optional | – |
| 68 | 441 | Buchwert zu Beginn des Gewinnermittlungszeitraums | betrag_eur_cent | optional | – |
| 69 | 444 | Auflösungsbetrag | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 70 | 446 | Buchwert am Ende des Gewinnermittlungszeitraums | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |

## Sammelposten aus 2023

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 71 | 450 | Anschaffungs-/Herstellungskosten/Einlagewert | betrag_eur_cent | optional | – |
| 72 | 451 | Buchwert zu Beginn des Gewinnermittlungszeitraums | betrag_eur_cent | optional | – |
| 73 | 454 | Auflösungsbetrag | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 74 | 456 | Buchwert am Ende des Gewinnermittlungszeitraums | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |

## Sammelposten aus 2022

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 75 | 460 | Anschaffungs-/Herstellungskosten/Einlagewert | betrag_eur_cent | optional | – |
| 76 | 461 | Buchwert zu Beginn des Gewinnermittlungszeitraums | betrag_eur_cent | optional | – |
| 77 | 464 | Auflösungsbetrag | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 78 | 466 | Buchwert am Ende des Gewinnermittlungszeitraums | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |

## Sammelposten aus 2021

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 79 | 470 | Anschaffungs-/Herstellungskosten/Einlagewert | betrag_eur_cent | optional | – |
| 80 | 471 | Buchwert zu Beginn des Gewinnermittlungszeitraums | betrag_eur_cent | optional | – |
| 81 | 474 | Auflösungsbetrag | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |

## Sammelposten – Summe

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 82 | 499 | Summe Auflösungsbeträge (Summe der Zeilen 65, 69, 73, 77, 81; Übertrag in Zeile 37 der Anlage EÜR) | betrag_eur_cent | optional | berechnet/Übertrag |

## Finanzanlagen – Anteile an Unternehmen etc., für deren Erträge das Teileinkünfteverfahren bzw. § 8b KStG gilt

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 83 | 500 | Summe Anschaffungs-/Herstellungskosten/Einlagewerte | betrag_eur_cent | optional | – |
| 84 | 501 | Summe Buchwerte zu Beginn des Gewinnermittlungszeitraums | betrag_eur_cent | optional | – |
| 85 | 502 | Summe Zugänge | betrag_eur_cent | optional | Hinweis: Vordruck: „+“ |
| 86 | 505 | Summe Abgänge (zu erfassen in Zeile 38 der Anlage EÜR) | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 87 | 506 | Summe Buchwerte am Ende des Gewinnermittlungszeitraums | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |

## Finanzanlagen – Andere

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 88 | 510 | Summe Anschaffungs-/Herstellungskosten/Einlagewerte | betrag_eur_cent | optional | – |
| 89 | 511 | Summe Buchwerte zu Beginn des Gewinnermittlungszeitraums | betrag_eur_cent | optional | – |
| 90 | 512 | Summe Zugänge | betrag_eur_cent | optional | Hinweis: Vordruck: „+“ |
| 91 | 515 | Summe Abgänge (zu erfassen in Zeile 38 der Anlage EÜR) | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 92 | 516 | Summe Buchwerte am Ende des Gewinnermittlungszeitraums | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |

## Umlaufvermögen i. S. d. § 4 Abs. 3 Satz 4 EStG (z. B. Wertpapiere, Grund und Boden sowie Gebäude) bzw. § 32b Abs. 2 Satz 1 Nr. 2 Satz 2 Buchstabe c EStG

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 93 | 600 | Summe Anschaffungs-/Herstellungskosten/Einlagewerte | betrag_eur_cent | optional | – |
| 94 | 602 | Summe Zugänge | betrag_eur_cent | optional | Hinweis: Vordruck: „+“ |
| 95 | 605 | Summe Abgänge (zu erfassen in Zeile 27 der Anlage EÜR) | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 96 | 606 | Summe Buchwerte am Ende des Gewinnermittlungszeitraums | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“; Rechenregel für diese Gruppe nicht in der Anleitung ausgeführt (Zeile „Buchwerte zu Beginn“ fehlt im Vordruck) |
