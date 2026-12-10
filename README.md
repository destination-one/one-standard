# one-standard

Veröffentlichte Schema-Kataloge von destination.one. Erzeugt werden sie im SchemaManager (`one-data/apps/OneData.SchemaManager`), hier liegen nur die fertigen Dateien.

## Aufbau

```
catalogs/<familie>/v<version>/<key>.json   Katalog im Format des Schema Managers
catalogs/<familie>/v<version>/<key>.html   Doku dazu (Schema Manager, „Doku erzeugen“), läuft ohne Server
```

- `<key>` und `<version>` entsprechen den Feldern `key` und `version` in der Datei. Zusammen identifizieren sie einen Katalog.
- Die Doku wird bei jeder Änderung am Katalog neu erzeugt. Sie enthält den Katalog auch zum Herunterladen.
- Die JSONs enthalten die Migrationsangaben (`migrationInfo*`: Altspalten, Altnamen, Füllgrade), denn sie sind auch die Quelle für die Migration aus den Altsystemen. Die Doku und ihr JSON-Download lassen diese Angaben weg.
- Alle Versionen bleiben auf `main` liegen, damit Kunden auch ältere Versionen weiter nutzen können.
- Eine veröffentlichte Version wird nicht mehr geändert. Jede Änderung kommt als neuer Ordner `v<version+1>`. Ausnahme: Kataloge mit Status *alpha* dürfen überschrieben werden.

Direkter Abruf:

```
https://raw.githubusercontent.com/destination-one/one-standard/main/catalogs/<familie>/v<version>/<key>.json
```

## Kataloge

| Familie | Keys | Status | Inhalt |
|---|---|---|---|
| one.data | `one_data` | alpha | Neuer Standard für Tourismus |
| ODTA | `odta` | | ODTA Domain Specifications v2.2, abgebildet im one.data-Schema |
| ODTA-ch | `odta_ch` | alpha | Schweizer Standard der Swiss Tourism Data Initiative (Things Tree Juni 2026, Attribute 1.3) mit allen Feldern aus destination.data und Zuordnungen zu den Altdaten; Build-Notizen in `odta_ch.md` |
| destination.data | `destination_data`, `destination_data_fill_<n>` | legacy | Datenstandard des destination.one-Altsystems |
| TOURDATA | `tourdata`, `tourdata_fill_<n>` | legacy | Datenstandard des Partners TOURDATA (Altsystem) |
| destination.data+TOURDATA | `destination_data_tourdata`, `destination_data_tourdata_fill_<n>` | legacy | destination.data und TOURDATA kombiniert |

Der Ordner einer Familie heißt wie ihr Key. Keys sind nur Kleinbuchstaben, Ziffern und `_` (Vorgabe des Schema Managers), deshalb `destination_data` statt `destination.data`.

### Menügruppe (`navGroup`)

Eigenständige Objektarten können sagen, in welcher Gruppe der Dateneingabe sie in one.data stehen: `places` (Orte & Erlebnisse), `dates` (Termine & Angebote), `stay` (Unterkunft & Gastro), `content` (Inhalte) oder `master` (Stammdaten). one.data übernimmt die Angabe beim Einspielen, solange der Datentyp in der Instanz noch keine Menügruppe hat. Ohne Angabe stehen eingebaute Datentypen an ihrem festen Platz und weitere unter „Weitere Datentypen“. Gesetzt ist sie in `one_data` und `odta`, jeweils ab v2 (v2 = v1 plus Menügruppen). Die Altsystem-Kataloge enthalten nur eingebaute Datentypen und haben deshalb keine.

### Füllgrad-Varianten (`_fill_<n>`)

Bei den Altsystem-Katalogen gibt es neben dem vollständigen Katalog Varianten, aus denen alle Elemente entfernt wurden, die in den Bestandsdaten zu weniger als `<n>` % gefüllt sind: `_fill_1`, `_fill_2`, `_fill_5` und `_fill_10`. Jede Variante hat einen eigenen `key` und ist damit ein eigener Katalog.

Eine Variante enthält nur Elemente des Vollkatalogs derselben Familie und Version, und zwar mit denselben IDs (Properties, Kategorien, Merkmale). Wer zwischen Varianten wechselt, behält also seine Zuordnungen.
