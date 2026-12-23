# FAR Stufe 1: Fachmodell, Pflichtdaten und Datenbeschaffung

Dieses Dokument ergänzt `far-gestaltungsfall-fachwissen.md` um das Fachmodell, das die technische Pipeline (Repo `steuerkanzlei`) und der Qualitätsstandard (Repo `qm`) voraussetzen. Es beantwortet die Frage: Welches Fachwissen ist auf einen Sachverhalt, ein FAR-Inventar und die Datenbeschaffung anzuwenden? Stand: 23.12.2026 (T-156, Umsetzung T-155 Stufe 1; abgeglichen und gehärtet in T-158). Standards: Redaktionsstandard `2026-12-20.1`, Projektstart-Standard `2026-12-20.1`, Sachverhalt `oitax-facts-1.0`, Validator-Gate `t154-gate-1.0`.

Alle Beispiele sind synthetisch: Alpha AG (CH, Principal), Beta GmbH (DE, Routine-Dienstleister), Mandat 90001-1. Normverweise sind Arbeitsverweise; wo eine Fundstelle nicht geprüft ist, steht `[nicht verifiziert]`.

## 1. Sechs-Ebenen-Sachverhalt (`oitax-facts-1.0`)

Der Sachverhalt wird fachlich in sechs Ebenen gegliedert. Technisch bildet `oitax-facts-1.0` diese Ebenen in vier Blöcken ab (Ziel und Scope, Varianten und Optionen, Ist-Tatsachen, Soll-Parameter). Fehlende Angaben sind `null` und werden nie geschätzt. Jede Tatsache trägt Ebene (`ist`, `planung`, `entscheidung`, `option`), Quellenstatus (`primaerbeleg`, `mandantenangabe`, `widerspruechlich`, `fehlend`) und Fundstelle `[Dateiname, S. X]`.

| Ebene | Gegenstand | Fachliche Pflichtinhalte |
|---|---|---|
| 1 | Konzern-, Beteiligungs- und Stammdatenstruktur | Gesellschaften, Rechtsformen, Gründungsstand, Beteiligungsquoten, Steuerstatus |
| 2 | Geschäftsmodell, Endkundenmarkt, Wertschöpfungskette | Endkundenleistung streng getrennt von der IC-Leistung, Kundenverträge, Preismodell |
| 3 | Leistungs- und Transaktionskatalog | Vollständige Liste `IC-01` ff. mit Parent/Child-Struktur (z. B. `IC-04` mit `IC-04a`, `IC-04b`), Status (`aktiv`, `soll_schnittstelle`, `inaktiv`), Bearbeitungstiefe |
| 4 | Funktionen, Risiken, Vermögenswerte und Substanz | Ist und Soll getrennt, FTE, Einsatztage, Aussendienst, Risikotragfähigkeit nach Eigenkapital und Liquidität |
| 5 | Immaterielle Werte und DEMPE | Inhaberschaft, Entwicklung, Verbesserung, Erhaltung, Schutz, Verwertung; historisches Ist und geplantes Soll für § 1 Abs. 3b und 3c AStG |
| 6 | Governance, Entscheidungsbefugnisse, Nachweise | Entscheidungsmatrix mit Belegen (Ist) gegenüber geplanter Governance vor Gründung (Soll), Vertragsstand, Buchungs- und Dokumentationsprozesse |

Beispiel (synthetisch): Die Beta GmbH ist in Gründung, ihre Rolle ist im Ist `null`. Im Soll ist sie Routine-Dienstleisterin der Alpha AG. Beide Zustände stehen getrennt, die Soll-Rolle wird nicht als Ist ausgegeben.

## 2. Vierzehnstufiger Soll-Prozess

Der Soll-Prozess beschreibt den durchgängigen operativen Ablauf eines Principal/Routine-Modells. Er dient als Prozess-Mapping für die FAR-Analyse: Jede Funktion und jedes Risiko wird einem Schritt und einer Gesellschaft zugeordnet.

1. Markt- und Produktstrategie (Principal)
2. Preis- und Angebotsfreigabe (Principal)
3. Endkundenakquisition und Lead-Qualifizierung
4. Endkundenvertragsabschluss (zwingend im Namen und auf Rechnung des Principal)
5. Auftrags- und Ressourcensteuerung (Principal)
6. Operativer Leistungsabruf an die Routine-Gesellschaft (IC-Auftrag)
7. Leistungserbringung sowie Zeit- und Kostenerfassung (Routine-Gesellschaft)
8. Qualitäts- und Abnahmekontrolle (Principal)
9. Endkundenfakturierung und Forderungsmanagement (Principal)
10. Segmentierte Kostenbasis-Ermittlung inklusive Trennung echter Durchlaufkosten (Routine-Gesellschaft)
11. IC-Abrechnung nach vereinbarter Methode (monatlich oder quartalsweise)
12. Zahlungsfluss und Verbuchung in beiden Finanzbuchhaltungen
13. Jährliche Soll-Ist-Abweichungsanalyse und Year-End-Adjustment, falls vertraglich vorgesehen
14. Laufende Nachweis- und Dokumentationsablage (§ 90 Abs. 3 AO, GAufzV, Schweizer Belegpflichten)

### Abbildung auf den 8-Phasen-Ablauf (Arbeitskonvention T-158)

Der Soll-Prozess beschreibt den Ablauf beim Mandanten; die acht Phasen des Mandatsprozesses (Repo `qm`, Phase 0 bis 7, mit 3A und 3B) beschreiben die Bearbeitung des Mandats. Die Tabelle zeigt, in welchen Phasen ein Schritt fachlich bearbeitet wird. Jeder Schritt kommt in mindestens einer Phase vor.

| Schritt | Phasen | Schritt | Phasen |
|---|---|---|---|
| 1 | 1, 2, 4, 5 | 8 | 1, 2, 4, 5 |
| 2 | 1, 2, 4, 5 | 9 | 1, 2, 4, 5 |
| 3 | 1, 2, 4, 5 | 10 | 1, 3A, 4, 5 |
| 4 | 1, 2, 3B, 4, 5 | 11 | 1, 3A, 4, 5 |
| 5 | 1, 2, 4, 5 | 12 | 1, 3A, 3B, 4, 5 |
| 6 | 1, 2, 3B, 4, 5 | 13 | 1, 3A, 4, 5, 7 |
| 7 | 1, 2, 4, 5 | 14 | 1, 3B, 4, 5, 7 |

Phase 0 bearbeitet keinen Schritt (der Scope legt fest, welche Schritte relevant sind). Phase 6 prüft nur die vom Delta betroffenen Schritte. Phase 1 erfasst alle 14 Schritte im Sachverhalt, Phase 2 ordnet die Schritte 1 bis 9 den Funktionen und Risiken zu, Phase 3A bearbeitet die Schritte 10 bis 13 (Kostenbasis, Abrechnung, Abweichungsanalyse), Phase 3B die Schritte 4, 6, 12 und 14 (Abschlussvollmacht und Betriebsstätte, IC-Vertrag, Verbuchung, Dokumentation).

Beispiel (synthetisch): Schliesst die Beta GmbH in Schritt 4 Endkundenverträge im eigenen Namen ab, ist das Routine-Profil nicht mehr haltbar. Das ist ein Revisionstrigger nach Abschnitt 4.

## 3. Quantifiziertes FAR-Inventar (Evidenzgrade E0 bis E4)

Jede Funktion, jedes Risiko und jedes Wirtschaftsgut wird getrennt nach Ist und Soll erfasst und quantifiziert.

- **Splits:** Funktionen und Risiken mit `contractualPct` und `actualPct`, Wirtschaftsgüter mit `ownerPct` und `devPct`. Jede Summe beträgt zwingend 100 %.
- **Risiken:** Bewertung nach Kontrolle über das Risiko und nach finanzieller Kapazität (OECD-Verrechnungspreisleitlinien 2022, Kapitel I).
- **Evidenzgrade:**

| Grad | Bedeutung |
|---|---|
| E0 | unbelegt |
| E1 | Behauptung des Mandanten ohne Beleg |
| E2 | Beleg liegt vor, nicht abgeglichen |
| E3 | Primärbeleg liegt vor und ist plausibilisiert |
| E4 | geprüfter Primärbeleg mit Abgleich zu Finanzbuchhaltung oder Vertrag |

Die Zwischenstufen E1 bis E3 sind eine Arbeitskonvention dieses Dokuments; verbindlich definiert sind E0 (unbelegt) und E4 (geprüfter Primärbeleg plus Finanzbuchhaltung oder Vertrag). Ein Befund mit Grad E0 oder E1 darf im Gutachten nicht als Tatsache erscheinen, sondern nur als offene Lücke oder Annahme.

Die Bündelungsprüfung ist bei zusammengesetzten Kerntransaktionen (z. B. `IC-01`) ausdrücklich vorzunehmen (OECD-Verrechnungspreisleitlinien 2022, Rz. 3.9). Transaktionen mittlerer Wesentlichkeit, etwa Corporate- und HQ-Support-Services, werden namentlich genannt und als nicht Gegenstand abgegrenzt, sofern nicht beauftragt.

## 4. Revisionsbedingungen für die Methodenwahl

Jede gewählte Verrechnungspreismethode erhält ausdrückliche Revisionsbedingungen. Tritt eine davon ein, ist die Methode zwingend neu zu prüfen und die betroffene Würdigung wiederzueröffnen.

- Übernahme einer eigenen Vertriebs- oder Abschlussvollmacht durch die Routine-Gesellschaft
- Aufbau eigener DEMPE-Funktionen oder eigener kundenspezifischer Methodik bei der Routine-Gesellschaft
- Überschreiten der Dokumentationsschwellen nach § 6 GAufzV [nicht verifiziert: genaue Schwellenwerte vor Verwendung prüfen]
- Wesentliche Verschiebung des Kosten- oder FTE-Verhältnisses um mehr als 30 % gegenüber dem Plan
- Änderung der Finanzierungs- oder Risikotragfähigkeit

Beispiel (synthetisch): Für die Beta GmbH als Routine-Dienstleisterin der Alpha AG ist eine kostenbasierte Methode (Net Cost Plus, TNMM) ein Methodenkandidat. Weicht die Ist-FTE der Beta GmbH um mehr als 30 % vom Plan ab, ist die Methodenwahl neu zu prüfen. Eine Aufschlagsspanne ohne Datenbankstudie ist nur als indikativ zu bezeichnen.

## 5. Sechsteiliger Pflichtdaten-Katalog (TP-Hub und jede TP-Mandatssite)

| Nr. | Teil | Inhalt |
|---|---|---|
| 1 | Mandats- und Auftragsstammdaten | Mandats- und Projektnummer, MOCO-Instanz (HH oder ZH), Arbeitsphase (`konzept`, `policy`, `dokumentation`, `bp`), betroffene Rechtsordnungen (ISO-3166-Alpha-2 oder `EU`, nicht nur `CH` und `DE`), verknüpfte Artefaktversionen, sachliches Gestaltungsziel, Varianten-Scope inklusive Betriebsstätten-Prüfoption |
| 2 | Konzern-, Schwellenwert- und Finanzdaten | Umsätze und konzerninterne Transaktionsvolumina für die Dokumentationspflichten (§ 90 Abs. 3 AO, § 6 GAufzV), Eigenkapital und Liquidität je Gesellschaft, segmentierte Kostenbasis mit Markierung potenzieller Durchlaufkosten |
| 3 | Rollen, Substanz und Governance | Ist und Soll getrennt und ohne Doppelrollen je Leistungsbeziehung, FTE, Einsatztage, Aussendienst-Anteil, Kompetenzmatrix nach Ist-Nachweis und Soll vor Gründung |
| 4 | Verbindlicher IC-Transaktionskatalog | Vollständige Liste mit Status und Bearbeitungstiefe, Register für interne Drittrechnungen und Vergleichsbelege, Abgrenzung Endkundenvertrag und IC-Leistung |
| 5 | Historische Ist-FAR und DEMPE- und IP-Register | Inhaberschaft, historische und geplante DEMPE-Beiträge, Entscheidungsstatus (`offen`, `pruefungsbeduerftig`, `beschlossen`) für Funktionsverlagerung und Exit Tax (§ 1 Abs. 3b und 3c AStG) |
| 6 | Strikte Ablagetrennung auf der Mandatssite | Steuerungsdateien (Register, Arbeitsaufträge `WP-NNN.md`) in `Arbeitspapiere/00_Projektsteuerung/`, Primärbelege in `Handakte/`, bereinigter Sachverhalt und JSON-Datenmodell in `Arbeitspapiere/01_Sachverhalt/`, FAR- und Fachwürdigungs-JSON in `Arbeitspapiere/02_Fachwuerdigung/`, Gutachten-Entwürfe in `Arbeitspapiere/03_Gutachten/`, unabhängige Gegenprüfung in `Arbeitspapiere/04_Audit/` |

## 6. Zweistufige Datenbeschaffung (Finanzdaten)

| Stufe | Einsatzzweck | Datenquellen |
|---|---|---|
| 1 (Konzeptphase) | Gestaltungsentwurf, Rollen- und Methodenkonzept, indikative Bandbreite | Jahresabschlüsse der letzten zwei Jahre, aktuelle BWA oder Summen- und Saldenliste, Plan-GuV für ein bis drei Jahre (bei Neugründungen inklusive geplanter FTE und Einsatztage), bestehende IC-, Kredit- und IP-Verträge, Muster-Endkundenverträge, zwei bis drei Drittrechnungen für die interne Vergleichspreisprüfung |
| 2 (belastbare Kostenbasis, Policy, Betriebsprüfungsfestigkeit) | Exakte Kostenbasis-Segmentierung, Durchlaufkosten-Nachweis, Schwellenwertprüfung (§ 90 Abs. 3 AO, § 6 GAufzV), betriebsprüfungsfeste Dokumentation | Maschinenlesbare Exporte der Finanzbuchhaltung bestehender Gesellschaften. **DE:** GDPdU- bzw. GoBD-Export (`index.xml`, Buchungsstapel, Sachkonten). **CH:** MWST-Prüfungsexport (Buchungsjournal, Kontenplan). Technische Verarbeitung im Repo `steuerkanzlei` (`fibu-datenpipeline/`). |

Die Stufe 1 genügt für das Konzept-Gutachten mit indikativen Werten. Aussagen zur Kostenbasis, zu Durchlaufkosten und zu Schwellenwerten stehen bis zur Stufe 2 unter Vorbehalt und sind im Gutachten als offene Lücke auszuweisen.

## 7. CH-Hub-Mandatssite und fünf strukturierte SharePoint-Listen

Jede TP-Mandatssite nutzt die einheitliche Grundstruktur des CH-Hubs: `Handakte`, `Arbeitspapiere`, `Wiki` (pseudonymisierte `.md`-Dateien) sowie `projekt.yaml`. Es gibt keinen Sonder-Site-Typ. Die TP-Erweiterung besteht ausschliesslich aus fünf strukturierten Listen. Spaltennamen sind ASCII-kompatibel zum Listenschema im Repo `steuerkanzlei`.

| Liste | Zweck | Zentrale Pflichtspalten |
|---|---|---|
| 1. Gesellschaften & Rollen | Stammdaten, Substanz, Risikotragfähigkeit | `EntityID`, `Firma`, `Land`, `Rechtsform`, `Gruendungsstatus`, `Zustand` (Ist oder Soll), `Rolle`, `FTE`, `EinsatztageAussendienst`, `Umsatz`, `Eigenkapital`, `Liquiditaet`, `Waehrung`, `Quelle` |
| 2. IC-Transaktionen | Verbindlicher Transaktionskatalog | `TransaktionID`, `ParentID`, `Bezeichnung`, `LeistenderID`, `EmpfaengerID`, `Status`, `Wesentlichkeit`, `Bearbeitungstiefe`, `Planvolumen`, `Istvolumen`, `Waehrung`, `Methode`, `Vertragsstand`, `Endkundenabgrenzung`, `Quelle` |
| 3. DEMPE & IP | Immaterielle Werte, § 1 Abs. 3b und 3c AStG | `AssetID`, `Bezeichnung`, `Typ`, `Zustand`, `RechtlicherInhaberID`, `D_EntwicklungPct`, `E_VerbesserungPct`, `M_ErhaltungPct`, `P_SchutzPct`, `E_VerwertungPct`, `Entscheidungsstatus`, `Evidenzgrad`, `Quelle` |
| 4. Governance & Nachweise | Entscheidungsmatrix Ist und Soll | `GovID`, `Entscheidungsbereich`, `Zustand`, `EntscheiderEntityID`, `FunktionPerson`, `Nachweistyp` (Protokoll, Vertrag, Vollmacht, fehlend), `Evidenzgrad`, `VorGruendungErforderlich`, `Quelle` |
| 5. CUP & Vergleichsbelege | Interne Drittpreise und Benchmark-Anker | `CupID`, `TransaktionID`, `Belegtyp` (Drittrechnung, Angebot, Vertrag), `Vergleichbarkeit` (hoch, mittel, eingeschraenkt), `PreisOderMarge`, `Waehrung`, `Anpassungsbedarf`, `DatumBeleg`, `AblagepfadHandakte`, `Quelle` |

Fach-Agents und ihre Rollenkennungen in den Arbeitspaketen (`work_packages.json`): `sachverhalt`, `tp_far`, `betriebsstaette`, `funktionsverlagerung`, `quellensteuer`, `fibu`, `gutachten`, `auditor`. Erwartete Ausgangsformate eines Arbeitspakets: `json`, `yaml`, `md`, `docx`, `xlsx`, `pdf`, `zip`. Der Ablagestatus eines Dokuments lautet einheitlich `nur_entwurf`, `gespeichert_unverifiziert` oder `gespeichert_sha256_verifiziert` (nur dieser Wert gilt als belegt vorhanden).

Exportdateien von Gutachten tragen den Namen `<Mandatsnummer-Projektnummer> <Bezeichnung> JJJJ-MM-TT.<ext>` (ohne Nummer `<Bezeichnung> JJJJ-MM-TT.<ext>`, keine Unterstriche, ISO-Datum am Ende), z. B. `90001-1 Überprüfung Verrechnungspreise 2026-12-23.docx`.

Die Listen enthalten operative Mandatsdaten und gehören ausschliesslich in die jeweilige Mandatssite. In dieses Repository gehört nur das generische Fachmodell, nie Mandatsinhalt.
