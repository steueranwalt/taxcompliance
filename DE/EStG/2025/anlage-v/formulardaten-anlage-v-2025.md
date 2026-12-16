# Feldkatalog Anlage V 2025

**Stand:** 2026-12-16
**VZ:** 2025

Quelle: amtlicher Vordruck Anlage V 2025 (BMF, «September 2025»), Zeilen 1–89; siehe [README](README.md). Zeilennummern gelten nur für VZ 2025. Beträge in EUR = ganze Euro. Kz «–» = Feld ohne Kennzahl. Summenzeilen sind «berechnet». Kanzlei-Metadatum `zuordnung` ist kein Vordruckfeld (siehe README).

Maschinenlesbar: `feldkatalog-anlage-v-2025.json` (gleiche Felder).

## Kopf

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 1 | – | Name | text | pflicht |  | `z01_name` |
| 2 | – | Vorname | text | pflicht |  | `z02_vorname` |
| 3 | – | Steuernummer | steuernummer | pflicht |  | `z03_steuernummer` |
| 3 | – | lfd. Nr. der Anlage | ganzzahl | bedingt | bei mehreren Anlagen V (je Objekt eine Anlage) | `z03_lfd_nr_anlage` |

## Allgemeine Angaben

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 4 | – | Straße, Hausnummer (Lage des Grundstücks / der Eigentumswohnung) | text | pflicht |  | `z04_strasse_hausnummer` |
| 5 | – | Postleitzahl | plz | pflicht |  | `z05_plz` |
| 5 | – | Ort | text | pflicht |  | `z05_ort` |
| 6 | 00 | Aktenzeichen laut Grundsteuermessbescheid (ohne Sonderzeichen) – bisher Einheitswert-Aktenzeichen – | text | pflicht | Hinweis: Anleitung: «stets» anzugeben | `z06_kz00_aktenzeichen_grundsteuermessbescheid` |
| 7 | – | Notar- / Kaufvertrag vom | datum | bedingt | bei Anschaffung des Objekts | `z07_notar_kaufvertrag_vom` |
| 7 | – | Eigentumsübergang am | datum | bedingt | bei Anschaffung des Objekts | `z07_eigentumsuebergang_am` |
| 7 | – | Bauantrag / Bauanzeige / Baubeginnsanzeige vom | datum | bedingt | nur bei degressiver AfA (§ 7 Abs. 5/5a EStG) oder Sonderabschreibung nach § 7b EStG | `z07_bauantrag_bauanzeige_baubeginnsanzeige_vom` |
| 7 | – | Fertig gestellt am | datum | bedingt | bei Herstellung des Objekts | `z07_fertig_gestellt_am` |
| 8 | 53 | Veräußert / Übertragen am | datum | bedingt | wenn das Objekt im Jahr veräußert/übertragen wurde Hinweis: Kz 53 steht im Vordruck am Zeilenanfang; Zuordnung zum zweiten Feld der Zeile nicht belegt | `z08_kz53_veraeussert_uebertragen_am` |
| 8 | – | Eigentumsübergang bei Veräußerung / Übertragung am | datum | bedingt | wenn das Objekt im Jahr veräußert/übertragen wurde | `z08_eigentumsuebergang_veraeusserung_am` |
| 9 | – | Wirtschafts-Identifikationsnummer | text | bedingt | wenn vom BZSt für die Vermietung/Verpachtung eine W-IdNr mitgeteilt wurde Hinweis: Format laut Anleitung: 'DE' + 9 Ziffern, Bindestrich, 5-stelliges Unterscheidungsmerkmal | `z09_wirtschafts_identifikationsnummer` |
| 10 | 61 | Das in Zeile 4 bezeichnete Objekt wird ganz oder teilweise als Ferienwohnung genutzt | ja_nein | bedingt | Angabe zur Nutzungsart; bei Ja zusätzlich Anlage V-FeWo | `z10_kz61_kz61_ferienwohnung_genutzt` |
| 10 | 63 | Das in Zeile 4 bezeichnete Objekt wird ganz oder teilweise kurzfristig vermietet | ja_nein | bedingt | Angabe zur Nutzungsart; bei Ja zusätzlich Anlage V-FeWo | `z10_kz63_kz63_kurzfristig_vermietet` |
| 10 | 62 | Das in Zeile 4 bezeichnete Objekt wird ganz oder teilweise an Angehörige zu Wohnzwecken vermietet | ja_nein | bedingt | Angabe zur Nutzungsart | `z10_kz62_kz62_angehoerige_wohnzwecke` |
| 11 | 54 | Gesamtwohnfläche (in m²) | dezimal | bedingt | bei Vermietung von Wohnraum Hinweis: Zahlenformat (ganzzahlig/Dezimal) im Vordruck nicht belegt | `z11_kz54_gesamtwohnflaeche_m2` |
| 12 | 55 | in Zeile 11 enthaltener eigengenutzter / unentgeltlich an Dritte überlassener Wohnraum (in m²) | dezimal | bedingt | wenn Teile des Wohnraums selbst genutzt/unentgeltlich überlassen werden | `z12_kz55_eigengenutzter_unentgeltlich_ueberlassener_wohnraum_m2` |
| 12 | 56 | in Zeile 11 enthaltener als Ferienwohnung genutzter Wohnraum (in m²) | dezimal | bedingt | wenn Teile des Wohnraums als Ferienwohnung genutzt werden | `z12_kz56_ferienwohnung_wohnraum_m2` |

## Einnahmen: Mieteinnahmen für Wohnungen

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 13 | – | Bezeichnung der Wohneinheit (z. B. Stockwerk, Nummer der Wohnung) | text | bedingt | bei Mieteinnahmen für Wohnungen | `z13_wohneinheit_bezeichnung` |
| 13 | – | Wohnfläche (in m²) | dezimal | bedingt | bei Mieteinnahmen für Wohnungen | `z13_wohneinheit_wohnflaeche_m2` |
| 13 | – | Mieteinnahmen für Wohnungen (ohne Umlagen / ohne Umsatzsteuer), EUR | betrag_eur | bedingt | bei Mieteinnahmen für Wohnungen | `z13_mieteinnahmen_wohnung` |
| 14 | – | Bezeichnung weiterer Wohneinheiten (z. B. Stockwerk, Nummer der Wohnung) | text | bedingt | bei weiteren Wohneinheiten | `z14_weitere_wohneinheit_bezeichnung` |
| 14 | – | Wohnfläche (in m²) (weitere Wohneinheiten) | dezimal | bedingt | bei weiteren Wohneinheiten | `z14_weitere_wohneinheit_wohnflaeche_m2` |
| 14 | – | + Mieteinnahmen weiterer Wohneinheiten, EUR | betrag_eur | bedingt | bei weiteren Wohneinheiten | `z14_mieteinnahmen_weitere_wohneinheiten` |
| 15 | 01 | Summe (Mieteinnahmen für Wohnungen) | betrag_eur (berechnet) | optional |  | `z15_kz01_summe_mieteinnahmen_wohnungen` |

## Einnahmen: andere Räume

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 16 | – | Bezeichnung der Einheit (z. B. Stockwerk, Nummer der Einheit) | text | bedingt | bei Einnahmen für andere Räume (z. B. Gewerbe, Garage als Raum) | `z16_einheit_bezeichnung` |
| 16 | – | Nutzfläche (in m²) | dezimal | bedingt | bei Einnahmen für andere Räume | `z16_einheit_nutzflaeche_m2` |
| 16 | – | Einnahmen für andere Räume (ohne Umlagen / ohne Umsatzsteuer), EUR | betrag_eur | bedingt | bei Einnahmen für andere Räume | `z16_einnahmen_andere_raeume` |
| 17 | – | Bezeichnung weiterer Einheiten (z. B. Stockwerk, Nummer der Einheit) | text | bedingt | bei weiteren Einheiten | `z17_weitere_einheit_bezeichnung` |
| 17 | – | Nutzfläche (in m²) (weitere Einheiten) | dezimal | bedingt | bei weiteren Einheiten | `z17_weitere_einheit_nutzflaeche_m2` |
| 17 | – | + Einnahmen weiterer Einheiten, EUR | betrag_eur | bedingt | bei weiteren Einheiten | `z17_einnahmen_weitere_einheiten` |
| 18 | 02 | Summe (Einnahmen für andere Räume) | betrag_eur (berechnet) | optional |  | `z18_kz02_summe_einnahmen_andere_raeume` |

## Einnahmen: an Angehörige vermietete Wohnungen

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 19 | – | Bezeichnung der Wohneinheit (z. B. Stockwerk, Nummer der Wohnung) (an Angehörige vermietet) | text | bedingt | bei Vermietung an Angehörige | `z19_angehoerige_wohneinheit_bezeichnung` |
| 19 | – | Wohnfläche (in m²) (an Angehörige vermietet) | dezimal | bedingt | bei Vermietung an Angehörige | `z19_angehoerige_wohneinheit_wohnflaeche_m2` |
| 19 | 03 | Einnahmen für an Angehörige vermietete Wohnungen (ohne Umlagen / ohne Umsatzsteuer), EUR | betrag_eur | bedingt | bei Vermietung an Angehörige | `z19_kz03_einnahmen_angehoerige` |

## Einnahmen: umgelegte Neben- / Betriebskosten

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 20 | 04 | auf die Zeilen 15 und 18 entfallende laufende Neben- / Betriebskosten | betrag_eur | bedingt | bei Umlagen neben der Miete (Wohnungen/andere Räume) | `z20_kz04_laufende_nebenkosten_zeilen_15_18` |
| 21 | 11 | auf die Zeilen 15 und 18 entfallende und im Jahr 2025 erhaltene Nachzahlungen / geleistete Erstattungen (negativen Betrag mit vorangestelltem Minuszeichen eintragen) | betrag_eur | bedingt | wenn 2025 Nebenkosten-Nachzahlungen/Erstattungen angefallen sind | `z21_kz11_nachzahlungen_erstattungen_zeilen_15_18` |
| 22 | 05 | auf Zeile 19 entfallende laufende Neben- / Betriebskosten | betrag_eur | bedingt | bei Umlagen für an Angehörige vermietete Wohnungen | `z22_kz05_laufende_nebenkosten_zeile_19` |
| 23 | 12 | auf Zeile 19 entfallende und im Jahr 2025 erhaltene Nachzahlungen / geleistete Erstattungen (negativen Betrag mit vorangestelltem Minuszeichen eintragen) | betrag_eur | bedingt | bei Nachzahlungen/Erstattungen für an Angehörige vermietete Wohnungen | `z23_kz12_nachzahlungen_erstattungen_zeile_19` |
| 24 | 13 | Neben- / Betriebskosten wurden nicht gesondert vereinbart. | ankreuzfeld | bedingt | wenn keine Neben-/Betriebskosten gesondert vereinbart wurden | `z24_kz13_nebenkosten_nicht_gesondert_vereinbart` |

## Sonstige Einnahmen

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 25 | 06 | Vereinnahmte Mieten für frühere Jahre / verrechnete Mietkautionen / auf das Kalenderjahr entfallende Mietvorauszahlungen aus Baukostenzuschüssen | betrag_eur | bedingt | soweit angefallen | `z25_kz06_fruehere_jahre_mietkautionen_mietvorauszahlungen` |
| 26 | 07 | Einnahmen aus Vermietung von Garagen, Werbeflächen, Grund und Boden für Kioske usw. | betrag_eur | bedingt | soweit angefallen | `z26_kz07_garagen_werbeflaechen_kioske` |
| 27 | 09 | Vereinnahmte Umsatzsteuer | betrag_eur | bedingt | nur bei umsatzsteuerpflichtiger Vermietung | `z27_kz09_vereinnahmte_umsatzsteuer` |
| 28 | 10 | Vom Finanzamt erstattete und ggf. verrechnete Umsatzsteuer | betrag_eur | bedingt | nur bei umsatzsteuerpflichtiger Vermietung | `z28_kz10_vom_finanzamt_erstattete_umsatzsteuer` |
| 29 | – | Öffentliche Zuschüsse nach dem Wohnraumförderungsgesetz oder zu Erhaltungsaufwendungen, Aufwendungszuschüsse, Guthabenzinsen aus Bausparverträgen und sonstige Einnahmen | betrag_eur | bedingt | soweit angefallen | `z29_zuschuesse_aufwendungszuschuesse_guthabenzinsen_sonstige` |
| 30 | – | davon entfallen auf eigengenutzte oder unentgeltlich an Dritte überlassene Wohnungen laut Zeile 12 (Abzug) | betrag_eur | bedingt | wenn Zeile 29 anteilig auf eigengenutzte/unentgeltlich überlassene Wohnungen entfällt | `z30_davon_eigengenutzte_unentgeltlich_ueberlassene_wohnungen` |
| 31 | 08 | Ergebnis der Zeilen 29 und 30 | betrag_eur (berechnet) | optional |  | `z31_kz08_ergebnis_zeilen_29_30` |
| 32 | – | Summe der Einnahmen aus den Zeilen 15, 18 bis 28 und 31 | betrag_eur (berechnet) | optional |  | `z32_summe_einnahmen` |

## Werbungskosten: Absetzung für Abnutzung für Gebäude (ohne Beträge in den Zeilen 36 bis 41)

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 33 | – | Absetzung für Abnutzung für Gebäude – durch direkte Zuordnung ermittelt: 1 = linear / 2 = degressiv | auswahl [1 = linear; 2 = degressiv] | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z33_afa_gebaeude_direkt_art` |
| 33 | – | Absetzung für Abnutzung für Gebäude – durch direkte Zuordnung ermittelt: % | prozent | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z33_afa_gebaeude_direkt_satz_prozent` |
| 33 | – | Absetzung für Abnutzung für Gebäude – durch direkte Zuordnung ermittelt: 1 = wie Vorjahr / 2 = laut Erläuterung | auswahl [1 = wie Vorjahr; 2 = laut Erläuterung] | bedingt | wenn Aufwendungen dieser Art angefallen sind Hinweis: Bei 'laut Erläuterung' (z. B. erstmalige AfA) gesonderte Erläuterung einreichen (Anleitung) | `z33_afa_gebaeude_direkt_vorjahr` |
| 33 | – | Absetzung für Abnutzung für Gebäude – durch direkte Zuordnung ermittelt, EUR | betrag_eur | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z33_afa_gebaeude_direkt` |
| 34 | – | Absetzung für Abnutzung für Gebäude – durch verhältnismäßige Zuordnung ermittelt: 1 = linear / 2 = degressiv | auswahl [1 = linear; 2 = degressiv] | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z34_afa_gebaeude_verh_art` |
| 34 | – | Absetzung für Abnutzung für Gebäude – durch verhältnismäßige Zuordnung ermittelt: % | prozent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z34_afa_gebaeude_verh_satz_prozent` |
| 34 | – | Absetzung für Abnutzung für Gebäude – durch verhältnismäßige Zuordnung ermittelt: 1 = wie Vorjahr / 2 = laut Erläuterung | auswahl [1 = wie Vorjahr; 2 = laut Erläuterung] | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z34_afa_gebaeude_verh_vorjahr` |
| 34 | – | Absetzung für Abnutzung für Gebäude – Gesamtbetrag in EUR, Ct | betrag_eur_cent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z34_afa_gebaeude_verh_gesamtbetrag` |
| 34 | – | Absetzung für Abnutzung für Gebäude – abzugsfähiger Anteil (in %) | prozent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z34_afa_gebaeude_verh_anteil_prozent` |
| 34 | – | Absetzung für Abnutzung für Gebäude – durch verhältnismäßige Zuordnung ermittelt, EUR | betrag_eur | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z34_afa_gebaeude_verh_betrag` |
| 35 | 30 | Abzugsfähige Werbungskosten | betrag_eur (berechnet) | optional |  | `z35_kz30_afa_gebaeude_abzugsfaehig` |

## Werbungskosten: Sonderabschreibung für Mietwohnungsneubau nach § 7b EStG

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 36 | – | Sonderabschreibung nach § 7b EStG – durch direkte Zuordnung ermittelt: 1 = wie Vorjahr / 2 = laut Erläuterung | auswahl [1 = wie Vorjahr; 2 = laut Erläuterung] | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z36_sonderafa_7b_direkt_vorjahr` |
| 36 | – | Sonderabschreibung nach § 7b EStG – durch direkte Zuordnung ermittelt, EUR | betrag_eur | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z36_sonderafa_7b_direkt` |
| 37 | – | Sonderabschreibung nach § 7b EStG – durch verhältnismäßige Zuordnung ermittelt: 1 = wie Vorjahr / 2 = laut Erläuterung | auswahl [1 = wie Vorjahr; 2 = laut Erläuterung] | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z37_sonderafa_7b_verh_vorjahr` |
| 37 | – | Sonderabschreibung nach § 7b EStG – Gesamtbetrag in EUR, Ct | betrag_eur_cent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z37_sonderafa_7b_verh_gesamtbetrag` |
| 37 | – | Sonderabschreibung nach § 7b EStG – abzugsfähiger Anteil (in %) | prozent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z37_sonderafa_7b_verh_anteil_prozent` |
| 37 | – | Sonderabschreibung nach § 7b EStG – durch verhältnismäßige Zuordnung ermittelt, EUR | betrag_eur | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z37_sonderafa_7b_verh_betrag` |
| 38 | 70 | Abzugsfähige Werbungskosten | betrag_eur (berechnet) | optional |  | `z38_kz70_sonderafa_7b_abzugsfaehig` |

## Werbungskosten: Erhöhte Absetzungen nach den §§ 7h, 7i EStG und / oder nach dem Schutzbaugesetz

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 39 | – | Erhöhte Absetzungen nach den §§ 7h, 7i EStG und / oder nach dem Schutzbaugesetz – durch direkte Zuordnung ermittelt: 1 = wie Vorjahr / 2 = laut Erläuterung | auswahl [1 = wie Vorjahr; 2 = laut Erläuterung] | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z39_erhoehte_afa_direkt_vorjahr` |
| 39 | – | Erhöhte Absetzungen nach den §§ 7h, 7i EStG und / oder nach dem Schutzbaugesetz – durch direkte Zuordnung ermittelt, EUR | betrag_eur | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z39_erhoehte_afa_direkt` |
| 40 | – | Erhöhte Absetzungen nach den §§ 7h, 7i EStG und / oder nach dem Schutzbaugesetz – durch verhältnismäßige Zuordnung ermittelt: 1 = wie Vorjahr / 2 = laut Erläuterung | auswahl [1 = wie Vorjahr; 2 = laut Erläuterung] | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z40_erhoehte_afa_verh_vorjahr` |
| 40 | – | Erhöhte Absetzungen nach den §§ 7h, 7i EStG – Gesamtbetrag in EUR, Ct | betrag_eur_cent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z40_erhoehte_afa_verh_gesamtbetrag` |
| 40 | – | Erhöhte Absetzungen nach den §§ 7h, 7i EStG – abzugsfähiger Anteil (in %) | prozent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z40_erhoehte_afa_verh_anteil_prozent` |
| 40 | – | Erhöhte Absetzungen nach den §§ 7h, 7i EStG – durch verhältnismäßige Zuordnung ermittelt, EUR | betrag_eur | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z40_erhoehte_afa_verh_betrag` |
| 41 | 31 | Abzugsfähige Werbungskosten | betrag_eur (berechnet) | optional |  | `z41_kz31_erhoehte_afa_abzugsfaehig` |

## Werbungskosten: Absetzung für Abnutzung für Wirtschaftsgüter, die keine Gebäude sind

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 42 | – | Absetzung für Abnutzung für Wirtschaftsgüter, die keine Gebäude sind – durch direkte Zuordnung ermittelt: 1 = wie Vorjahr / 2 = laut Erläuterung | auswahl [1 = wie Vorjahr; 2 = laut Erläuterung] | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z42_afa_wirtschaftsgueter_direkt_vorjahr` |
| 42 | – | Einzelangaben (z. B. Bezeichnung, Anschaffungskosten und -datum, Nutzungsdauer) (durch direkte Zuordnung ermittelt) | text | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z42_afa_wirtschaftsgueter_direkt_einzelangaben` |
| 42 | – | Absetzung für Abnutzung für Wirtschaftsgüter, die keine Gebäude sind – durch direkte Zuordnung ermittelt, EUR | betrag_eur | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z42_afa_wirtschaftsgueter_direkt` |
| 43 | – | Absetzung für Abnutzung für Wirtschaftsgüter, die keine Gebäude sind – durch verhältnismäßige Zuordnung ermittelt: 1 = wie Vorjahr / 2 = laut Erläuterung | auswahl [1 = wie Vorjahr; 2 = laut Erläuterung] | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z43_afa_wirtschaftsgueter_verh_vorjahr` |
| 43 | – | Einzelangaben (z. B. Bezeichnung, Anschaffungskosten und -datum, Nutzungsdauer) (durch verhältnismäßige Zuordnung ermittelt) | text | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z43_afa_wirtschaftsgueter_verh_einzelangaben` |
| 44 | – | Absetzung für Abnutzung für Wirtschaftsgüter – Gesamtbetrag in EUR, Ct | betrag_eur_cent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z44_afa_wirtschaftsgueter_verh_gesamtbetrag` |
| 44 | – | Absetzung für Abnutzung für Wirtschaftsgüter – abzugsfähiger Anteil (in %) | prozent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z44_afa_wirtschaftsgueter_verh_anteil_prozent` |
| 44 | – | Absetzung für Abnutzung für Wirtschaftsgüter, die keine Gebäude sind – durch verhältnismäßige Zuordnung ermittelt, EUR | betrag_eur | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z44_afa_wirtschaftsgueter_verh_betrag` |
| 45 | 60 | Abzugsfähige Werbungskosten | betrag_eur (berechnet) | optional |  | `z45_kz60_afa_wirtschaftsgueter_abzugsfaehig` |

## Werbungskosten: Schuldzinsen (ohne Tilgungsbeträge)

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 46 | – | Einzelangaben (z. B. Kreditinstitut) (durch direkte Zuordnung ermittelt) | text | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z46_schuldzinsen_direkt_einzelangaben` |
| 46 | – | Schuldzinsen (ohne Tilgungsbeträge) – durch direkte Zuordnung ermittelt, EUR | betrag_eur | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z46_schuldzinsen_direkt` |
| 47 | – | Einzelangaben (z. B. Kreditinstitut) (durch verhältnismäßige Zuordnung ermittelt) | text | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z47_schuldzinsen_verh_einzelangaben` |
| 47 | – | Schuldzinsen (ohne Tilgungsbeträge) – Gesamtbetrag in EUR, Ct | betrag_eur_cent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z47_schuldzinsen_verh_gesamtbetrag` |
| 47 | – | Schuldzinsen (ohne Tilgungsbeträge) – abzugsfähiger Anteil (in %) | prozent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z47_schuldzinsen_verh_anteil_prozent` |
| 47 | – | Schuldzinsen (ohne Tilgungsbeträge) – durch verhältnismäßige Zuordnung ermittelt, EUR | betrag_eur | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z47_schuldzinsen_verh_betrag` |
| 48 | 33 | Abzugsfähige Werbungskosten | betrag_eur (berechnet) | optional |  | `z48_kz33_schuldzinsen_abzugsfaehig` |

## Werbungskosten: Geldbeschaffungskosten

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 49 | – | Einzelangaben (durch direkte Zuordnung ermittelt) | text | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z49_geldbeschaffungskosten_direkt_einzelangaben` |
| 49 | – | Geldbeschaffungskosten (z. B. Schätz-, Notar-, Grundbuchgebühren) – durch direkte Zuordnung ermittelt, EUR | betrag_eur | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z49_geldbeschaffungskosten_direkt` |
| 50 | – | Einzelangaben (durch verhältnismäßige Zuordnung ermittelt) | text | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z50_geldbeschaffungskosten_verh_einzelangaben` |
| 50 | – | Geldbeschaffungskosten (z. B. Schätz-, Notar-, Grundbuchgebühren) – Gesamtbetrag in EUR, Ct | betrag_eur_cent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z50_geldbeschaffungskosten_verh_gesamtbetrag` |
| 50 | – | Geldbeschaffungskosten (z. B. Schätz-, Notar-, Grundbuchgebühren) – abzugsfähiger Anteil (in %) | prozent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z50_geldbeschaffungskosten_verh_anteil_prozent` |
| 50 | – | Geldbeschaffungskosten (z. B. Schätz-, Notar-, Grundbuchgebühren) – durch verhältnismäßige Zuordnung ermittelt, EUR | betrag_eur | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z50_geldbeschaffungskosten_verh_betrag` |
| 51 | 34 | Abzugsfähige Werbungskosten | betrag_eur (berechnet) | optional |  | `z51_kz34_geldbeschaffungskosten_abzugsfaehig` |

## Werbungskosten: Renten, dauernde Lasten

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 52 | – | Einzelangaben (durch direkte Zuordnung ermittelt) | text | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z52_renten_dauernde_lasten_direkt_einzelangaben` |
| 52 | – | Renten, dauernde Lasten – durch direkte Zuordnung ermittelt, EUR | betrag_eur | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z52_renten_dauernde_lasten_direkt` |
| 53 | – | Einzelangaben (durch verhältnismäßige Zuordnung ermittelt) | text | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z53_renten_dauernde_lasten_verh_einzelangaben` |
| 53 | – | Renten, dauernde Lasten – Gesamtbetrag in EUR, Ct | betrag_eur_cent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z53_renten_dauernde_lasten_verh_gesamtbetrag` |
| 53 | – | Renten, dauernde Lasten – abzugsfähiger Anteil (in %) | prozent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z53_renten_dauernde_lasten_verh_anteil_prozent` |
| 53 | – | Renten, dauernde Lasten – durch verhältnismäßige Zuordnung ermittelt, EUR | betrag_eur | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z53_renten_dauernde_lasten_verh_betrag` |
| 54 | 35 | Abzugsfähige Werbungskosten | betrag_eur (berechnet) | optional |  | `z54_kz35_renten_dauernde_lasten_abzugsfaehig` |

## Werbungskosten: 2025 voll abzuziehende Erhaltungsaufwendungen (einschließlich Entnahmen aus der Erhaltungsrücklage)

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 55 | 36 | 2025 voll abzuziehende Erhaltungsaufwendungen (einschließlich Entnahmen aus der Erhaltungsrücklage) – durch direkte Zuordnung ermittelt, EUR | betrag_eur | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z55_kz36_erhaltung_voll_direkt` |
| 56 | – | 2025 voll abzuziehende Erhaltungsaufwendungen – Gesamtbetrag in EUR, Ct | betrag_eur_cent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z56_erhaltung_voll_verh_gesamtbetrag` |
| 56 | – | 2025 voll abzuziehende Erhaltungsaufwendungen – abzugsfähiger Anteil (in %) | prozent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z56_erhaltung_voll_verh_anteil_prozent` |
| 56 | 37 | 2025 voll abzuziehende Erhaltungsaufwendungen (einschließlich Entnahmen aus der Erhaltungsrücklage) – durch verhältnismäßige Zuordnung ermittelt, EUR | betrag_eur | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z56_kz37_erhaltung_voll_verh_betrag` |

## Werbungskosten: Auf bis zu 5 Jahre zu verteilende Erhaltungsaufwendungen (§§ 11a, 11b EStG, § 82b EStDV)

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 57 | 57 | Gesamtaufwand 2025 (€) | betrag_eur | bedingt | bei auf bis zu 5 Jahre zu verteilenden Erhaltungsaufwendungen | `z57_kz57_erhaltung_verteilt_gesamtaufwand_2025` |
| 57 | – | davon 2025 abzuziehen (€) | betrag_eur | bedingt | bei auf bis zu 5 Jahre zu verteilenden Erhaltungsaufwendungen | `z57_erhaltung_verteilt_davon_2025_abzuziehen` |
| 58 | – | Auf bis zu 5 Jahre zu verteilende Erhaltungsaufwendungen – durch direkte Zuordnung ermittelt, EUR | betrag_eur | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z58_erhaltung_verteilt_direkt` |
| 59 | – | Auf bis zu 5 Jahre zu verteilende Erhaltungsaufwendungen – Gesamtbetrag in EUR, Ct | betrag_eur_cent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z59_erhaltung_verteilt_verh_gesamtbetrag` |
| 59 | – | Auf bis zu 5 Jahre zu verteilende Erhaltungsaufwendungen – abzugsfähiger Anteil (in %) | prozent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z59_erhaltung_verteilt_verh_anteil_prozent` |
| 59 | – | Auf bis zu 5 Jahre zu verteilende Erhaltungsaufwendungen – durch verhältnismäßige Zuordnung ermittelt, EUR | betrag_eur | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z59_erhaltung_verteilt_verh_betrag` |
| 60 | 38 | Abzugsfähige Werbungskosten | betrag_eur (berechnet) | optional |  | `z60_kz38_erhaltung_verteilt_abzugsfaehig` |

## Werbungskosten: 2025 zu berücksichtigender Anteil der Erhaltungsaufwendungen nach den §§ 11a, 11b EStG, § 82b EStDV (aus Vorjahren)

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 61 | – | aus 2021 durch direkte Zuordnung ermittelt, EUR | betrag_eur | bedingt | wenn 2025 ein Anteil verteilter Erhaltungsaufwendungen aus 2021 zu berücksichtigen ist | `z61_erhaltung_aus_2021_direkt` |
| 62 | – | aus 2021 durch verhältnismäßige Zuordnung ermittelt – Gesamtbetrag in EUR, Ct | betrag_eur_cent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z62_erhaltung_aus_2021_verh_gesamtbetrag` |
| 62 | – | aus 2021 durch verhältnismäßige Zuordnung ermittelt – abzugsfähiger Anteil (in %) | prozent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z62_erhaltung_aus_2021_verh_anteil_prozent` |
| 62 | – | aus 2021 durch verhältnismäßige Zuordnung ermittelt, EUR | betrag_eur | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z62_erhaltung_aus_2021_verh_betrag` |
| 63 | 39 | Abzugsfähige Werbungskosten | betrag_eur (berechnet) | optional |  | `z63_kz39_erhaltung_aus_2021_abzugsfaehig` |
| 64 | – | aus 2022 durch direkte Zuordnung ermittelt, EUR | betrag_eur | bedingt | wenn 2025 ein Anteil verteilter Erhaltungsaufwendungen aus 2022 zu berücksichtigen ist | `z64_erhaltung_aus_2022_direkt` |
| 65 | – | aus 2022 durch verhältnismäßige Zuordnung ermittelt – Gesamtbetrag in EUR, Ct | betrag_eur_cent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z65_erhaltung_aus_2022_verh_gesamtbetrag` |
| 65 | – | aus 2022 durch verhältnismäßige Zuordnung ermittelt – abzugsfähiger Anteil (in %) | prozent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z65_erhaltung_aus_2022_verh_anteil_prozent` |
| 65 | – | aus 2022 durch verhältnismäßige Zuordnung ermittelt, EUR | betrag_eur | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z65_erhaltung_aus_2022_verh_betrag` |
| 66 | 40 | Abzugsfähige Werbungskosten | betrag_eur (berechnet) | optional |  | `z66_kz40_erhaltung_aus_2022_abzugsfaehig` |
| 67 | – | aus 2023 durch direkte Zuordnung ermittelt, EUR | betrag_eur | bedingt | wenn 2025 ein Anteil verteilter Erhaltungsaufwendungen aus 2023 zu berücksichtigen ist | `z67_erhaltung_aus_2023_direkt` |
| 68 | – | aus 2023 durch verhältnismäßige Zuordnung ermittelt – Gesamtbetrag in EUR, Ct | betrag_eur_cent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z68_erhaltung_aus_2023_verh_gesamtbetrag` |
| 68 | – | aus 2023 durch verhältnismäßige Zuordnung ermittelt – abzugsfähiger Anteil (in %) | prozent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z68_erhaltung_aus_2023_verh_anteil_prozent` |
| 68 | – | aus 2023 durch verhältnismäßige Zuordnung ermittelt, EUR | betrag_eur | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z68_erhaltung_aus_2023_verh_betrag` |
| 69 | 41 | Abzugsfähige Werbungskosten | betrag_eur (berechnet) | optional |  | `z69_kz41_erhaltung_aus_2023_abzugsfaehig` |
| 70 | – | aus 2024 durch direkte Zuordnung ermittelt, EUR | betrag_eur | bedingt | wenn 2025 ein Anteil verteilter Erhaltungsaufwendungen aus 2024 zu berücksichtigen ist | `z70_erhaltung_aus_2024_direkt` |
| 71 | – | aus 2024 durch verhältnismäßige Zuordnung ermittelt – Gesamtbetrag in EUR, Ct | betrag_eur_cent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z71_erhaltung_aus_2024_verh_gesamtbetrag` |
| 71 | – | aus 2024 durch verhältnismäßige Zuordnung ermittelt – abzugsfähiger Anteil (in %) | prozent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z71_erhaltung_aus_2024_verh_anteil_prozent` |
| 71 | – | aus 2024 durch verhältnismäßige Zuordnung ermittelt, EUR | betrag_eur | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z71_erhaltung_aus_2024_verh_betrag` |
| 72 | 42 | Abzugsfähige Werbungskosten | betrag_eur (berechnet) | optional |  | `z72_kz42_erhaltung_aus_2024_abzugsfaehig` |

## Werbungskosten: Umgelegte Kosten

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 73 | – | Einzelangaben (durch direkte Zuordnung ermittelt) | text | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z73_umgelegte_kosten_direkt_einzelangaben` |
| 73 | – | Umgelegte Kosten (z. B. Grundsteuer, Straßenreinigung, Müllabfuhr, Wasserversorgung, Entwässerung, Hausbeleuchtung, Heizung, Warmwasser, Schornsteinreinigung, Hausversicherungen, Hauswart, Treppenhausreinigung, Fahrstuhl) – durch direkte Zuordnung ermittelt, EUR | betrag_eur | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z73_umgelegte_kosten_direkt` |
| 74 | – | Einzelangaben (durch verhältnismäßige Zuordnung ermittelt) | text | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z74_umgelegte_kosten_verh_einzelangaben` |
| 74 | – | Umgelegte Kosten – Gesamtbetrag in EUR, Ct | betrag_eur_cent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z74_umgelegte_kosten_verh_gesamtbetrag` |
| 74 | – | Umgelegte Kosten – abzugsfähiger Anteil (in %) | prozent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z74_umgelegte_kosten_verh_anteil_prozent` |
| 74 | – | Umgelegte Kosten – durch verhältnismäßige Zuordnung ermittelt, EUR | betrag_eur | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z74_umgelegte_kosten_verh_betrag` |
| 75 | 52 | Abzugsfähige Werbungskosten | betrag_eur (berechnet) | optional |  | `z75_kz52_umgelegte_kosten_abzugsfaehig` |

## Werbungskosten: Nicht umgelegte Kosten

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 76 | – | Einzelangaben (durch direkte Zuordnung ermittelt) | text | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z76_nicht_umgelegte_kosten_direkt_einzelangaben` |
| 76 | – | Nicht umgelegte Kosten (z. B. Verwaltungskosten, Bank- und Kontoführungsgebühren – ohne Erhaltungsrücklage –) – durch direkte Zuordnung ermittelt, EUR | betrag_eur | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z76_nicht_umgelegte_kosten_direkt` |
| 77 | – | Einzelangaben (durch verhältnismäßige Zuordnung ermittelt) | text | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z77_nicht_umgelegte_kosten_verh_einzelangaben` |
| 77 | – | Nicht umgelegte Kosten – Gesamtbetrag in EUR, Ct | betrag_eur_cent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z77_nicht_umgelegte_kosten_verh_gesamtbetrag` |
| 77 | – | Nicht umgelegte Kosten – abzugsfähiger Anteil (in %) | prozent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z77_nicht_umgelegte_kosten_verh_anteil_prozent` |
| 77 | – | Nicht umgelegte Kosten – durch verhältnismäßige Zuordnung ermittelt, EUR | betrag_eur | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z77_nicht_umgelegte_kosten_verh_betrag` |
| 78 | 48 | Abzugsfähige Werbungskosten | betrag_eur (berechnet) | optional |  | `z78_kz48_nicht_umgelegte_kosten_abzugsfaehig` |

## Werbungskosten: Umsatzsteuer (nur bei umsatzsteuerpflichtiger Vermietung)

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 79 | 58 | Nur bei umsatzsteuerpflichtiger Vermietung: an das Finanzamt gezahlte und ggf. verrechnete Umsatzsteuer – durch direkte Zuordnung ermittelt, EUR | betrag_eur | bedingt | nur bei umsatzsteuerpflichtiger Vermietung | `z79_kz58_an_finanzamt_gezahlte_umsatzsteuer_direkt` |

## Werbungskosten: Sonstige Kosten

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 80 | – | Einzelangaben (durch direkte Zuordnung ermittelt) | text | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z80_sonstige_kosten_direkt_einzelangaben` |
| 80 | – | Sonstige Kosten – durch direkte Zuordnung ermittelt, EUR | betrag_eur | bedingt | wenn Aufwendungen dieser Art angefallen sind | `z80_sonstige_kosten_direkt` |
| 81 | – | Einzelangaben (durch verhältnismäßige Zuordnung ermittelt) | text | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z81_sonstige_kosten_verh_einzelangaben` |
| 81 | – | Sonstige Kosten – Gesamtbetrag in EUR, Ct | betrag_eur_cent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z81_sonstige_kosten_verh_gesamtbetrag` |
| 81 | – | Sonstige Kosten – abzugsfähiger Anteil (in %) | prozent | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z81_sonstige_kosten_verh_anteil_prozent` |
| 81 | – | Sonstige Kosten – durch verhältnismäßige Zuordnung ermittelt, EUR | betrag_eur | bedingt | nur wenn die Aufwendungen für das Gebäude nur teilweise Werbungskosten sind (verhältnismäßige Zuordnung) | `z81_sonstige_kosten_verh_betrag` |
| 82 | 49 | Abzugsfähige Werbungskosten | betrag_eur (berechnet) | optional |  | `z82_kz49_sonstige_kosten_abzugsfaehig` |

## Werbungskosten: Summe

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 83 | – | Summe der Werbungskosten (Summe der Zeilen 35, 38, 41, 45, 48, 51, 54, 55, 56, 60, 63, 66, 69, 72, 75, 78, 79 und 82) | betrag_eur (berechnet) | optional |  | `z83_summe_werbungskosten` |
| 84 | 59 | Nur bei umsatzsteuerpflichtiger Vermietung: in den Werbungskosten laut Zeile 83 enthaltene abziehbare Vorsteuerbeträge | betrag_eur | bedingt | nur bei umsatzsteuerpflichtiger Vermietung | `z84_kz59_abziehbare_vorsteuerbetraege` |

## Ermittlung und Zuordnung der Einkünfte

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 85 | – | Überschuss (Einnahmen laut Zeile 32 abzüglich Werbungskosten laut Zeile 83) – negativen Betrag mit vorangestelltem Minuszeichen eintragen – | betrag_eur | pflicht | Hinweis: Vordruck: «Bitte füllen Sie die Zeilen 85 und 86 immer aus.» Wert = Zeile 32 − Zeile 83 | `z85_ueberschuss` |
| 86 | 20 | Zurechnung des Betrags aus Zeile 85 – Steuerpflichtige Person / Ehemann / Person A, EUR | betrag_eur | bedingt | Zeile 86 immer ausfüllen; mindestens eine der Kz 20/21 (Summe = Zeile 85) | `z86_kz20_zurechnung_person_a` |
| 86 | 21 | Zurechnung des Betrags aus Zeile 85 – Ehefrau / Person B, EUR | betrag_eur | bedingt | bei Zusammenveranlagung/Miteigentum von Person B | `z86_kz21_zurechnung_person_b` |

## Verbilligte Vermietung zu Wohnzwecken (§ 21 Abs. 2 Satz 1 EStG)

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 87 | 50 | Kürzung der Werbungskosten wegen verbilligter Vermietung (in %) | prozent | bedingt | bei verbilligter Vermietung des gesamten Objekts; entweder Zeile 87 oder Zeile 88 | `z87_kz50_kuerzung_werbungskosten_prozent` |
| 88 | 51 | Betragsmäßige Kürzung der Werbungskosten wegen verbilligter Vermietung eines Teils des Objekts | betrag_eur | bedingt | bei verbilligter Vermietung nur eines Teils des Objekts; entweder Zeile 87 oder Zeile 88 | `z88_kz51_kuerzung_werbungskosten_betrag` |

## 2025 vereinnahmte oder bewilligte Zuschüsse aus öffentlichen Mitteln zu den Anschaffungs- / Herstellungskosten

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 89 | – | 2025 vereinnahmte oder bewilligte Zuschüsse aus öffentlichen Mitteln zu den Anschaffungs- / Herstellungskosten (laut gesonderter Aufstellung) – Steuerpflichtige Person / Ehemann / Person A, EUR | betrag_eur | bedingt | bei solchen Zuschüssen; gesonderte Aufstellung beifügen | `z89_zuschuesse_ahk_person_a` |
| 89 | – | 2025 vereinnahmte oder bewilligte Zuschüsse aus öffentlichen Mitteln zu den Anschaffungs- / Herstellungskosten (laut gesonderter Aufstellung) – Ehefrau / Person B, EUR | betrag_eur | bedingt | bei solchen Zuschüssen; gesonderte Aufstellung beifügen | `z89_zuschuesse_ahk_person_b` |
