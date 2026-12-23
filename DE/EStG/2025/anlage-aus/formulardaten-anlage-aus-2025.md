# Formulardaten: Anlage AUS – VZ 2025

**Stand:** 2026-12-16
**VZ:** 2025

**Quellen:**

- Anlage AUS 2025 (Vordruckstand Oktober 2025), Formular-Management-System der Bundesfinanzverwaltung, ID 034010_25 – https://www.formulare-bfinv.de/ffw/action/invoke.do?id=034010_25 (Stand: Vordruck 2025 (Stand Oktober 2025), abgerufen 2026-12-16)
- Anleitung zur Anlage AUS 2025 (019_Anleitung_Anlage_AUS_2025.pdf, auf der FMS-Seite 034010_25 verlinkt) – https://www.formulare-bfinv.de/ffw/action/invoke.do?id=034010_25 (Stand: Anleitung 2025, abgerufen 2026-12-16)
- ELSTER-Hilfe: Anlage AUS, Einkommensteuererklärung 2025 – https://www.elster.de/eportal/helpGlobal?themaGlobal=help_est_ufa_10_2025 (Stand: VZ 2025, abgerufen 2026-12-16)

> Zeilen, Kennzahlen und Bezeichnungen sind am amtlichen Druck-PDF der Anlage AUS 2025 (FMS 034010_25, 3 Seiten, Zeilen 1–52) abgeglichen.
> Jeder Ehegatte / Lebenspartner mit ausländischen Einkünften gibt eine eigene Anlage AUS ab. Die Eintragungen in den Zeilen 14 bis 30 sind nur in der ersten Anlage AUS vorzunehmen (Vordruckhinweis).
> Wiederholbare Gruppen: Z. 4–13 je Staat / Spezial-Investmentfonds (3 Spalten je Anlage, Kennzahlen je Spalte 107/127/147 usw.); Z. 31–35, 36–40 und 48–52 je Zeile (5 Zeilen je Anlage). Bei mehr Einträgen weitere Anlage AUS verwenden.
> Kz je Spalte: erste Spalte / zweite Spalte / dritte Spalte bzw. je Zeile; im Feld kennzahl mit „ / “ getrennt.
> Mitwirkungs- und E-Mail-Felder enthält die Anlage AUS nicht.
> ERiC-Pfade: Dokumentation nicht offen, überall null.
> Hinweis zur Ausfüllpraxis im ELSTER-Portal: siehe DE/elster/praxis/ausfuellhinweise-portal.md.


## Kopf

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 1 | – | Name | text | pflicht | – | ja |
| 2 | – | Vorname | text | pflicht | – | ja |
| 3 | – | Steuernummer | steuernummer | bedingt | Falls bereits erteilt | ja |
| 3 | – | lfd. Nr. der Anlage | ganzzahl | pflicht | – | ja |
| 3 | – | Steuerpflichtige Person / Ehemann / Person A | ankreuzfeld | bedingt | Genau eines der Kästchen Person A / Person B ankreuzen – Hinweis: Auswahl der Person, für die diese Anlage AUS abgegeben wird. | ja |
| 3 | – | Ehefrau / Person B | ankreuzfeld | bedingt | Genau eines der Kästchen Person A / Person B ankreuzen | ja |

## Ausländische Einkünfte und Steuern – Einkünfte (Z. 4–11)

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 4 | – | aus dem Staat / Spezial-Investmentfonds | text (wdh.) | pflicht | Hinweis: Je Spalte 1. / 2. / 3. Staat / Spezial-Investmentfonds. | ja |
| 5 | – | Einkunftsquellen – bei mehreren Einkunftsarten: Einzelangaben laut gesonderter Aufstellung – | text (wdh.) | bedingt | Bei mehreren Einkunftsarten Einzelangaben laut gesonderter Aufstellung | ja |
| 6 | – | Enthalten in Anlage(n) und Zeile(n) | text (wdh.) | bedingt | Angabe, in welchen Anlagen/Zeilen die Einkünfte enthalten sind | ja |
| 7 | 107 / 127 / 147 | Einkünfte (einschließlich der gemäß § 3 Nr. 40 und § 3c Abs. 2 EStG steuerfreien Teile sowie Teilfreistellungsbeträge i. S. d. §§ 20, 21 InvStG) | betrag_eur (wdh.) | bedingt | Je Staat/Spezial-Investmentfonds – Hinweis: Kz 107 = 1. Spalte, 127 = 2. Spalte, 147 = 3. Spalte. Überschrift: „(einschließlich der Einkünfte nach § 20 Abs. 2 AStG)“. | ja |
| 8 | 108 / 128 / 148 | In Zeile 7 enthaltene Einkünfte, für die § 3 Nr. 40 und § 3c Abs. 2 EStG Anwendung finden | betrag_eur (wdh.) | bedingt | Falls zutreffend | ja |
| 9 | 115 / 135 / 155 | In Zeile 7 enthaltene zu berücksichtigende Teilfreistellungsbeträge i. S. d. §§ 20, 21 InvStG | betrag_eur (wdh.) | bedingt | Falls zutreffend | ja |
| 10 | 113 / 133 / 153 | In Zeile 7 abgezogene ausländische Steuern nach § 34c Abs. 2 EStG | betrag_eur (wdh.) | bedingt | Falls zutreffend | ja |
| 11 | – | In Zeile 7 abgezogene ausländische Steuern nach § 34c Abs. 3 EStG | betrag_eur (wdh.) | bedingt | Falls zutreffend – Hinweis: Im Vordruck ohne Kennzahl. | ja |

## Anzurechnende ausländische Steuern (Z. 12–13)

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 12 | 109 / 129 / 149 | für alle Einkunftsarten | betrag_eur (wdh.) | bedingt | Falls ausländische Steuern angerechnet werden sollen | ja |
| 13 | – | In Zeile 12 enthaltene fiktive ausländische Steuern nach DBA | betrag_eur (wdh.) | bedingt | Falls fiktive Steuern nach DBA anzurechnen sind – Hinweis: Im Vordruck ohne Kennzahl. | ja |

## Pauschal zu besteuernde Einkünfte i. S. d. § 34c Abs. 5 EStG

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 14 | 800 | In Zeile 7 nicht enthaltene Einkünfte, für die die Pauschalierung beantragt wird | betrag_eur | bedingt | Nur in der ersten Anlage AUS | ja |

## Anrechnung ausländischer Steuer nach § 50d Abs. 7 Satz 2 EStG (in der Anlage N enthalten)

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 15 | 827 | Einkünfte i. S. d. § 50d Abs. 7 EStG | betrag_eur | bedingt | Nur in der ersten Anlage AUS | ja |
| 16 | 828 | Anrechenbare ausländische Steuer nach § 50d Abs. 7 Satz 2 EStG | betrag_eur_cent | bedingt | Nur in der ersten Anlage AUS | ja |

## Anrechnung ausländischer Steuer nach § 50d Abs. 10 Satz 5 EStG (in den Anlagen G, S enthalten)

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 17 | 824 | Inländische Einkünfte i. S. d. § 50d Abs. 10 EStG | betrag_eur | bedingt | Nur in der ersten Anlage AUS | ja |
| 18 | 825 | Anrechenbare ausländische Steuer nach § 50d Abs. 10 Satz 5 EStG | betrag_eur_cent | bedingt | Nur in der ersten Anlage AUS | ja |

## Hinzurechnungsbesteuerung nach den §§ 7 bis 13 AStG (in den Anlagen G, KAP, L, S enthalten)

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 19 | – | Finanzamt | text | bedingt | Nur in der ersten Anlage AUS; bei Hinzurechnungsbetrag laut Feststellung | ja |
| 20 | – | Steuernummer | text | bedingt | Wie Z. 19 – Hinweis: Steuernummer der Feststellung (beim feststellenden Finanzamt). | ja |
| 21 | – | Staat | staat | bedingt | Wie Z. 19 – Hinweis: Staat des Sitzes/der Geschäftsleitung der Zwischengesellschaft (ELSTER-Hilfe 2025). | ja |
| 22 | 801 | Hinzurechnungsbetrag laut Feststellung des Finanzamts (zuzüglich der anzurechnenden Steuern laut Zeile 23, soweit diese den Hinzurechnungsbetrag gemindert haben) | betrag_eur | bedingt | Wie Z. 19 | ja |
| 23 | 802 | Nach § 12 Abs. 1 AStG anzurechnende Steuern laut Feststellung | betrag_eur | bedingt | Wie Z. 19 | ja |
| 24 | 803 | Auf Antrag nach § 12 Abs. 2 AStG anzurechnende Steuern laut Feststellung | betrag_eur | bedingt | Wie Z. 19 | ja |

## Familienstiftungen nach § 15 AStG (laut Feststellung)

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 25 | – | Bezeichnung | text | bedingt | Einkünfte einer ausländischen Familienstiftung, die der tariflichen Einkommensteuer unterliegen (nur in der ersten Anlage AUS) | ja |
| 26 | – | Finanzamt | text | bedingt | Wie Z. 25 | ja |
| 27 | – | Steuernummer | text | bedingt | Wie Z. 25 | ja |
| 28 | 818 | Betrag (in den Anlagen G, KAP [Zeile 54], L, S, V enthalten) | betrag_eur | bedingt | Wie Z. 25 | ja |
| 29 | 819 | Nach § 15 Abs. 5 Satz 1 AStG anzurechnende ausländische Steuern | betrag_eur | bedingt | Wie Z. 25 | ja |
| 30 | 820 | Auf Antrag nach § 15 Abs. 11 Satz 2 AStG anzurechnende ausländische Steuern auf Zuwendungen einer ausländischen Familienstiftung | betrag_eur | bedingt | Wie Z. 25 | ja |

## Nicht nach DBA steuerfreie negative Einkünfte i. S. d. § 2a Abs. 1 EStG zu den Zeilen 4 bis 14 und 19 bis 24

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 31-35 | – | aus dem Staat – 1 – | staat (wdh.) | bedingt | Je Zeile 1 bis 5 (Z. 31 bis 35) bei negativen Einkünften i. S. d. § 2a Abs. 1 EStG | ja |
| 31-35 | – | nach § 2a Abs. 1 Satz 1 Nr. ... EStG – 2 – | ganzzahl (wdh.) | bedingt | Je Zeile 1 bis 5 (Z. 31 bis 35) bei negativen Einkünften i. S. d. § 2a Abs. 1 EStG | ja |
| 31-35 | – | noch nicht verrechnete Verluste 1985 bis 2024 – 3 – | betrag_eur (wdh.) | bedingt | Je Zeile 1 bis 5 (Z. 31 bis 35) bei negativen Einkünften i. S. d. § 2a Abs. 1 EStG | ja |
| 31-35 | – | nicht ausgleichsfähige Verluste / Gewinnminderungen 2025 – 4 – | betrag_eur (wdh.) | bedingt | Je Zeile 1 bis 5 (Z. 31 bis 35) bei negativen Einkünften i. S. d. § 2a Abs. 1 EStG | ja |
| 31-35 | – | enthalten in Anlage und Zeile – 5 – | text (wdh.) | bedingt | Je Zeile 1 bis 5 (Z. 31 bis 35) bei negativen Einkünften i. S. d. § 2a Abs. 1 EStG | ja |
| 31-35 | – | positive Einkünfte 2025 – 6 – | betrag_eur (wdh.) | bedingt | Je Zeile 1 bis 5 (Z. 31 bis 35) bei negativen Einkünften i. S. d. § 2a Abs. 1 EStG | ja |
| 31-35 | – | enthalten in Anlage und Zeile – 7 – | text (wdh.) | bedingt | Je Zeile 1 bis 5 (Z. 31 bis 35) bei negativen Einkünften i. S. d. § 2a Abs. 1 EStG | ja |
| 31-35 | – | Summe der Spalten 3, 4 und 6 – 8 – | betrag_eur (wdh.) (berechnet) | bedingt | Je Zeile 1 bis 5 (Z. 31 bis 35) bei negativen Einkünften i. S. d. § 2a Abs. 1 EStG – Hinweis: Summe, vom Programm zu bilden; im Vordruck ohne Kz. | ja |

## Nach DBA steuerfreie Einkünfte, die dem Progressionsvorbehalt unterliegen – Einkünfte i. S. d. § 32b EStG

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 36-40 | – | aus dem Staat | staat (wdh.) | bedingt | Je Zeile 1 bis 5 (Z. 36 bis 40); ohne steuerfreien Arbeitslohn laut Anlage N Zeile 21 und / oder 23 sowie ohne Einkünfte laut Zeile 45 | ja |
| 36-40 | – | aus der Einkunftsquelle | text (wdh.) | bedingt | Wie Staat | ja |
| 36-40 | – | Einkunftsart | text (wdh.) | bedingt | Wie Staat | ja |
| 36-40 | 810 / 811 / 812 / 813 / 814 | Einkünfte (EUR) | betrag_eur (wdh.) | bedingt | Wie Staat – Hinweis: Kz je Zeile: Z. 36 = 810, Z. 37 = 811, Z. 38 = 812, Z. 39 = 813, Z. 40 = 814. Hinweis im Vordruck: Unter bestimmten Voraussetzungen erfolgt eine Mitteilung über die Höhe der in Deutschland steuerfreien Einkünfte an den anderen Staat; Einwendungen bitte als Anlage beifügen. | ja |

## Nach DBA steuerfreie Einkünfte – weitere Angaben zum Progressionsvorbehalt

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 41 | 817 | Summe der ausländischen Kapitalerträge, die im Inland dem gesonderten Steuertarif nach § 32d Abs. 1 EStG unterlägen | betrag_eur | bedingt | Falls zutreffend | ja |
| 42 | 815 | In den Einkünften i. S. d. § 32b EStG laut den Zeilen 36 bis 40 enthaltene Gewinne aus gewerblichen Betriebsstätten, für die die Hinzurechnung nach § 2a Abs. 3 Satz 3 und Abs. 4 i. V. m. § 52 Abs. 2 Satz 3 und 4 EStG, § 2 Abs. 1 Satz 3 und Abs. 2 AuslInvG vorzunehmen ist | betrag_eur | bedingt | Falls zutreffend | ja |
| 43 | 816 | außerordentliche Einkünfte i. S. d. §§ 34, 34b EStG, soweit nicht in Zeile 42 enthalten | betrag_eur | bedingt | Falls zutreffend | ja |
| 44 | – | Bei den in den Zeilen 36 bis 40 erklärten Einkünften handelt es sich in Zeile … um ein Steuerstundungsmodell i. S. d. § 15b EStG. | text | bedingt | Falls zutreffend (Zeilennummer(n) eintragen) – Hinweis: Im Vordruck ein kleines Eingabefeld für die Zeilennummer; Datentyp aus dem Seitenbild abgeleitet, Auslassung „…“ im Wortlaut ergänzt. | nein |

## Einkünfte i. S. d. § 32b EStG i. V. m. privaten Veräußerungsgeschäften nach § 23 EStG

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 45 | – | aus dem Staat | staat | bedingt | Falls zutreffend | ja |
| 45 | – | aus der Einkunftsquelle | text | bedingt | Wie Staat | ja |
| 45 | 826 | Einkünfte (EUR) | betrag_eur | bedingt | Wie Staat | ja |
| 46 | – | Es wurden verbleibende negative Einkünfte nach § 10d EStG zum 31.12.2024 festgestellt. | ankreuzfeld | optional | Hinweis: Im Vordruck ohne Kz. | ja |
| 47 | – | Ich beantrage von einem Verlustrücktrag nach § 10d EStG in das Jahr 2024 abzusehen. | ankreuzfeld | optional | Hinweis: Im Vordruck ohne Kz („1 = Ja“). | ja |

## Nach DBA steuerfreie negative Einkünfte i. S. d. § 2a Abs. 1 EStG

| Zeile | Kz | Bezeichnung | Datentyp | Pflicht | Bedingung | verifiziert |
|---|---|---|---|---|---|---|
| 48-52 | – | aus dem Staat – 1 – | staat (wdh.) | bedingt | Je Zeile 1 bis 5 (Z. 48 bis 52) bei nach DBA steuerfreien negativen Einkünften i. S. d. § 2a Abs. 1 EStG | ja |
| 48-52 | – | nach § 2a Abs. 1 Satz 1 Nr. ... EStG – 2 – | ganzzahl (wdh.) | bedingt | Je Zeile 1 bis 5 (Z. 48 bis 52) bei nach DBA steuerfreien negativen Einkünften i. S. d. § 2a Abs. 1 EStG | ja |
| 48-52 | – | noch nicht verrechnete Verluste 1985 bis 2024 – 3 – | betrag_eur (wdh.) | bedingt | Je Zeile 1 bis 5 (Z. 48 bis 52) bei nach DBA steuerfreien negativen Einkünften i. S. d. § 2a Abs. 1 EStG | ja |
| 48-52 | – | nicht ausgleichsfähige Verluste / Gewinnminderungen 2025 – 4 – | betrag_eur (wdh.) | bedingt | Je Zeile 1 bis 5 (Z. 48 bis 52) bei nach DBA steuerfreien negativen Einkünften i. S. d. § 2a Abs. 1 EStG | ja |
| 48-52 | – | positive Einkünfte 2025 – 5 – | betrag_eur (wdh.) | bedingt | Je Zeile 1 bis 5 (Z. 48 bis 52) bei nach DBA steuerfreien negativen Einkünften i. S. d. § 2a Abs. 1 EStG | ja |
| 48-52 | – | Summe der Spalten 3 bis 5 – 6 – | betrag_eur (wdh.) (berechnet) | bedingt | Je Zeile 1 bis 5 (Z. 48 bis 52) bei nach DBA steuerfreien negativen Einkünften i. S. d. § 2a Abs. 1 EStG – Hinweis: Summe, vom Programm zu bilden; im Vordruck ohne Kz. | ja |
| 48-52 | – | positive Summe laut Spalte 6 enthalten in Zeile – 7 – | text (wdh.) | bedingt | Je Zeile 1 bis 5 (Z. 48 bis 52) bei nach DBA steuerfreien negativen Einkünften i. S. d. § 2a Abs. 1 EStG | ja |
