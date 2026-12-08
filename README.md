# HOCD AutoFlow Templates

Vorlagen für [AutoFlow](https://autoflow365.app) in Microsoft Dynamics 365 Business Central von Hochstetter Consulting & Development, nach Kategorien geordnet.

## Vorlagen

### Finanzbuchhaltung

| Vorlage | Code | Auslöser | Beschreibung |
|---|---|---|---|
| <img src="Finanzbuchhaltung/HOCD.UPDATEALLOWEDPOSTINGDATEFIBUSETUP/icon-256.png" width="24" height="24" alt=""> [Buchungszeitraum automatisch fortschreiben](Finanzbuchhaltung/HOCD.UPDATEALLOWEDPOSTINGDATEFIBUSETUP/README.md) | `HOCD.UPDATEALLOWEDPOSTINGDATEFIBUSETUP` | Nach Zeitplan | Setzt „Buchung erlaubt ab/bis“ in der Fibu-Einrichtung auf 1. des Vormonats bis Monatsende. |

## Struktur

```text
<Kategorie>/
  <Flow-Code>/
    flow.json       Flow-Definition zum Import in AutoFlow
    README.md       Beschreibung, Einrichtung, Texte für die Vorlagen-Veröffentlichung, Changelog
    icon.svg        Icon (Vektor)
    icon-256.png    Icon 256 × 256 px – wird als Icon URL verwendet
```

Kategorien sind fachliche Bereiche von Business Central, z. B. `Finanzbuchhaltung`, `Einkauf`, `Verkauf`, `Lager`, `Stammdaten`, `Administration`. Ein neuer Ordner wird erst angelegt, wenn es eine Vorlage dafür gibt.

## Vorlage importieren

1. In Business Central den **Flow Workspace** von AutoFlow öffnen und **Create from file** wählen.
2. Die `flow.json` der gewünschten Vorlage importieren. Der Flow wird als **Entwurf** angelegt.
3. Flow prüfen, Zugangsdaten (Credentials) und Zeitpläne einrichten, dann veröffentlichen.

Flow-Definitionen enthalten keine Zugangsdaten, Geheimnisse oder Geschäftsdaten.

## Neue Vorlage hinzufügen

1. In AutoFlow auf der Flow-Karte **Export current version** wählen.
2. Die Datei als `<Kategorie>/<Flow-Code>/flow.json` ablegen. Im Root-Objekt `name` (wird beim Import zur Flow-Beschreibung) und `iconUrl` (Raw-Link auf `icon-256.png` im Branch `main`) setzen; den Schlüssel `version` entfernen.
3. `README.md`, `icon.svg` und `icon-256.png` ergänzen und die Vorlage in der Tabelle oben eintragen.

## Lizenz

[MIT](LICENSE)
