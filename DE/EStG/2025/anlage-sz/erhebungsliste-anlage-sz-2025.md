# Erhebungsliste Anlage SZ 2025

**Stand:** 2026-12-16
**VZ:** 2025
**Maschinenlesbar:** [erhebungsliste-anlage-sz-2025.json](erhebungsliste-anlage-sz-2025.json) · Feldkatalog: [formulardaten-anlage-sz-2025.md](formulardaten-anlage-sz-2025.md)


## Stammdaten

- **Wie lautet Ihr Name und Vorname, die (Betriebs-)Steuernummer und – falls vorhanden – die Wirtschafts-Identifikationsnummer? (wie in der Anlage EÜR)** (pflicht)
  - Belege: Steuerbescheid, Anlage EÜR
  - Felder: z01_name, z02_vorname, z03_steuernummer, z04_wirtschafts_idnr

## Notwendigkeit der Anlage SZ

- **Haben Sie 2025 betriebliche Schuldzinsen (ohne Zinsen für Darlehen zur Anschaffung/Herstellung von Anlagevermögen) von mehr als 2.050 EUR gezahlt?** (pflicht)
  - Erläuterung: Nur wenn ja, ist die Anlage SZ auszufüllen. Die Frage steuert den Gesprächsverlauf und speist kein Feld unmittelbar.
  - Belege: Zinsbescheinigungen der Bank, Kontoauszüge, Darlehensverträge, Anlage EÜR Zeile 56
  - Felder: –

## Vorjahreswerte

- **Liegt die Anlage SZ des Vorjahres (VZ 2024) vor? Bitte nennen Sie die Werte aus den Zeilen 17 (kumulierte Über-/Unterentnahmen), 20 (kumulierte Entnahmen) und 23 (kumulierte Einlagen).** (bedingt: Nur wenn Anlage SZ nach Schwelle erforderlich)
  - Erläuterung: Wurde im Vorjahr keine Anlage SZ übermittelt, müssen die Werte aus früheren Jahren ermittelt werden.
  - Belege: Anlage SZ des Vorjahres, Einkommensteuererklärung des Vorjahres
  - Felder: z16_kz315_ueber_unterentnahme_vorjahre, z19_kz325_entnahmen_vorjahre, z22_kz335_einlagen_vorjahre

## Gewinnkorrekturen für § 4 Abs. 4a EStG

- **Hatten Sie 2025 steuerfreie Gewinne, die nicht in der Anlage EÜR enthalten sind (z. B. steuerfreie Veräußerungsgewinne)?** (bedingt: Nur wenn vorhanden)
  - Belege: Veräußerungsverträge, Bescheide/Bescheinigungen
  - Felder: z07_kz151_steuerfreie_gewinne
- **Welche nicht abziehbaren Betriebsausgaben (z. B. Geschenke, Bewirtung, Fahrten Wohnung–Betrieb) sind in Ihrer Anlage EÜR enthalten?** (bedingt: Nur wenn nicht abziehbare Betriebsausgaben vorhanden)
  - Belege: Anlage EÜR (Zeilen 62–67, 72–74)
  - Felder: z08_kz152_nicht_abziehbare_betriebsausgaben
- **Haben Sie Gewinn-/Verlustanteile aus vermögensverwaltenden Personengesellschaften oder Ergebnisanteile aus Kostenträgergemeinschaften im Betrieb erfasst?** (bedingt: Nur bei solchen Beteiligungen)
  - Belege: Feststellungsbescheid der Gesellschaft, Anlage EÜR Zeile 91
  - Felder: z09_kz153_beteiligungsergebnisse
- **Haben Sie den Betrieb (teilweise) veräußert/aufgegeben oder die Gewinnermittlungsart gewechselt? Welcher Gewinn bzw. Verlust entstand, welche Hinzu-/Abrechnungen?** (bedingt: Nur bei Veräußerung/Aufgabe/Wechsel der Gewinnermittlungsart)
  - Belege: Veräußerungs-/Aufgabeabrechnung, Übergangsrechnung, Anlage EÜR Zeile 89
  - Felder: z10_kz154_veraeusserungsgewinn_wechsel

## Schuldzinsen

- **Sind in anderen Zeilen als „Übrige Schuldzinsen“ (Z. 56 der Anlage EÜR) weitere abziehbare übrige Schuldzinsen enthalten, oder wurden Zinsen z. B. wegen Teilabzugsverbot gekürzt?** (bedingt: Nur wenn Korrekturen erforderlich sind)
  - Erläuterung: Die übrigen Schuldzinsen selbst werden aus der Anlage EÜR (Zeile 56) übernommen.
  - Belege: Zinsbescheinigungen, Darlehensverträge, Berechnung zum Teilabzugsverbot
  - Felder: z27_kz405_korrekturbetrag_schuldzinsen
