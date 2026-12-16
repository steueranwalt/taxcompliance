# Feldkatalog Anlage EÜR 2025 (Formulardaten)

**Stand:** 2026-12-16
**VZ:** 2025
**Quelle:** BMF-Schreiben vom 29.08.2025 mit Vordruck und Anleitung 2025 (Vordruckstand August 2025), siehe [README.md](README.md). Maschinenlesbar: [feldkatalog-anlage-euer-2025.json](feldkatalog-anlage-euer-2025.json).

Zeilennummern und Kennzahlen gelten nur für VZ 2025. „Pflicht“ ist die Einordnung der Kanzlei (der amtliche Vordruck verlangt, nicht betroffene Zeilen leer zu lassen). Felder ohne Kz: „–“. ERiC-Pfade: nicht öffentlich belegt (im JSON `null`).


## Kopf und Kalenderjahr 2025

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 1 | – | Name des Steuerpflichtigen bzw. der Gesellschaft/Gemeinschaft/Körperschaft | text | pflicht | – |
| 2 | – | Vorname | text | bedingt | Nur bei natürlichen Personen |
| 3 | – | (Betriebs-)Steuernummer | steuernummer | pflicht | Hinweis: Nur Ziffernanzahl im Formular-Schema angenommen (10–13); Boxenzahl am Vordruck nicht ausgewertet |
| 4 | 131 | davon abweichender Beginn | datum | bedingt | Nur wenn das Wirtschaftsjahr vom Kalenderjahr abweicht; für Land- und Forstwirtschaft stets – Hinweis: Vordruck: TT.MM., Jahr 2025 vorgedruckt |
| 4 | 132 | davon abweichendes Ende | datum | bedingt | Nur wenn das Wirtschaftsjahr vom Kalenderjahr abweicht; für Land- und Forstwirtschaft stets – Hinweis: Vordruck: TT.MM.JJJJ |

## Allgemeine Angaben zum Betrieb

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 5 | 101 | Wirtschafts-Identifikationsnummer | text | bedingt | Nur wenn vergeben – Hinweis: Vordruck: vorgedrucktes „DE“, Bindestrich, Ziffernfelder; Stellenzahl nicht belegt |
| 6 | 100 | Art des Betriebs | text | pflicht | Hinweis: Anleitung: Art des Betriebs bzw. der Tätigkeit (Schwerpunkt) |
| 7 | – | Rechtsform des Betriebs | text | pflicht | Hinweis: Anleitung: z. B. Einzelgewerbetreibende(r) oder Angehörige(r) der freien Berufe; im Vordruck ohne Kz |
| 8 | 103 | Einkunftsart | auswahl | pflicht | Werte: 1 = Land- und Forstwirtschaft; 2 = Gewerbebetrieb; 3 = Selbständige Arbeit |
| 9 | 104 | Betriebsinhaber | auswahl | pflicht | Hinweis: Anleitung: grundsätzlich Wert 1; anderer Wert nur bei zusammenveranlagten Ehegatten/Lebenspartnern mit derselben Steuernummer wie die ESt-Erklärung – Werte: 1 = Steuerpflichtige Person/Ehemann/Person A (Ehegatte A/Lebenspartner[in] A)/Gesellschaft/Körperschaft; 2 = Ehefrau/Person B (Ehegatte B/Lebenspartner[in] B); 3 = Beide Ehegatten/Lebenspartner[innen] |
| 10 | 111 | Wurde im Kalenderjahr/Wirtschaftsjahr der Betrieb beendet? | auswahl | bedingt | Nur wenn der Betrieb beendet wurde – Werte: 1 = Veräußert oder Aufgabe (Bitte Zeile 89 beachten); 2 = Unentgeltliche Übertragung |
| 11 | 120 | Wurden im Kalenderjahr/Wirtschaftsjahr Grundstücke/grundstücksgleiche Rechte entnommen oder veräußert? | auswahl | pflicht | Hinweis: Anleitung: zwingend anzugeben – Werte: 1 = Ja; 2 = Nein |

## 1. Betriebseinnahmen

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 12 | 111 | Betriebseinnahmen als umsatzsteuerlicher Kleinunternehmer (nach § 19 Abs. 1 UStG) ohne Beträge laut Zeilen 18 bis 22 | betrag_eur_cent | bedingt | Nur Kleinunternehmer (§ 19 UStG) |
| 13 | 119 | davon nicht steuerbare Umsätze sowie Umsätze nach § 19 Abs. 2 Satz 1 Nr. 1 und 2 sowie Satz 2 UStG | betrag_eur_cent | bedingt | Nur Kleinunternehmer; nachrichtlich (Teilbetrag aus Zeile 12) |
| 14 | 104 | Betriebseinnahmen als Land- und Forstwirt, soweit die Durchschnittssatzbesteuerung nach § 24 UStG angewandt wird | betrag_eur_cent | bedingt | Nur Land- und Forstwirte mit Durchschnittssatzbesteuerung (§ 24 UStG); Bruttowerte |
| 15 | 112 | Umsatzsteuerpflichtige Betriebseinnahmen (ohne solche zum ermäßigten Steuersatz von 0 %) | betrag_eur_cent | optional | Hinweis: Netto (ohne Umsatzsteuer) |
| 16 | 103 | Betriebseinnahmen, die umsatzsteuerfrei (§ 4 UStG) oder nicht umsatzsteuerbar sind oder nach § 12 Abs. 3 UStG dem ermäßigten Steuersatz von 0 % unterliegen oder für die der Leistungsempfänger die Umsatzsteuer nach § 13b UStG schuldet | betrag_eur_cent | optional | – |
| 17 | 140 | Vereinnahmte Umsatzsteuer sowie Umsatzsteuer auf unentgeltliche Wertabgaben | betrag_eur_cent | optional | – |
| 18 | 141 | Vom Finanzamt erstattete und ggf. verrechnete Umsatzsteuer (Die Regelung zum 10-Tageszeitraum - § 11 Abs. 1 Satz 2 EStG - ist zu beachten.) | betrag_eur_cent | optional | – |
| 19 | 102 | Veräußerung oder Entnahme von Anlagevermögen | betrag_eur_cent | optional | Hinweis: Erlös ohne Umsatzsteuer; pauschalierende Land- und Forstwirte Brutto |
| 20 | 106 | Private Kfz-Nutzung | betrag_eur_cent | optional | – |
| 21 | 108 | Sonstige Sach-, Nutzungs- und Leistungsentnahmen | betrag_eur_cent | optional | – |
| 22 | – | Auflösung von Rücklagen und/oder Ausgleichsposten (Übertrag aus Zeile 105) | betrag_eur_cent | optional | berechnet/Übertrag |
| 23 | 159 | Summe Betriebseinnahmen (Übertrag in Zeile 76) | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |

## 2. Betriebsausgaben

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 24 | 195 | Betriebsausgabenpauschale für bestimmte Berufsgruppen | betrag_eur_cent | bedingt | Nur bestimmte Berufsgruppen (z. B. Schriftsteller, Kindertagespflege); weiter mit Zeile 75 |
| 25 | – | Sachlicher Bebauungskostenrichtbetrag und Ausbaukostenrichtbeträge für Weinbaubetriebe (Übertrag aus Zeile 13 der Anlage LuF) | betrag_eur_cent | bedingt | Nur Weinbaubetriebe (Übertrag aus Anlage LuF) |
| 26 | – | Betriebsausgabenpauschale für Forstwirte (Übertrag aus Zeile 17 der Anlage LuF) | betrag_eur_cent | bedingt | Nur Forstbetriebe (Übertrag aus Anlage LuF) |
| 27 | 100 | Waren, Rohstoffe und Hilfsstoffe einschließlich der Nebenkosten | betrag_eur_cent | optional | – |
| 28 | – | Übertrag (Summe Zeilen 24 bis 27) | betrag_eur_cent | optional | berechnet/Übertrag |
| 29 | 110 | Bezogene Fremdleistungen | betrag_eur_cent | optional | – |
| 30 | 120 | Ausgaben für eigenes Personal (z. B. Gehälter, Löhne und Versicherungsbeiträge) | betrag_eur_cent | optional | – |

## 2. Betriebsausgaben – Absetzung für Abnutzung (AfA)

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 31 | 136 | AfA auf Grundstücke/grundstücksgleiche Rechte (Übertrag aus Zeile 22 der Anlage AVEÜR) | betrag_eur_cent | optional | Hinweis: Übertrag aus Anlage AVEÜR |
| 32 | 131 | AfA auf immaterielle Wirtschaftsgüter (Übertrag aus Zeile 37 der Anlage AVEÜR) | betrag_eur_cent | optional | Hinweis: Übertrag aus Anlage AVEÜR |
| 33 | 130 | AfA auf bewegliche Wirtschaftsgüter (Übertrag aus Zeile 63 der Anlage AVEÜR) | betrag_eur_cent | optional | Hinweis: Übertrag aus Anlage AVEÜR |
| 34 | 134 | Sonderabschreibungen nach § 7b EStG und § 7g Abs. 5 und 6 EStG (Übertrag der Summe der Zeilen 12 und 62 der Anlage AVEÜR) | betrag_eur_cent | optional | Hinweis: Übertrag aus Anlage AVEÜR |
| 35 | 138 | Herabsetzungsbeträge nach § 7g Abs. 2 Satz 3 EStG (Erläuterungen auf gesondertem Blatt) | betrag_eur_cent | optional | – |
| 36 | 132 | Aufwendungen für geringwertige Wirtschaftsgüter nach § 6 Abs. 2 EStG | betrag_eur_cent | optional | – |
| 37 | 137 | Auflösung Sammelposten nach § 6 Abs. 2a EStG (Übertrag aus Zeile 82 der Anlage AVEÜR) | betrag_eur_cent | optional | Hinweis: Übertrag aus Anlage AVEÜR |
| 38 | 135 | Restbuchwerte der ausgeschiedenen Anlagegüter (Übertrag der Summe der Beträge aus Zeilen 7, 14, 20, 26, 32, 38, 45, 53, 60, 86, 91 der Anlage AVEÜR) | betrag_eur_cent | optional | Hinweis: Übertrag aus Anlage AVEÜR |

## 2. Betriebsausgaben – Raumkosten und sonstige Grundstücksaufwendungen (ohne häusliches Arbeitszimmer)

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 39 | 150 | Miete/Pacht für Geschäftsräume und betrieblich genutzte Grundstücke | betrag_eur_cent | optional | – |
| 40 | 152 | Aufwendungen für doppelte Haushaltsführung (z. B. Miete) | betrag_eur_cent | optional | – |
| 41 | 151 | Sonstige Aufwendungen für betrieblich genutzte Grundstücke (ohne Schuldzinsen und AfA) | betrag_eur_cent | optional | – |
| 42 | 153 | in Zeile 41 enthaltene Erhaltungsaufwendungen | betrag_eur_cent | bedingt | Nur soweit in Zeile 41 enthalten (nachrichtlich) |

## 2. Betriebsausgaben – Sonstige unbeschränkt abziehbare Betriebsausgaben

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 43 | 280 | Aufwendungen für Telekommunikation (z. B. Telefon, Internet) | betrag_eur_cent | optional | – |
| 44 | 221 | Übernachtungs- und Reisenebenkosten bei Geschäftsreisen des Steuerpflichtigen | betrag_eur_cent | optional | – |
| 45 | 281 | Fortbildungskosten (ohne Reisekosten) | betrag_eur_cent | optional | – |
| 46 | 194 | Kosten für Rechts- und Steuerberatung, Buchführung | betrag_eur_cent | optional | – |
| 47 | 222 | Miete/Leasing für bewegliche Wirtschaftsgüter (ohne Kfz) | betrag_eur_cent | optional | – |
| 48 | 225 | Erhaltungsaufwendungen (z. B. Instandhaltung, Wartung, Reparatur; ohne solche für Gebäude und Kfz) | betrag_eur_cent | optional | – |
| 49 | 223 | Beiträge, Gebühren, Abgaben und Versicherungen (ohne solche für Gebäude und Kfz) | betrag_eur_cent | optional | – |
| 50 | 228 | Laufende EDV-Kosten (z. B. Beratung, Wartung, Reparatur) | betrag_eur_cent | optional | – |
| 51 | 229 | Arbeitsmittel (z. B. Bürobedarf, Porto, Fachliteratur) | betrag_eur_cent | optional | – |
| 52 | 226 | Kosten für Abfallbeseitigung und Entsorgung | betrag_eur_cent | optional | – |
| 53 | 227 | Kosten für Verpackung und Transport | betrag_eur_cent | optional | – |
| 54 | 224 | Werbekosten (z. B. Inserate, Werbespots, Plakate) | betrag_eur_cent | optional | – |
| 55 | 232 | Schuldzinsen zur Finanzierung von Anschaffungs- und Herstellungskosten von Wirtschaftsgütern des Anlagevermögens (ohne häusliches Arbeitszimmer) | betrag_eur_cent | optional | – |
| 56 | 234 | Übrige Schuldzinsen | betrag_eur_cent | optional | Hinweis: Bei Überschreiten von 2.050 EUR: Anlage SZ (Einzelunternehmen) |
| 57 | 185 | Gezahlte und nach § 15 UStG abziehbare Vorsteuerbeträge | betrag_eur_cent | optional | – |
| 58 | 186 | An das Finanzamt gezahlte und ggf. verrechnete Umsatzsteuer (Die Regelung zum 10-Tageszeitraum - § 11 Abs. 2 Satz 2 EStG - ist zu beachten.) | betrag_eur_cent | optional | – |
| 59 | – | Rücklagen, stille Reserven und/oder Ausgleichsposten (Übertrag aus Zeile 102) | betrag_eur_cent | optional | berechnet/Übertrag |
| 60 | 183 | Übrige unbeschränkt abziehbare Betriebsausgaben (auch zurückgezahlte Hilfen/Zuschüsse aufgrund der Corona-Pandemie) | betrag_eur_cent | optional | – |
| 61 | – | Übertrag (Summe Zeilen 24 bis 27 und Zeilen 29 bis 60) | betrag_eur_cent | optional | berechnet/Übertrag |

## 2. Betriebsausgaben – Beschränkt abziehbare Betriebsausgaben

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 62 | 164 | Geschenke – nicht abziehbar | betrag_eur_cent | optional | – |
| 62 | 174 | Geschenke – abziehbar | betrag_eur_cent | optional | – |
| 63 | 165 | Bewirtungsaufwendungen – nicht abziehbar | betrag_eur_cent | optional | – |
| 63 | 175 | Bewirtungsaufwendungen – abziehbar | betrag_eur_cent | optional | – |
| 64 | 171 | Verpflegungsmehraufwendungen | betrag_eur_cent | optional | Hinweis: Nur Spalte „abziehbar“ |
| 65 | 162 | Aufwendungen für ein häusliches Arbeitszimmer (siehe Anleitung) – nicht abziehbar | betrag_eur_cent | optional | – |
| 65 | 172 | Aufwendungen für ein häusliches Arbeitszimmer (siehe Anleitung) – abziehbar | betrag_eur_cent | optional | – |
| 66 | 163 | Tagespauschale für die Tätigkeit in der häuslichen Wohnung (siehe Anleitung) | betrag_eur_cent | optional | Hinweis: Nur Spalte „abziehbar“ |
| 67 | 168 | Sonstige beschränkt abziehbare Betriebsausgaben – nicht abziehbar | betrag_eur_cent | optional | – |
| 67 | 177 | Sonstige beschränkt abziehbare Betriebsausgaben – abziehbar | betrag_eur_cent | optional | – |

## 2. Betriebsausgaben – Kfz-Kosten und andere Fahrtkosten

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 68 | 144 | Leasingkosten | betrag_eur_cent | optional | – |
| 69 | 145 | Steuern, Versicherungen und Maut | betrag_eur_cent | optional | – |
| 70 | 146 | Sonstige tatsächliche Fahrtkosten ohne AfA und Zinsen (z. B. Reparaturen, Wartungen, Treibstoff, Kosten für Flugstrecken, Kosten für öffentliche Verkehrsmittel) | betrag_eur_cent | optional | – |
| 71 | 147 | Fahrtkosten für nicht zum Betriebsvermögen gehörende Fahrzeuge (Nutzungseinlage) | betrag_eur_cent | optional | – |
| 72 | 142 | Fahrtkosten für Wege zwischen Wohnung und erster Betriebsstätte; Familienheimfahrten (pauschaliert oder tatsächlich) | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ (wird abgezogen) |
| 73 | 176 | Mindestens abziehbare Fahrtkosten für Wege zwischen Wohnung und erster Betriebsstätte (Entfernungspauschale); Familienheimfahrten | betrag_eur_cent | optional | Hinweis: Vordruck: „+“ |
| 74 | 139 | Nicht abziehbare Beträge (Beispiele siehe Anleitung) | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 75 | 199 | Summe Betriebsausgaben (Übertrag in Zeile 77) | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |

## 3. Ermittlung des Gewinns (nicht für Körperschaften)

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 76 | – | Summe der Betriebseinnahmen (Übertrag aus Zeile 23) | betrag_eur_cent | optional | berechnet/Übertrag |
| 77 | – | abzüglich Summe der Betriebsausgaben (Übertrag aus Zeile 75) | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „−“ |
| 78 | 240 | abzüglich steuerfreier Einnahmen nach § 3 Nr. 26, 26a, 26b EStG | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 79 | 241 | abzüglich steuerfreier Einnahmen nach § 3 EStG (ohne Nr. 26, 26a, 26b und Teileinkünfteverfahren) | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 80 | 242 | abzüglich steuerfreier Einnahmen nach § 3a EStG | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 81 | 243 | zuzüglich nicht abziehbarer Betriebsausgaben im Zusammenhang mit steuerfreien Einnahmen nach § 3 Nr. 26, 26a, 26b EStG | betrag_eur_cent | optional | Hinweis: Vordruck: „+“ |
| 82 | 244 | zuzüglich nicht abziehbarer Betriebsausgaben nach § 3c Abs. 1 EStG | betrag_eur_cent | optional | Hinweis: Vordruck: „+“ |
| 83 | 245 | zuzüglich nicht abziehbarer Betriebsausgaben nach § 3c Abs. 4 EStG | betrag_eur_cent | optional | Hinweis: Vordruck: „+“ |
| 84 | 180 | zuzüglich Hinzurechnung der Investitionsabzugsbeträge nach § 7g Abs. 2 Satz 1 EStG aus 2022 (Erläuterungen auf gesondertem Blatt) | betrag_eur_cent | optional | Hinweis: Vordruck: „+“ |
| 85 | 181 | zuzüglich Hinzurechnung der Investitionsabzugsbeträge nach § 7g Abs. 2 Satz 1 EStG aus 2023 (Erläuterungen auf gesondertem Blatt) | betrag_eur_cent | optional | Hinweis: Vordruck: „+“ |
| 86 | 182 | zuzüglich Hinzurechnung der Investitionsabzugsbeträge nach § 7g Abs. 2 Satz 1 EStG aus 2024 (Erläuterungen auf gesondertem Blatt) | betrag_eur_cent | optional | Hinweis: Vordruck: „+“ |
| 87 | 123 | zuzüglich Gewinnzuschlag nach § 6c i. V. m. § 6b Abs. 7 und 10 EStG | betrag_eur_cent | optional | Hinweis: Vordruck: „+“ |
| 88 | 187 | abzüglich Investitionsabzugsbeträge nach § 7g Abs. 1 EStG | betrag_eur_cent | optional | Hinweis: Vordruck: „−“ |
| 89 | 250 | Hinzurechnungen und Abrechnungen bei Wechsel der Gewinnermittlungsart (Erläuterungen auf gesondertem Blatt) | betrag_eur_cent | optional | Hinweis: Vordruck: „+/−“ |
| 90 | – | Übertrag (Summe/Differenz Zeilen 76 bis 89) | betrag_eur_cent | optional | berechnet/Übertrag |
| 91 | 255 | Ergebnisanteile aus Beteiligungen an Personengesellschaften (auch Kostenträgergemeinschaften) | betrag_eur_cent | optional | Hinweis: Vordruck: „+/−“ |
| 92 | 290 | Korrigierter Gewinn/Verlust | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |
| 93 | 263 | Bereits berücksichtigte Beträge, für die Steuerbefreiungen nach InvStG gelten (ohne Beträge lt. Zeile 94; Erläuterungen auf gesondertem Blatt) – Gesamtbetrag | betrag_eur_cent | optional | – |
| 93 | 264 | Bereits berücksichtigte Beträge, für die Steuerbefreiungen nach InvStG gelten (ohne Beträge lt. Zeile 94; Erläuterungen auf gesondertem Blatt) – Korrekturbetrag | betrag_eur_cent | optional | Hinweis: Vordruck: „+/−“ |
| 94 | 261 | Bereits berücksichtigte Beträge, für die das Teileinkünfteverfahren bzw. § 8b KStG gilt – Gesamtbetrag | betrag_eur_cent | optional | – |
| 94 | 262 | Bereits berücksichtigte Beträge, für die das Teileinkünfteverfahren bzw. § 8b KStG gilt – Korrekturbetrag | betrag_eur_cent | optional | Hinweis: Vordruck: „+/−“ |
| 95 | 293 | Steuerpflichtiger Gewinn/Verlust vor Anwendung des § 4 Abs. 4a EStG | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |
| 96 | 271 | Hinzurechnungsbetrag nach § 4 Abs. 4a EStG | betrag_eur_cent | optional | Hinweis: Vordruck: „+“; Übertrag aus Zeile 30 der Anlage SZ |
| 97 | 219 | Steuerpflichtiger Gewinn/Verlust | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |
| 98 | – | Anzusetzender steuerpflichtiger Gewinn/Verlust nach Anwendung des § 4 Abs. 4a EStG ohne Berücksichtigung des InvStG, des Teileinkünfteverfahrens bzw. § 8b KStG (Betrag lt. Zeile 92 zuzüglich Betrag lt. Zeile 96) | betrag_eur_cent | bedingt | Nur bei Personengesellschaften/gesonderten Feststellungen (zu erfassen auf Anlage FE-L, FE-G, FE-S bzw. FG-L, FG-G, FG-S) – berechnet/Übertrag |

## 4. Ergänzende Angaben – Rücklagen, stille Reserven und Ausgleichsposten

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 99 | 187 | Bildung/Übertragung: Rücklagen nach § 6c i. V. m. § 6b EStG, R 6.6 EStR | betrag_eur_cent | optional | – |
| 100 | 170 | Bildung/Übertragung: Übertragung von stillen Reserven nach § 6c i. V. m. § 6b EStG, R 6.6 EStR | betrag_eur_cent | optional | – |
| 101 | 191 | Bildung/Übertragung: Ausgleichsposten nach § 4g EStG | betrag_eur_cent | optional | – |
| 102 | 190 | Bildung/Übertragung: Gesamtsumme (Übertrag in Zeile 59) | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |
| 103 | 120 | Auflösung: Rücklagen nach § 6c i. V. m. § 6b EStG, R 6.6 EStR | betrag_eur_cent | optional | – |
| 104 | 125 | Auflösung: Ausgleichsposten nach § 4g EStG | betrag_eur_cent | optional | – |
| 105 | 124 | Auflösung: Gesamtsumme (Übertrag in Zeile 22) | betrag_eur_cent | optional | berechnet/Übertrag – Hinweis: Vordruck: „=“ |

## 5. Zusätzliche Angaben bei Einzelunternehmen – Entnahmen und Einlagen i. S. d. § 4 Abs. 4a EStG

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung |
|---|---|---|---|---|---|
| 106 | 122 | Entnahmen einschließlich Sach-, Leistungs- und Nutzungsentnahmen | betrag_eur_cent | bedingt | Nur Einzelunternehmen |
| 107 | 123 | Einlagen einschließlich Sach-, Leistungs- und Nutzungseinlagen | betrag_eur_cent | bedingt | Nur Einzelunternehmen |
