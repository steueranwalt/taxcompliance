# Einkommensteuer (EStG): Feldkataloge und Erhebungslisten

**Stand:** 2026-12-16

Maschinenlesbare Feldkataloge und Erhebungslisten zu den Vordrucken der Einkommensteuer (Hauptvordrucke, Anlagen, Feststellung, Gewinnermittlung). Die fachliche Dokumentation (Rechtsquellen, Fristen) steht nicht hier, sondern im Katalog; dieser Ordner hält nur die Vordruckebene.

## Die drei Ebenen

1. **Ebene 1 – Katalog:** [`../erklaerungen-katalog.md`](../erklaerungen-katalog.md) ([`.json`](../erklaerungen-katalog.json), [Schema](../erklaerungen-katalog.schema.json)): welche Erklärungen/Anlagen es gibt, wer sie abgibt, Rechtsgrundlage, Abgabeweg.
2. **Ebene 2 – Feldkatalog je Vordruck:** Zeile, Kennzahl, Bezeichnung, Datentyp, Pflicht (`formulardaten-*.md`, `feldkatalog-*.json`, `<formular_id>-<VZ>.schema.json`). Gemeinsames Schema: [`../schemas/erklaerung-feldkatalog.schema.json`](../schemas/erklaerung-feldkatalog.schema.json).
3. **Ebene 3 – Erhebungsliste je Vordruck:** welche Angaben und Belege wir vom Mandanten brauchen (`erhebungsliste-*.json`, `erhebungsliste-*.md`). Gemeinsames Schema: [`../schemas/erklaerung-erhebungsliste.schema.json`](../schemas/erklaerung-erhebungsliste.schema.json). Sie steuert Datenerhebungen wie [`../AO/erfassungs-chat/`](../AO/erfassungs-chat/README.md).

## Ordnerstruktur

```
DE/EStG/<VZ>/<formular_id>/
  README.md
  formulardaten-<formular_id>-<VZ>.md
  feldkatalog-<formular_id>-<VZ>.json
  <formular_id>-<VZ>.schema.json
  erhebungsliste-<formular_id>-<VZ>.json
  erhebungsliste-<formular_id>-<VZ>.md
```

Zeilen und Kennzahlen gelten nur für den jeweiligen Veranlagungszeitraum. Die Feldkataloge beruhen auf amtlichen Vordrucken, Anleitungen, BMF-Schreiben bzw. der ELSTER-Hilfe, **nicht** auf einem ERiC-Paket (`eric_pfad` ist überall `null`, siehe [`../elster/README.md`](../elster/README.md) Abschnitt 3.1).

## Vorhandene Vordrucke (VZ 2025)

Veranlagungszeitraum 2025, Ordner `2025/`.

| Ordner | Vordruck | Felder | davon `verifiziert=false` | Fragen (Erhebungsliste) | Quelle |
|---|---|---|---|---|---|
| [`anlage-aus/`](2025/anlage-aus/README.md) | Anlage AUS – Ausländische Einkünfte und Steuern | 61 | 1 | 14 | amtl. Vordruck, Anleitung, ELSTER-Hilfe |
| [`anlage-aveuer/`](2025/anlage-aveuer/README.md) | Anlage AVEÜR – Anlageverzeichnis / Umlaufvermögen zur EÜR | 96 | 0 | 19 | BMF-Schreiben, Anleitung |
| [`anlage-euer/`](2025/anlage-euer/README.md) | Anlage EÜR – Einnahmenüberschussrechnung (§ 4 Abs. 3 EStG) | 114 | 0 | 59 | BMF-Schreiben, Anleitung |
| [`anlage-fg-s/`](2025/anlage-fg-s/README.md) | Anlage FG-S – Feststellung der Einkünfte aus selbständiger Arbeit | 6 | 1 | 5 | ELSTER-Hilfe |
| [`anlage-sz/`](2025/anlage-sz/README.md) | Anlage SZ – Nicht abziehbare Schuldzinsen (zur EÜR) | 30 | 0 | 8 | BMF-Schreiben, Anleitung |
| [`anlage-v-fewo/`](2025/anlage-v-fewo/README.md) | Anlage V-FeWo – Ferienwohnungen / kurzfristige Vermietung | 52 | 0 | 17 | amtl. Vordruck, Anleitung |
| [`anlage-v-sonstige/`](2025/anlage-v-sonstige/README.md) | Anlage V-Sonstige – Weitere Einkünfte aus Vermietung/Verpachtung | 65 | 0 | 9 | amtl. Vordruck, Anleitung |
| [`anlage-v/`](2025/anlage-v/README.md) | Anlage V – Vermietung/Verpachtung bebauter Grundstücke | 168 | 0 | 38 | amtl. Vordruck, Anleitung |
| [`est1a/`](2025/est1a/README.md) | ESt 1 A – Hauptvordruck, unbeschränkt Steuerpflichtige | 65 | 0 | 22 | amtl. Vordruck, Anleitung |
| [`est1c/`](2025/est1c/README.md) | ESt 1 C – Hauptvordruck, beschränkt Steuerpflichtige | 126 | 2 | 28 | amtl. Vordruck, Anleitung |
| [`est1d/`](2025/est1d/README.md) | ESt 1 D – Gesonderte Feststellung (Einzelunternehmer, mehrere Finanzämter) | 11 | 5 | 5 | ELSTER-Hilfe |
| **Summe** | | **794** | **9** | **224** | |

Zahlen per Skript aus `feldkatalog-*.json` und `erhebungsliste-*.json` ermittelt (Stand 2026-12-16). `verifiziert=false` heißt: Zeile, Kennzahl oder Wortlaut sind nicht am amtlichen Vordruck belegt.

## Neuen Veranlagungszeitraum anlegen

1. Neuen Jahresordner `DE/EStG/<VZ>/` neben dem Vorjahr anlegen; die Ordner `<formular_id>/` nicht vom Vorjahr übernehmen, ohne zu prüfen.
2. Zeilen und Kennzahlen **neu gegen den amtlichen Vordruck des Jahres prüfen** (sie verschieben sich zwischen den Jahren); Felder, die nicht belegt sind, mit `verifiziert=false` führen.
3. Feldkatalog, Schema und Erhebungsliste gegen die gemeinsamen Schemas unter [`../schemas/`](../schemas/erklaerung-feldkatalog.schema.json) validieren.
4. [`../erklaerungen-katalog.md`](../erklaerungen-katalog.md) / [`.json`](../erklaerungen-katalog.json) und [`../elster/erfassungsformulare.json`](../elster/erfassungsformulare.json) nachziehen.

## Bekannte Lücken

- **`anlage-s/`** hat keinen Feldkatalog, kein Schema und keine Erhebungsliste: Das FMS-Druck-PDF der Anlage S 2025 besteht nur aus einer Hinweisseite (Vordrucke für Gewinneinkünfte werden wegen § 25 Abs. 4 EStG nicht mehr bereitgestellt), die ELSTER-Hilfe nennt keine Zeilen oder Kennzahlen. Zeilen und Bezeichnungen werden nicht erfunden; Details: [`2025/anlage-s/README.md`](2025/anlage-s/README.md).
- **`anlage-fg/`** hat keine Datendateien, weil es den Vordruck ab VZ 2025 nicht mehr gibt (laut ELSTER-Hilfe aufgeteilt auf FG-L, FG-G, FG-S, FG-Sonstiges u. a.); nur FG-S ist dokumentiert. Details: [`2025/anlage-fg/README.md`](2025/anlage-fg/README.md).
- Nicht dokumentiert: ESt 1 B, Anlagen FG-L/FG-G/FG-Sonstiges, Anlage N, G, L, KAP, SO u. a. (im Katalog als `geplant` geführt).
- `est1d` und `anlage-fg-s`: der amtliche Vordruck 2025 war nicht auffindbar; Felder stützen sich auf die ELSTER-Hilfe, Kennzahlen und exakter Wortlaut fehlen teilweise.
- Der Katalog enthält weitere ESt-Einträge ohne Ordner; maßgeblich ist [`../erklaerungen-katalog.md`](../erklaerungen-katalog.md).
