# Feldkatalog Anlage V-Sonstige 2025

**Stand:** 2026-12-16
**VZ:** 2025

Quelle: amtlicher Vordruck Anlage V-Sonstige 2025 (BMF, «September 2025»), Zeilen 1–39; siehe [README](README.md). Kz «–» = keine Kennzahl aufgedruckt. Kanzlei-Metadatum `zuordnung` ist kein Vordruckfeld.

Maschinenlesbar: `feldkatalog-anlage-v-sonstige-2025.json` (gleiche Felder).

## Kopf

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 1 | – | Name | text | pflicht |  | `z01_name` |
| 2 | – | Vorname | text | pflicht |  | `z02_vorname` |
| 3 | – | Steuernummer | steuernummer | pflicht |  | `z03_steuernummer` |

## Anteile an Einkünften laut gesonderter und einheitlicher Feststellung – Steuerpflichtige Person / Ehemann / Person A: 1. Grundstücksgemeinschaft

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 4 | – | Bezeichnung (1. Grundstücksgemeinschaft, Person A) | text | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z04_bezeichnung_gbr1_person_a` |
| 5 | – | Finanzamt (1. Grundstücksgemeinschaft, Person A) | text | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z05_finanzamt_gbr1_person_a` |
| 6 | – | Steuernummer (1. Grundstücksgemeinschaft, Person A) | steuernummer | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung (Steuernummer der Feststellung) | `z06_steuernummer_gbr1_person_a` |
| 6 | 856 | Anteil an Einkünften (1. Grundstücksgemeinschaft, Person A), EUR | betrag_eur | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z06_kz856_einkuenfte_gbr1_person_a` |

## Anteile an Einkünften laut gesonderter und einheitlicher Feststellung – Steuerpflichtige Person / Ehemann / Person A: 2. Grundstücksgemeinschaft

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 7 | – | Bezeichnung (2. Grundstücksgemeinschaft, Person A) | text | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z07_bezeichnung_gbr2_person_a` |
| 8 | – | Finanzamt (2. Grundstücksgemeinschaft, Person A) | text | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z08_finanzamt_gbr2_person_a` |
| 9 | – | Steuernummer (2. Grundstücksgemeinschaft, Person A) | steuernummer | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung (Steuernummer der Feststellung) | `z09_steuernummer_gbr2_person_a` |
| 9 | 858 | Anteil an Einkünften (2. Grundstücksgemeinschaft, Person A), EUR | betrag_eur | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z09_kz858_einkuenfte_gbr2_person_a` |

## Anteile an Einkünften laut gesonderter und einheitlicher Feststellung – Steuerpflichtige Person / Ehemann / Person A: weitere Grundstücksgemeinschaften

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 10 | 854 | weiteren Grundstücksgemeinschaften (laut gesonderter Aufstellung) (Person A), EUR | betrag_eur | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z10_kz854_einkuenfte_weitere_gbr_person_a` |

## Anteile an Einkünften laut gesonderter und einheitlicher Feststellung – Steuerpflichtige Person / Ehemann / Person A: geschlossene Immobilienfonds

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 11 | – | Bezeichnung (geschlossene Immobilienfonds, Person A) | text | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z11_bezeichnung_fonds_person_a` |
| 12 | – | Finanzamt (geschlossene Immobilienfonds, Person A) | text | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z12_finanzamt_fonds_person_a` |
| 13 | – | Steuernummer (geschlossene Immobilienfonds, Person A) | steuernummer | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung (Steuernummer der Feststellung) | `z13_steuernummer_fonds_person_a` |
| 13 | 874 | Anteil an Einkünften (geschlossene Immobilienfonds, Person A), EUR | betrag_eur | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z13_kz874_einkuenfte_fonds_person_a` |

## Anteile an Einkünften laut gesonderter und einheitlicher Feststellung – Steuerpflichtige Person / Ehemann / Person A: Bauherren- / Erwerbsgemeinschaften

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 14 | – | Bezeichnung (Bauherren- / Erwerbsgemeinschaften, Person A) | text | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z14_bezeichnung_bauherren_person_a` |
| 15 | – | Finanzamt (Bauherren- / Erwerbsgemeinschaften, Person A) | text | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z15_finanzamt_bauherren_person_a` |
| 16 | – | Steuernummer (Bauherren- / Erwerbsgemeinschaften, Person A) | steuernummer | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung (Steuernummer der Feststellung) | `z16_steuernummer_bauherren_person_a` |
| 16 | 876 | Anteil an Einkünften (Bauherren- / Erwerbsgemeinschaften, Person A), EUR | betrag_eur | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z16_kz876_einkuenfte_bauherren_person_a` |

## Anteile an Einkünften laut gesonderter und einheitlicher Feststellung – Ehefrau / Person B: 1. Grundstücksgemeinschaft

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 17 | – | Bezeichnung (1. Grundstücksgemeinschaft, Person B) | text | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z17_bezeichnung_gbr1_person_b` |
| 18 | – | Finanzamt (1. Grundstücksgemeinschaft, Person B) | text | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z18_finanzamt_gbr1_person_b` |
| 19 | – | Steuernummer (1. Grundstücksgemeinschaft, Person B) | steuernummer | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung (Steuernummer der Feststellung) | `z19_steuernummer_gbr1_person_b` |
| 19 | 857 | Anteil an Einkünften (1. Grundstücksgemeinschaft, Person B), EUR | betrag_eur | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z19_kz857_einkuenfte_gbr1_person_b` |

## Anteile an Einkünften laut gesonderter und einheitlicher Feststellung – Ehefrau / Person B: 2. Grundstücksgemeinschaft

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 20 | – | Bezeichnung (2. Grundstücksgemeinschaft, Person B) | text | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z20_bezeichnung_gbr2_person_b` |
| 21 | – | Finanzamt (2. Grundstücksgemeinschaft, Person B) | text | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z21_finanzamt_gbr2_person_b` |
| 22 | – | Steuernummer (2. Grundstücksgemeinschaft, Person B) | steuernummer | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung (Steuernummer der Feststellung) | `z22_steuernummer_gbr2_person_b` |
| 22 | 859 | Anteil an Einkünften (2. Grundstücksgemeinschaft, Person B), EUR | betrag_eur | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z22_kz859_einkuenfte_gbr2_person_b` |

## Anteile an Einkünften laut gesonderter und einheitlicher Feststellung – Ehefrau / Person B: weitere Grundstücksgemeinschaften

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 23 | 855 | weiteren Grundstücksgemeinschaften (laut gesonderter Aufstellung) (Person B), EUR | betrag_eur | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z23_kz855_einkuenfte_weitere_gbr_person_b` |

## Anteile an Einkünften laut gesonderter und einheitlicher Feststellung – Ehefrau / Person B: geschlossene Immobilienfonds

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 24 | – | Bezeichnung (geschlossene Immobilienfonds, Person B) | text | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z24_bezeichnung_fonds_person_b` |
| 25 | – | Finanzamt (geschlossene Immobilienfonds, Person B) | text | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z25_finanzamt_fonds_person_b` |
| 26 | – | Steuernummer (geschlossene Immobilienfonds, Person B) | steuernummer | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung (Steuernummer der Feststellung) | `z26_steuernummer_fonds_person_b` |
| 26 | 875 | Anteil an Einkünften (geschlossene Immobilienfonds, Person B), EUR | betrag_eur | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z26_kz875_einkuenfte_fonds_person_b` |

## Anteile an Einkünften laut gesonderter und einheitlicher Feststellung – Ehefrau / Person B: Bauherren- / Erwerbsgemeinschaften

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 27 | – | Bezeichnung (Bauherren- / Erwerbsgemeinschaften, Person B) | text | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z27_bezeichnung_bauherren_person_b` |
| 28 | – | Finanzamt (Bauherren- / Erwerbsgemeinschaften, Person B) | text | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z28_finanzamt_bauherren_person_b` |
| 29 | – | Steuernummer (Bauherren- / Erwerbsgemeinschaften, Person B) | steuernummer | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung (Steuernummer der Feststellung) | `z29_steuernummer_bauherren_person_b` |
| 29 | 877 | Anteil an Einkünften (Bauherren- / Erwerbsgemeinschaften, Person B), EUR | betrag_eur | bedingt | bei Anteilen an Einkünften laut gesonderter und einheitlicher Feststellung | `z29_kz877_einkuenfte_bauherren_person_b` |

## Wirtschafts-Identifikationsnummer zu den Zeilen 31 bis 36

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 30 | – | Wirtschafts-Identifikationsnummer (Steuerpflichtige Person / Ehemann / Person A) | text | bedingt | wenn eine W-IdNr für die Tätigkeit der Zeilen 31–36 mitgeteilt wurde Hinweis: Format laut ELSTER-Anleitung: 'DE' + 9 Ziffern, Bindestrich, 5-stelliges Unterscheidungsmerkmal | `z30_wirtschafts_idnr_person_a` |
| 30 | – | Wirtschafts-Identifikationsnummer (Ehefrau / Person B) | text | bedingt | wenn eine W-IdNr für die Tätigkeit der Zeilen 31–36 mitgeteilt wurde Hinweis: Format wie Person A | `z30_wirtschafts_idnr_person_b` |

## Einkünfte aus Untervermietung von gemieteten Räumen

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 31 | – | Bezeichnung (Untervermietung von gemieteten Räumen) | text | bedingt | bei Einkünften aus Untervermietung von gemieteten Räumen | `z31_untervermietung_bezeichnung` |
| 31 | 866 | Einkünfte aus Untervermietung von gemieteten Räumen – Steuerpflichtige Person / Ehemann / Person A, EUR | betrag_eur | bedingt | bei Einkünften aus Untervermietung von gemieteten Räumen | `z31_kz866_untervermietung_person_a` |
| 31 | 867 | Einkünfte aus Untervermietung von gemieteten Räumen – Ehefrau / Person B, EUR | betrag_eur | bedingt | bei Einkünften aus Untervermietung von gemieteten Räumen | `z31_kz867_untervermietung_person_b` |

## Einkünfte aus Vermietung und Verpachtung unbebauter Grundstücke, von anderem unbeweglichen Vermögen, von Sachinbegriffen sowie aus Überlassung von Rechten

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 32 | – | Bezeichnung (Vermietung und Verpachtung unbebauter Grundstücke) | text | bedingt | bei Einkünften dieser Art | `z32_unbebaute_grundstuecke_bezeichnung` |
| 32 | – | Vermietung und Verpachtung unbebauter Grundstücke – Steuerpflichtige Person / Ehemann / Person A, EUR | betrag_eur | bedingt | bei Einkünften dieser Art | `z32_unbebaute_grundstuecke_person_a` |
| 32 | – | Vermietung und Verpachtung unbebauter Grundstücke – Ehefrau / Person B, EUR | betrag_eur | bedingt | bei Einkünften dieser Art | `z32_unbebaute_grundstuecke_person_b` |
| 33 | – | Bezeichnung (Vermietung und Verpachtung von anderem unbeweglichen Vermögen) | text | bedingt | bei Einkünften dieser Art | `z33_anderes_unbewegliches_vermoegen_bezeichnung` |
| 33 | – | Vermietung und Verpachtung von anderem unbeweglichen Vermögen – Steuerpflichtige Person / Ehemann / Person A, EUR | betrag_eur | bedingt | bei Einkünften dieser Art | `z33_anderes_unbewegliches_vermoegen_person_a` |
| 33 | – | Vermietung und Verpachtung von anderem unbeweglichen Vermögen – Ehefrau / Person B, EUR | betrag_eur | bedingt | bei Einkünften dieser Art | `z33_anderes_unbewegliches_vermoegen_person_b` |
| 34 | – | Bezeichnung (Vermietung und Verpachtung von Sachinbegriffen) | text | bedingt | bei Einkünften dieser Art | `z34_sachinbegriffe_bezeichnung` |
| 34 | – | Vermietung und Verpachtung von Sachinbegriffen – Steuerpflichtige Person / Ehemann / Person A, EUR | betrag_eur | bedingt | bei Einkünften dieser Art | `z34_sachinbegriffe_person_a` |
| 34 | – | Vermietung und Verpachtung von Sachinbegriffen – Ehefrau / Person B, EUR | betrag_eur | bedingt | bei Einkünften dieser Art | `z34_sachinbegriffe_person_b` |
| 35 | – | Bezeichnung (Einkünfte aus Überlassung von Rechten) | text | bedingt | bei Einkünften dieser Art | `z35_ueberlassung_rechte_bezeichnung` |
| 35 | – | Einkünfte aus Überlassung von Rechten – Steuerpflichtige Person / Ehemann / Person A, EUR | betrag_eur | bedingt | bei Einkünften dieser Art | `z35_ueberlassung_rechte_person_a` |
| 35 | – | Einkünfte aus Überlassung von Rechten – Ehefrau / Person B, EUR | betrag_eur | bedingt | bei Einkünften dieser Art | `z35_ueberlassung_rechte_person_b` |
| 36 | 852 | Summe – Steuerpflichtige Person / Ehemann / Person A | betrag_eur (berechnet) | optional |  | `z36_kz852_summe_person_a` |
| 36 | 853 | Summe – Ehefrau / Person B | betrag_eur (berechnet) | optional |  | `z36_kz853_summe_person_b` |

## Vereinnahmte Prozess- und Verzugszinsen

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 37 | – | Bezeichnung (Vereinnahmte Prozess- und Verzugszinsen) | text | bedingt | bei vereinnahmten Prozess-/Verzugszinsen, die mit der Vermietungs-/Verpachtungstätigkeit zusammenhängen | `z37_prozess_verzugszinsen_bezeichnung` |
| 37 | 864 | Vereinnahmte Prozess- und Verzugszinsen – Steuerpflichtige Person / Ehemann / Person A, EUR | betrag_eur | bedingt | bei vereinnahmten Prozess-/Verzugszinsen, die mit der Vermietungs-/Verpachtungstätigkeit zusammenhängen | `z37_kz864_prozess_verzugszinsen_person_a` |
| 37 | 865 | Vereinnahmte Prozess- und Verzugszinsen – Ehefrau / Person B, EUR | betrag_eur | bedingt | bei vereinnahmten Prozess-/Verzugszinsen, die mit der Vermietungs-/Verpachtungstätigkeit zusammenhängen | `z37_kz865_prozess_verzugszinsen_person_b` |

## Einkünfte, für die die ermäßigte Besteuerung nach § 34 Abs. 1 EStG anzuwenden ist

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 38 | – | Bezeichnung (In der Anlage V und / oder der Anlage V-Sonstige enthaltene Einkünfte, für die die ermäßigte Besteuerung nach § 34 Abs. 1 EStG anzuwenden ist) | text | bedingt | bei Einkünften mit ermäßigter Besteuerung nach § 34 Abs. 1 EStG (in Anlage V und / oder Anlage V-Sonstige enthalten) | `z38_ermaessigt_34_bezeichnung` |
| 38 | 862 | Einkünfte mit ermäßigter Besteuerung nach § 34 Abs. 1 EStG – Steuerpflichtige Person / Ehemann / Person A, EUR | betrag_eur | bedingt | bei Einkünften mit ermäßigter Besteuerung nach § 34 Abs. 1 EStG (in Anlage V und / oder Anlage V-Sonstige enthalten) | `z38_kz862_ermaessigt_34_person_a` |
| 38 | 863 | Einkünfte mit ermäßigter Besteuerung nach § 34 Abs. 1 EStG – Ehefrau / Person B, EUR | betrag_eur | bedingt | bei Einkünften mit ermäßigter Besteuerung nach § 34 Abs. 1 EStG (in Anlage V und / oder Anlage V-Sonstige enthalten) | `z38_kz863_ermaessigt_34_person_b` |

## Steuerstundungsmodelle

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 39 | – | Bezeichnung (Einkünfte aus Gesellschaften / Gemeinschaften / ähnlichen Modellen i. S. d. § 15b EStG) | text | bedingt | bei Einkünften aus Gesellschaften / Gemeinschaften / ähnlichen Modellen i. S. d. § 15b EStG (laut gesonderter Aufstellung) | `z39_steuerstundungsmodelle_bezeichnung` |
| 39 | – | Einkünfte aus Gesellschaften / Gemeinschaften / ähnlichen Modellen i. S. d. § 15b EStG – Steuerpflichtige Person / Ehemann / Person A, EUR | betrag_eur | bedingt | bei Einkünften aus Gesellschaften / Gemeinschaften / ähnlichen Modellen i. S. d. § 15b EStG (laut gesonderter Aufstellung) | `z39_steuerstundungsmodelle_person_a` |
| 39 | – | Einkünfte aus Gesellschaften / Gemeinschaften / ähnlichen Modellen i. S. d. § 15b EStG – Ehefrau / Person B, EUR | betrag_eur | bedingt | bei Einkünften aus Gesellschaften / Gemeinschaften / ähnlichen Modellen i. S. d. § 15b EStG (laut gesonderter Aufstellung) | `z39_steuerstundungsmodelle_person_b` |
