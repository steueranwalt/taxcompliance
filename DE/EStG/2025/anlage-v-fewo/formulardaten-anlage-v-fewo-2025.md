# Feldkatalog Anlage V-FeWo 2025

**Stand:** 2026-12-16
**VZ:** 2025

Quelle: amtlicher Vordruck Anlage V-FeWo 2025 (BMF, «September 2025»), Zeilen 1–43; siehe [README](README.md). Der Vordruck trägt keine Kennzahlen. Kanzlei-Metadatum `zuordnung` ist kein Vordruckfeld.

Maschinenlesbar: `feldkatalog-anlage-v-fewo-2025.json` (gleiche Felder).

## Kopf

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 1 | – | Name | text | pflicht |  | `z01_name` |
| 2 | – | Vorname | text | pflicht |  | `z02_vorname` |
| 3 | – | Steuernummer | steuernummer | pflicht |  | `z03_steuernummer` |
| 3 | – | lfd. Nr. der Anlage | ganzzahl | bedingt | bei mehreren Anlagen V-FeWo | `z03_lfd_nr_anlage` |

## 1. Ferienwohnung / kurzfristig vermietete Wohnung

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 4 | – | zur Anlage V mit der laufenden Nummer | ganzzahl | bedingt | mindestens eine Ferienwohnung/kurzfristige Vermietung Hinweis: Anleitung: «stets» die lfd. Nr. der zugehörigen Anlage V angeben | `z04_lfd_nr_anlage_v` |
| 5 | – | Aktenzeichen laut Grundsteuermessbescheid (ohne Sonderzeichen) – bisher Einheitswert-Aktenzeichen – | text | bedingt | mindestens eine Ferienwohnung/kurzfristige Vermietung Hinweis: Anleitung: «stets» anzugeben | `z05_aktenzeichen_grundsteuermessbescheid` |
| 6 | – | ggf. nähere Bezeichnung der Ferienwohnung / kurzfristigen Vermietung | text | optional |  | `z06_bezeichnung` |
| 7 | – | Wohnfläche (in m²) | dezimal | bedingt | mindestens eine Ferienwohnung/kurzfristige Vermietung Hinweis: Anleitung: Fläche, die auf an wechselnde Feriengäste vermietete Fläche bzw. kurzfristig vermieteten Wohnraum entfällt; Zahlenformat nicht belegt | `z07_wohnflaeche_m2` |
| 8 | – | Wurde die Wohnung im Jahr 2025 auch selbst genutzt (hierzu zählt auch die unentgeltliche Überlassung an Dritte) und / oder war eine Selbstnutzung vorbehalten? (1 = Ja / 2 = Nein) | ja_nein | bedingt | mindestens eine Ferienwohnung/kurzfristige Vermietung | `z08_selbstnutzung_2025` |
| 9 | – | Tage der Selbstnutzung (Anzahl) | anzahl | bedingt | wenn die Wohnung selbst genutzt/unentgeltlich überlassen wurde oder Selbstnutzung vorbehalten war | `z09_tage_selbstnutzung` |
| 9 | – | Vermietungstage (Anzahl) | anzahl | bedingt | wenn die Wohnung selbst genutzt/unentgeltlich überlassen wurde oder Selbstnutzung vorbehalten war | `z09_vermietungstage` |
| 9 | – | Leerstandstage (Anzahl) | anzahl | bedingt | wenn die Wohnung selbst genutzt/unentgeltlich überlassen wurde oder Selbstnutzung vorbehalten war | `z09_leerstandstage` |
| 10 | – | Ortsübliche Vermietungstage (Anzahl) (Falls die Wohnung ausschließlich an wechselnde Feriengäste vermietet und in der übrigen Zeit hierfür bereit gehalten wurde) | anzahl | bedingt | nur bei ausschließlicher Vermietung an wechselnde Feriengäste (keine Selbstnutzung) | `z10_ortsuebliche_vermietungstage` |
| 11 | – | Wurde die Vermietung einem nicht nahe stehenden Vermittler (z. B. überregionaler Reiseveranstalter, Kurverwaltung) übertragen und ist eine Eigennutzung vertraglich für das gesamte Jahr ausgeschlossen? (1 = Ja / 2 = Nein) | ja_nein | bedingt | nur bei ausschließlicher Vermietung an wechselnde Feriengäste (keine Selbstnutzung) | `z11_vermittler_eigennutzung_ausgeschlossen` |
| 12 | – | Befindet sich die Ferienwohnung in Ihrem ansonsten selbst genutzten Zwei- oder Mehrfamilienhaus oder in unmittelbarer Nähe zur selbst genutzten Wohnung? (1 = Ja / 2 = Nein) | ja_nein | bedingt | nur bei ausschließlicher Vermietung an wechselnde Feriengäste (keine Selbstnutzung) | `z12_naehe_selbst_genutzte_wohnung` |
| 13 | – | Befindet sich die Ferienwohnung in einem Ort, in dem sich eine oder weitere eigene Ferienwohnungen befinden, welche selbst genutzt wurden? (1 = Ja / 2 = Nein) | ja_nein | bedingt | nur bei ausschließlicher Vermietung an wechselnde Feriengäste (keine Selbstnutzung) | `z13_ort_mit_weiteren_selbst_genutzten_fewo` |

## 2. Ferienwohnung / kurzfristig vermietete Wohnung

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 14 | – | zur Anlage V mit der laufenden Nummer | ganzzahl | bedingt | für jede vorhandene Ferienwohnung/kurzfristig vermietete Wohnung Hinweis: Anleitung: «stets» die lfd. Nr. der zugehörigen Anlage V angeben | `z14_lfd_nr_anlage_v` |
| 15 | – | Aktenzeichen laut Grundsteuermessbescheid (ohne Sonderzeichen) – bisher Einheitswert-Aktenzeichen – | text | bedingt | für jede vorhandene Ferienwohnung/kurzfristig vermietete Wohnung Hinweis: Anleitung: «stets» anzugeben | `z15_aktenzeichen_grundsteuermessbescheid` |
| 16 | – | ggf. nähere Bezeichnung der Ferienwohnung / kurzfristigen Vermietung | text | optional |  | `z16_bezeichnung` |
| 17 | – | Wohnfläche (in m²) | dezimal | bedingt | für jede vorhandene Ferienwohnung/kurzfristig vermietete Wohnung Hinweis: Anleitung: Fläche, die auf an wechselnde Feriengäste vermietete Fläche bzw. kurzfristig vermieteten Wohnraum entfällt; Zahlenformat nicht belegt | `z17_wohnflaeche_m2` |
| 18 | – | Wurde die Wohnung im Jahr 2025 auch selbst genutzt (hierzu zählt auch die unentgeltliche Überlassung an Dritte) und / oder war eine Selbstnutzung vorbehalten? (1 = Ja / 2 = Nein) | ja_nein | bedingt | für jede vorhandene Ferienwohnung/kurzfristig vermietete Wohnung | `z18_selbstnutzung_2025` |
| 19 | – | Tage der Selbstnutzung (Anzahl) | anzahl | bedingt | wenn die Wohnung selbst genutzt/unentgeltlich überlassen wurde oder Selbstnutzung vorbehalten war | `z19_tage_selbstnutzung` |
| 19 | – | Vermietungstage (Anzahl) | anzahl | bedingt | wenn die Wohnung selbst genutzt/unentgeltlich überlassen wurde oder Selbstnutzung vorbehalten war | `z19_vermietungstage` |
| 19 | – | Leerstandstage (Anzahl) | anzahl | bedingt | wenn die Wohnung selbst genutzt/unentgeltlich überlassen wurde oder Selbstnutzung vorbehalten war | `z19_leerstandstage` |
| 20 | – | Ortsübliche Vermietungstage (Anzahl) (Falls die Wohnung ausschließlich an wechselnde Feriengäste vermietet und in der übrigen Zeit hierfür bereit gehalten wurde) | anzahl | bedingt | nur bei ausschließlicher Vermietung an wechselnde Feriengäste (keine Selbstnutzung) | `z20_ortsuebliche_vermietungstage` |
| 21 | – | Wurde die Vermietung einem nicht nahe stehenden Vermittler (z. B. überregionaler Reiseveranstalter, Kurverwaltung) übertragen und ist eine Eigennutzung vertraglich für das gesamte Jahr ausgeschlossen? (1 = Ja / 2 = Nein) | ja_nein | bedingt | nur bei ausschließlicher Vermietung an wechselnde Feriengäste (keine Selbstnutzung) | `z21_vermittler_eigennutzung_ausgeschlossen` |
| 22 | – | Befindet sich die Ferienwohnung in Ihrem ansonsten selbst genutzten Zwei- oder Mehrfamilienhaus oder in unmittelbarer Nähe zur selbst genutzten Wohnung? (1 = Ja / 2 = Nein) | ja_nein | bedingt | nur bei ausschließlicher Vermietung an wechselnde Feriengäste (keine Selbstnutzung) | `z22_naehe_selbst_genutzte_wohnung` |
| 23 | – | Befindet sich die Ferienwohnung in einem Ort, in dem sich eine oder weitere eigene Ferienwohnungen befinden, welche selbst genutzt wurden? (1 = Ja / 2 = Nein) | ja_nein | bedingt | nur bei ausschließlicher Vermietung an wechselnde Feriengäste (keine Selbstnutzung) | `z23_ort_mit_weiteren_selbst_genutzten_fewo` |

## 3. Ferienwohnung / kurzfristig vermietete Wohnung

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 24 | – | zur Anlage V mit der laufenden Nummer | ganzzahl | bedingt | für jede vorhandene Ferienwohnung/kurzfristig vermietete Wohnung Hinweis: Anleitung: «stets» die lfd. Nr. der zugehörigen Anlage V angeben | `z24_lfd_nr_anlage_v` |
| 25 | – | Aktenzeichen laut Grundsteuermessbescheid (ohne Sonderzeichen) – bisher Einheitswert-Aktenzeichen – | text | bedingt | für jede vorhandene Ferienwohnung/kurzfristig vermietete Wohnung Hinweis: Anleitung: «stets» anzugeben | `z25_aktenzeichen_grundsteuermessbescheid` |
| 26 | – | ggf. nähere Bezeichnung der Ferienwohnung / kurzfristigen Vermietung | text | optional |  | `z26_bezeichnung` |
| 27 | – | Wohnfläche (in m²) | dezimal | bedingt | für jede vorhandene Ferienwohnung/kurzfristig vermietete Wohnung Hinweis: Anleitung: Fläche, die auf an wechselnde Feriengäste vermietete Fläche bzw. kurzfristig vermieteten Wohnraum entfällt; Zahlenformat nicht belegt | `z27_wohnflaeche_m2` |
| 28 | – | Wurde die Wohnung im Jahr 2025 auch selbst genutzt (hierzu zählt auch die unentgeltliche Überlassung an Dritte) und / oder war eine Selbstnutzung vorbehalten? (1 = Ja / 2 = Nein) | ja_nein | bedingt | für jede vorhandene Ferienwohnung/kurzfristig vermietete Wohnung | `z28_selbstnutzung_2025` |
| 29 | – | Tage der Selbstnutzung (Anzahl) | anzahl | bedingt | wenn die Wohnung selbst genutzt/unentgeltlich überlassen wurde oder Selbstnutzung vorbehalten war | `z29_tage_selbstnutzung` |
| 29 | – | Vermietungstage (Anzahl) | anzahl | bedingt | wenn die Wohnung selbst genutzt/unentgeltlich überlassen wurde oder Selbstnutzung vorbehalten war | `z29_vermietungstage` |
| 29 | – | Leerstandstage (Anzahl) | anzahl | bedingt | wenn die Wohnung selbst genutzt/unentgeltlich überlassen wurde oder Selbstnutzung vorbehalten war | `z29_leerstandstage` |
| 30 | – | Ortsübliche Vermietungstage (Anzahl) (Falls die Wohnung ausschließlich an wechselnde Feriengäste vermietet und in der übrigen Zeit hierfür bereit gehalten wurde) | anzahl | bedingt | nur bei ausschließlicher Vermietung an wechselnde Feriengäste (keine Selbstnutzung) | `z30_ortsuebliche_vermietungstage` |
| 31 | – | Wurde die Vermietung einem nicht nahe stehenden Vermittler (z. B. überregionaler Reiseveranstalter, Kurverwaltung) übertragen und ist eine Eigennutzung vertraglich für das gesamte Jahr ausgeschlossen? (1 = Ja / 2 = Nein) | ja_nein | bedingt | nur bei ausschließlicher Vermietung an wechselnde Feriengäste (keine Selbstnutzung) | `z31_vermittler_eigennutzung_ausgeschlossen` |
| 32 | – | Befindet sich die Ferienwohnung in Ihrem ansonsten selbst genutzten Zwei- oder Mehrfamilienhaus oder in unmittelbarer Nähe zur selbst genutzten Wohnung? (1 = Ja / 2 = Nein) | ja_nein | bedingt | nur bei ausschließlicher Vermietung an wechselnde Feriengäste (keine Selbstnutzung) | `z32_naehe_selbst_genutzte_wohnung` |
| 33 | – | Befindet sich die Ferienwohnung in einem Ort, in dem sich eine oder weitere eigene Ferienwohnungen befinden, welche selbst genutzt wurden? (1 = Ja / 2 = Nein) | ja_nein | bedingt | nur bei ausschließlicher Vermietung an wechselnde Feriengäste (keine Selbstnutzung) | `z33_ort_mit_weiteren_selbst_genutzten_fewo` |

## 4. Ferienwohnung / kurzfristig vermietete Wohnung

| Zeile | Kz | Bezeichnung (wortgetreu) | Datentyp | Pflicht | Bedingung | Feld-ID |
|---|---|---|---|---|---|---|
| 34 | – | zur Anlage V mit der laufenden Nummer | ganzzahl | bedingt | für jede vorhandene Ferienwohnung/kurzfristig vermietete Wohnung Hinweis: Anleitung: «stets» die lfd. Nr. der zugehörigen Anlage V angeben | `z34_lfd_nr_anlage_v` |
| 35 | – | Aktenzeichen laut Grundsteuermessbescheid (ohne Sonderzeichen) – bisher Einheitswert-Aktenzeichen – | text | bedingt | für jede vorhandene Ferienwohnung/kurzfristig vermietete Wohnung Hinweis: Anleitung: «stets» anzugeben | `z35_aktenzeichen_grundsteuermessbescheid` |
| 36 | – | ggf. nähere Bezeichnung der Ferienwohnung / kurzfristigen Vermietung | text | optional |  | `z36_bezeichnung` |
| 37 | – | Wohnfläche (in m²) | dezimal | bedingt | für jede vorhandene Ferienwohnung/kurzfristig vermietete Wohnung Hinweis: Anleitung: Fläche, die auf an wechselnde Feriengäste vermietete Fläche bzw. kurzfristig vermieteten Wohnraum entfällt; Zahlenformat nicht belegt | `z37_wohnflaeche_m2` |
| 38 | – | Wurde die Wohnung im Jahr 2025 auch selbst genutzt (hierzu zählt auch die unentgeltliche Überlassung an Dritte) und / oder war eine Selbstnutzung vorbehalten? (1 = Ja / 2 = Nein) | ja_nein | bedingt | für jede vorhandene Ferienwohnung/kurzfristig vermietete Wohnung | `z38_selbstnutzung_2025` |
| 39 | – | Tage der Selbstnutzung (Anzahl) | anzahl | bedingt | wenn die Wohnung selbst genutzt/unentgeltlich überlassen wurde oder Selbstnutzung vorbehalten war | `z39_tage_selbstnutzung` |
| 39 | – | Vermietungstage (Anzahl) | anzahl | bedingt | wenn die Wohnung selbst genutzt/unentgeltlich überlassen wurde oder Selbstnutzung vorbehalten war | `z39_vermietungstage` |
| 39 | – | Leerstandstage (Anzahl) | anzahl | bedingt | wenn die Wohnung selbst genutzt/unentgeltlich überlassen wurde oder Selbstnutzung vorbehalten war | `z39_leerstandstage` |
| 40 | – | Ortsübliche Vermietungstage (Anzahl) (Falls die Wohnung ausschließlich an wechselnde Feriengäste vermietet und in der übrigen Zeit hierfür bereit gehalten wurde) | anzahl | bedingt | nur bei ausschließlicher Vermietung an wechselnde Feriengäste (keine Selbstnutzung) | `z40_ortsuebliche_vermietungstage` |
| 41 | – | Wurde die Vermietung einem nicht nahe stehenden Vermittler (z. B. überregionaler Reiseveranstalter, Kurverwaltung) übertragen und ist eine Eigennutzung vertraglich für das gesamte Jahr ausgeschlossen? (1 = Ja / 2 = Nein) | ja_nein | bedingt | nur bei ausschließlicher Vermietung an wechselnde Feriengäste (keine Selbstnutzung) | `z41_vermittler_eigennutzung_ausgeschlossen` |
| 42 | – | Befindet sich die Ferienwohnung in Ihrem ansonsten selbst genutzten Zwei- oder Mehrfamilienhaus oder in unmittelbarer Nähe zur selbst genutzten Wohnung? (1 = Ja / 2 = Nein) | ja_nein | bedingt | nur bei ausschließlicher Vermietung an wechselnde Feriengäste (keine Selbstnutzung) | `z42_naehe_selbst_genutzte_wohnung` |
| 43 | – | Befindet sich die Ferienwohnung in einem Ort, in dem sich eine oder weitere eigene Ferienwohnungen befinden, welche selbst genutzt wurden? (1 = Ja / 2 = Nein) | ja_nein | bedingt | nur bei ausschließlicher Vermietung an wechselnde Feriengäste (keine Selbstnutzung) | `z43_ort_mit_weiteren_selbst_genutzten_fewo` |
