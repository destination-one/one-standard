# one_data v2

Inhalt wie [v1](../v1/one_data.md) – Felder, Kategorien, Merkmale, Objektarten und Verknüpfungsarten unverändert, gleiche IDs.

Neu: **Menügruppe** (`navGroup`) an den eigenständigen Objektarten – Gruppe der Dateneingabe in one.data:

| Objektart | `navGroup` |
|---|---|
| POI, Tour | `places` (Orte & Erlebnisse) |
| Veranstaltung, Pauschale | `dates` (Termine & Angebote) |
| Unterkunft, Gastronomie | `stay` (Unterkunft & Gastro) |
| Artikel | `content` (Inhalte) |
| Ort | `master` (Stammdaten) |

one.data übernimmt die Menügruppe beim Einspielen, solange der Datentyp in der Instanz noch keine hat. Instanzen mit v1 spielen v2 als
Aktualisierung ein (neuere Version desselben Keys).
