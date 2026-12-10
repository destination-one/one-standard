# odta_ch v1

Schweizer Datenstandard der Swiss Tourism Data Initiative (ODTA-ch, https://www.tourismdata.ch/data_mapping/), abgebildet im
one.data-Schema, mit allen Feldern aus `destination_data` v1 und den Zuordnungen zu unseren Altdaten. Status **alpha**: Die
Zuordnungen sind automatisch erzeugt und noch nicht fachlich geprüft.

## Quellen

| Teil | Quelle |
|---|---|
| Kategorien | Things Tree Master, Version Juni 2026 (Excel, Reiter „Things“): 493 Typen unter 6 Rubriken |
| Merkmale | swissTourismAttributes 1.3 (Excel): 514 Attribute in 54 Gruppen |
| Felder, Objektarten, Verknüpfungsarten, Reiter | `destination_data` v1, unverändert inkl. `migrationInfo*` |
| Zuordnungen | Altnamen und Füllgrade aus `destination_data`; schema.org-Werte der Kategorien in den Configs luzern, interlaken und aletscharena (meta-Service, 08.12.2026) |

**Was ODTA-ch definiert und was von uns kommt:** ODTA-ch hat bisher nur Kategorien (Things Tree) und Merkmale (Attribute)
veröffentlicht, keinen Feldkatalog. Die Felder sind deshalb unser aktueller Stand aus `destination_data`. Einzige Ausnahme sind
acht Attribute, deren Wert eine Zahl oder Angabe statt einer Auswahl ist (Alter, Besucherlimit, Temperatur, Schneehöhe, Sprache):
Sie sind hier als Felder angelegt, Key, Beschriftung DE/FR, Einheit und Objektarten sind von uns (siehe „Aufbau“).

Das JSON im `TREE_MASTER_EXPORT_version_June_2026.zip` ist nicht verwendet: Es ist kein gültiges JSON, und die Werte stehen in
den falschen Feldern (z. B. Datum in `nameDe`).

## Aufbau

- **Kategorien:** der Things Tree 1:1. Die oberste Ebene (Action, CreativeWork, Event, Intangible, Place, Product) sind Rubriken.
  Jeder Eintrag hat `x-odta-ch` (Typname im Tree), `schemaOrg` (wenn der Tree auf schema.org verweist), `x-odta` (wenn er auf ODTA
  verweist), `x-discover-swiss` (discover.swiss-Typ, 208 Einträge) und die Beschreibung aus dem Tree (`en-GB`).
- **Merkmale:** je Attributgruppe eine Rubrik, darunter die Attribute mit `x-odta-ch` (beschreibende ID), `x-odta-ch-id`
  (numerische ID), `schemaOrg` (Property aus der Liste) und `schemaOrgValue` (Wert: englischer Name, Typname bei `@Type`, `true` bei
  Ja/Nein-Attributen, Monatszahl bei `byMonth`, Lizenz-URL bei CC-Lizenzen).
- **Felder:** alle 2.275 aus `destination_data`. Acht Attribute sind Werte statt Auswahlen und deshalb Felder geworden:
  `suggested_min_age`, `suggested_max_age`, `required_min_age`, `required_max_age`, `visitor_limit`, `temperature`, `snow_height`,
  `in_language`. Bestehende Felder mit Swiss-Entsprechung tragen `x-odta-ch`: `duration` und `route_duration`
  (timeRequirement), `currency` (Currencies_CurrenciesAccepted).
- **Objektarten:** die 48 aus `destination_data` mit ihren Feldern. Kategorien je Objektart: Unterkunft → LodgingBusiness und
  Accommodation, Gastronomie → FoodEstablishment, Veranstaltung → Event, Tour → Place/Tour, POI und Wegpunkt → Rest von Place (ohne
  Accommodation, LodgingBusiness, Tour, AdministrativeArea) plus Intangible/Trip, Ort → AdministrativeArea und TouristDestination,
  Pauschale → Product, Artikel → CreativeWork, Zimmer → Room/Suite, Ferienwohnung → Apartment/House, Stellplatz → CampingPitch,
  Biersorte → Beverage. Boot, Textblock und die übrigen Unterelemente haben keine Kategorien. Felderweiterungen zeigen auf den
  passenden Swiss-Typ (z. B. `poi_museums` → Museum, `poi_alpine_skiing` → SkiResort, `poi_castles` → LandmarksOrHistoricalBuildings).
- **Merkmale je Objektart:** Die Attributliste sagt nicht, wofür ein Attribut gilt. Die Zuordnung ist von uns: Sportarten für
  Unterkunft, Veranstaltung, Tour, POI, Pauschale und Ort; Veranstaltungsart und Musikstil für Veranstaltungen; Küchenart für
  Gastronomie usw. (`GROUP_TYPES` im Build). Unterelemente und Felderweiterungen haben keine Swiss-Merkmale.

## Sprachen

Things Tree: `de-DE` und `de-CH` (gleicher Text, der Tree schreibt Schweizer Rechtschreibung), `en-GB`, `fr-FR`, `it-IT`.
Attribute: Die Liste hat nur Englisch. `de-DE` und `fr-FR` sind **eigene Übersetzungen** und sollten mit ODTA-ch abgestimmt werden,
`de-CH` ist `de-DE` mit ss statt ß.

`fr-CH` und `it-CH` gibt es nicht: Die API nimmt nur die Sprachen aus `Locales.Allowed` (u. a. `de-CH`, `fr-FR`, `it-IT`), der
Schema Manager meldet andere als `locale_unknown`.

## Zuordnungen (Migration)

Jeder Swiss-Typ übernimmt Altnamen (`migrationInfoLegacyNames`) und Füllgrade (`migrationInfoUsed`, summiert) der
`destination_data`-Kategorien, die auf ihn passen. Jede Altkategorie geht an höchstens einen Typ, und nur an Typen der Objektart,
aus deren Altbaum sie stammt. Reihenfolge der Treffer:

1. schema.org-Wert an der Kategorie einer Swiss-Config (Tippfehler wie „Policestation“ ausgeglichen; Küchenarten nicht, die sind
   `servesCuisine`)
2. `schemaOrg` in `destination_data`
3. gleicher Name (Tree: DE/EN/FR/IT, Einzahl/Mehrzahl; Alt: Name und Altnamen)

Ergebnis: 467 von 8.740 Altkategorien zugeordnet, 232 Swiss-Typen mit Altnamen. Merkmale: 271 Altmerkmale und
Küchenarten-Kategorien der Gastronomie auf 139 Attribute, nur bei eindeutigem Namenstreffer. 7 Altnamen standen danach in einer
Objektart doppelt und hängen nur am Eintrag mit dem höheren Füllgrad. Bei einer Altkategorie, die aus einer Altspalte kommt
(`migrationInfoLegacyFieldNames`), fiel diese Angabe weg, weil sie mit anderen auf denselben Typ ging.

Was keinen Swiss-Typ hat, ist nicht im Katalog, u. a. Artikelarten („Redaktioneller Artikel“), Textblock-Layouts, die
Ausstattungsmerkmale der Unterkünfte (die Attributliste hat noch keine `amenityAttribute`) und die kundenspezifischen Altbäume.

## Auffälligkeiten in den Quellen

- Things Tree: Campground, MovieTheater, StadiumOrArena und HealthClub stehen zweimal (hier zwei Einträge an beiden Stellen);
  ListenAction hat keine Ebenen-Zelle (hier unter ConsumeAction); „grün = tourismusrelevant“ trennt nicht, alle Zeilen sind grün.
- Attribute: „Water skiing & wakeboarding“ (91, 92) und „Tobogganing and bobsleighing“ (134, 135) doppelt, die beschreibende ID
  `winterSports_Bobsleighing` zweimal vergeben; `amenityAttribute` ist im Intro beschrieben, aber ohne Einträge; `audienceAttribute`
  ist verwendet, aber nicht beschrieben.

## Erzeugung

Einmalig per Skript (Scratchpad der Session vom 10.12.2026), danach mit `parseCatalog`/`catalogJson` des Schema Managers ins
Download-Format gebracht und mit `validate` geprüft (0 Befunde); die Doku mit `catalogDoc()` aus one-data `master` (1e5b217).
IDs sind UUIDv7-förmig mit festem Zeitstempel und aus Typname bzw. Attribut-ID abgeleitet. Ab jetzt ist diese Datei die Quelle:
Änderungen im JSON oder im Schema Manager, nicht durch neues Erzeugen.
