# Umsatzsteuer (UStG): Feldkataloge und Erhebungslisten

**Stand:** 2026-12-16

Maschinenlesbare Feldkataloge und Erhebungslisten zu den Vordrucken der Umsatzsteuer (Jahreserklärung und Anlage). Die fachliche Dokumentation (Rechtsquellen, Fristen) steht nicht hier, sondern im Katalog; dieser Ordner hält nur die Vordruckebene.

## Die drei Ebenen

1. **Ebene 1 – Katalog:** [`../erklaerungen-katalog.md`](../erklaerungen-katalog.md) ([`.json`](../erklaerungen-katalog.json), [Schema](../erklaerungen-katalog.schema.json)): welche Erklärungen/Anlagen es gibt, wer sie abgibt, Rechtsgrundlage, Abgabeweg.
2. **Ebene 2 – Feldkatalog je Vordruck:** Zeile, Kennzahl, Bezeichnung, Datentyp, Pflicht (`formulardaten-*.md`, `feldkatalog-*.json`, `<formular_id>-<VZ>.schema.json`). Gemeinsames Schema: [`../schemas/erklaerung-feldkatalog.schema.json`](../schemas/erklaerung-feldkatalog.schema.json).
3. **Ebene 3 – Erhebungsliste je Vordruck:** welche Angaben und Belege wir vom Mandanten brauchen (`erhebungsliste-*.json`, `erhebungsliste-*.md`). Gemeinsames Schema: [`../schemas/erklaerung-erhebungsliste.schema.json`](../schemas/erklaerung-erhebungsliste.schema.json). Sie steuert Datenerhebungen wie [`../AO/erfassungs-chat/`](../AO/erfassungs-chat/README.md).

## Ordnerstruktur

```
DE/UStG/<VZ>/<formular_id>/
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
| [`anlage-un/`](2025/anlage-un/README.md) | Anlage UN – Umsatzsteuererklärung für im Ausland ansässige Unternehmer | 25 | 0 | 9 | BMF-Muster, Anleitung, Gesetz |
| [`ust2a/`](2025/ust2a/README.md) | USt 2 A – Umsatzsteuererklärung | 155 | 0 | 54 | BMF-Muster, Anleitung, Gesetz |
| **Summe** | | **180** | **0** | **63** | |

Zahlen per Skript aus `feldkatalog-*.json` und `erhebungsliste-*.json` ermittelt (Stand 2026-12-16). `verifiziert=false` heißt: Zeile, Kennzahl oder Wortlaut sind nicht am amtlichen Vordruck belegt.

## Neuen Veranlagungszeitraum anlegen

1. Neuen Jahresordner `DE/UStG/<VZ>/` neben dem Vorjahr anlegen; die Ordner `<formular_id>/` nicht vom Vorjahr übernehmen, ohne zu prüfen.
2. Zeilen und Kennzahlen **neu gegen den amtlichen Vordruck des Jahres prüfen** (sie verschieben sich zwischen den Jahren); Felder, die nicht belegt sind, mit `verifiziert=false` führen.
3. Feldkatalog, Schema und Erhebungsliste gegen die gemeinsamen Schemas unter [`../schemas/`](../schemas/erklaerung-feldkatalog.schema.json) validieren.
4. [`../erklaerungen-katalog.md`](../erklaerungen-katalog.md) / [`.json`](../erklaerungen-katalog.json) und [`../elster/erfassungsformulare.json`](../elster/erfassungsformulare.json) nachziehen.

## Bekannte Lücken

- Dokumentiert sind nur USt 2 A (Jahreserklärung) und Anlage UN. Nicht angelegt: Umsatzsteuer-Voranmeldung (`ustva`, USt 1 A), Dauerfristverlängerung (`ust-dauerfrist`), Anlage FV (`anlage-fv-ust`) und weitere Einträge des Katalogs (dort `geplant`).
- Quelle der Zeilen ist das BMF-Muster der Umsatzsteuererklärung 2025 (BMF-Schreiben vom 09.12.2024; Original-URL inzwischen 404, Archivkopie). Eine Abweichung des endgültigen ELSTER-Formulars ist nicht ausgeschlossen.
