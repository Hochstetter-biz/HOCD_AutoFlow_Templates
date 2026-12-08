<img src="icon-256.png" width="64" height="64" align="right" alt="Icon">

# Buchungszeitraum automatisch fortschreiben

Setzt „Buchung erlaubt ab/bis“ in der Finanzbuchhaltungseinrichtung auf den 1. des Vormonats bis zum Monatsende.

| | |
|---|---|
| Kategorie | Finanzbuchhaltung |
| Code | `HOCD.UPDATEALLOWEDPOSTINGDATEFIBUSETUP` |
| Sprache | de-de |
| Auslöser | Nach Zeitplan (Projektwarteschlange) |
| Schritte | Modify Multiple Records auf *General Ledger Setup* (Tabelle 98) |
| Voraussetzungen | AutoFlow Core und AutoFlow – getestet mit 28.5.1 auf Business Central 29.1 |
| Dateien | [`flow.json`](flow.json) · [`icon.svg`](icon.svg) · [`icon-256.png`](icon-256.png) |

## Was der Flow macht

Setzt in der **Finanzbuchhaltungseinrichtung** den erlaubten Buchungszeitraum:

- **Buchung erlaubt bis** (*Allow Posting To*) = letzter Tag des aktuellen Monats
- **Buchung erlaubt ab** (*Allow Posting From*) = erster Tag des Vormonats

Beispiel am 08.12.2026: 01.11.2026 bis 31.12.2026.

Beide Felder werden mit Validierung gesetzt, zuerst „bis“, dann „ab“, damit die Datumsprüfung von Business Central nicht anschlägt – auch wenn der Flow längere Zeit nicht gelaufen ist. Gerechnet wird mit dem Systemdatum, nicht mit dem Arbeitsdatum:

```text
bis: [@ endof(today, "month") ; <Year4>-<Month,2>-<Day,2> @]
ab:  [@ startof(dateadd(today, -1, "month"), "month") ; <Year4>-<Month,2>-<Day,2> @]
```

## Einrichtung

1. In AutoFlow **Create from file** wählen und [`flow.json`](flow.json) importieren. Der Flow wird als Entwurf angelegt.
2. Flow prüfen und **veröffentlichen**.
3. Den zugehörigen **Projektwarteschlangenposten** anpassen: Standard ist stündlich, empfohlen ist **täglich kurz nach Mitternacht** (z. B. 00:05).
4. Zum Testen auf der Flow-Karte **Run this flow** verwenden.

## Hinweise

- Benutzer mit eigenen Buchungsdaten in der **Benutzereinrichtung** sind nicht betroffen – dort gelten weiterhin die persönlichen Werte.
- Sind in der Finanzbuchhaltungseinrichtung die Felder **Allow Posting From/To Date Formula** gepflegt, vorher prüfen, ob sie sich mit dem Flow überschneiden.
- Existiert im Mandanten bereits ein Flow mit diesem Code, bietet der Import an, die Datei als neue Entwurfsversion dieses Flows zu übernehmen.

## Als AutoFlow-Vorlage veröffentlichen

Werte für den Assistenten **Template → Save as template**:

| Feld | Wert |
|---|---|
| Name | `Buchungszeitraum automatisch fortschreiben` |
| Tagline | `Setzt „Buchung erlaubt ab/bis“ in der Fibu-Einrichtung auf 1. des Vormonats bis Monatsende.` |
| Language | `de-de` |
| Version increase | Major (erste Vorlagenversion 1.0.0) |
| Icon URL | `https://raw.githubusercontent.com/Hochstetter-biz/HOCD_AutoFlow_Templates/main/Finanzbuchhaltung/HOCD.UPDATEALLOWEDPOSTINGDATEFIBUSETUP/icon-256.png` |
| Usage | Abschnitte „Was der Flow macht“, „Einrichtung“ und „Hinweise“ aus dieser Datei |
| App-Voraussetzungen | AutoFlow Core, AutoFlow |

## Changelog

| Version | Änderung |
|---|---|
| 1.0.0 | Erstversion: „Buchung erlaubt bis“ = Monatsende, „Buchung erlaubt ab“ = 1. des Vormonats. |
