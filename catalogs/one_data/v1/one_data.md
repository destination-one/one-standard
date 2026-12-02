# destination.one-tourism-default

Standardkatalog Tourismus für neue one.data-Instanzen, aufgeräumt aus `tourism.json` (alle Felder, Kategorien und
Merkmale aus den Altsystemen von destination.one und TTG/tourdata, Stand der Sample-Erzeugung vom 25.11.2026).

**Nur lokal:** Wie alle Dateien in `sample/` enthält der Katalog Migrationsangaben aus den Live-DBs (Altspalten,
Füllgrade, Texte der Kunden) und gehört nicht ins Repo.

## Auf einen Blick

| | `tourism.json` | Standard |
|---|---:|---:|
| Felder | 3.058 | 601 (294 Hauptobjektarten, 307 Unterelemente/Felderweiterungen) |
| Reiter (Feldgruppen) | 55 | 11 |
| Kategorien | 9.055 in 18 Rubriken je Modul | 970 in 24 thematischen Rubriken |
| Merkmale | 15.651 in 20 Rubriken je Modul | 1.746 in 32 thematischen Rubriken (+ 70 Untergruppen) |
| Objektarten | 48 | 46 |

Je Objektart (Felder / wählbare Kategorien / wählbare Merkmale): Unterkunft 186 / 64 / 862, Veranstaltung 95 / 322 / 434,
Gastronomie 149 / 93 / 586, Tour 143 / 123 / 448, POI 129 / 439 / 524, Ort 47 / 5 / 84, Pauschale 95 / 374 / 362,
Artikel 38 / 245 / 188.

## Vorgehen

- **Ausgangspunkt:** `tourism.json` (3.058 Felder, 9.073 Kategorien, 15.671 Merkmale, 48 Objektarten).
- **Felder:** Nur was ausdrücklich übernommen wird, bleibt (Liste im Skript `build_default.py`). Jedes übernommene Feld
  hat Reiter und Akkordeon; Felder mit derselben Bedeutung aus dem anderen System oder einem Projekt sind zusammengelegt.
  Alles andere fällt mit einem Grund weg, der unten je Gruppe steht. Die Füllgrade waren ein Hinweis, nicht die Regel:
  Kundenfelder mit hoher Nutzung bei einem Kunden fliegen trotzdem raus, generische Felder mit wenig Nutzung bleiben.
- **Kategorien und Merkmale:** je ein globaler Baum mit thematischen Rubriken statt einer Rubrik je Modul; Dubletten
  über Module hinweg sind ein Eintrag, den mehrere Objektarten wählen. Die Sammelknoten aus den Projektbäumen sind
  aufgelöst: Synonyme hängen als Altnamen am behaltenen Eintrag (so findet die Migration die Altdaten), generische neue
  Begriffe sind aufgenommen, Kundenspezifisches fällt weg. Skripte `build_categories.py` und `build_features.py`.
- **Migrationsangaben bleiben erhalten:** Beim Zusammenlegen wandern Altspalten (`migrationInfoLegacyFieldNames`),
  Altnamen (`migrationInfoLegacyNames`) und Füllgrade (`migrationInfoUsed`) zum verbleibenden Eintrag. IDs bleiben, neue
  Rubriken und Zwischenknoten haben neue UUIDv7. Felder aus den Migrationen der API behalten Key und ID.
- **Prüfung:** Die Datei ist mit den Regeln des Schema Managers (`validate` aus `src/catalog.ts`) geprüft und in dem
  Format geschrieben, in dem der Schema Manager herunterlädt (ein Download zeigt nur echte Änderungen).

## Objektarten

- **Entfallen:** `hotel_room_print` (Zimmer (Druck)) und `hotel_holiday_apartment_print` (Ferienwohnung (Druck)) –
  Kopien von Zimmer und Ferienwohnung für den Katalogdruck, mit Buchstaben-Codes als Kategorien.
- Alle anderen bleiben, auch Unterelemente und Felderweiterungen. Ihre Felder sind fast unverändert übernommen (ohne
  Kundenfelder, Druckvarianten, interne Codes und Angaben in Fuß).
- Verknüpfungsarten (`relationTypes`) unverändert aus `tourism.json`.

## Felder

Vorher **3058** Felder, nachher **601** (294 der Hauptobjektarten, 307 der Unterelemente und Felderweiterungen). 55 Felder sind in ein anderes aufgegangen (ihre Altspalten und Füllgrade hängen am verbleibenden Feld), 2402 fallen weg.

### Reiter und Akkordeons

Feldgruppe = Reiter (`x-ui-groups`), `x-ui.section` = Akkordeon. Jede Objektart sieht nur Reiter und Akkordeons mit ihren Feldern; „Details“ sammelt die modulspezifischen Akkordeons (Gastronomie, Tour, Veranstaltung, Pauschale, Ort, Besucherlenkung). Kategorien, Merkmale, Geo, Links, Medien, Öffnungszeiten, Preise (Baustein), Termine und Adressen sind eigene Teile der Maske (Bausteine/Adressarten nach 0008/0009/0011) und keine Felder.

- **Allgemein** (`general`): Allgemein (3); Öffnungszeiten (3)
- **Texte** (`texts`): Beschreibung (3); Hinweise (3); Saisonale Texte (2); Ausgabekanäle (6); Sinus-Milieus (10); Artikel (1)
- **Lage & Anreise** (`location`): Lage (1); Anreise (4); Parken (7); Entfernungen (in Metern) (19)
- **Ausstattung & Kapazität** (`equipment`): Kapazität (16); Ausstattung (Text) (7); Tagung & Veranstaltung (11); Sitzplätze (9); Fahrrad & E-Mobilität (3)
- **Details** (`details`): Gastronomie (5); Tour (15); Tour: Wegbeschaffenheit (in %) (12); Tour: Beschreibung (12); Veranstaltung (6); Pauschale (11); Ort (4); Besucherlenkung (7)
- **Eignung & Saison** (`suitability`): Saisoneignung (12); Eignung (5)
- **Barrierefreiheit** (`accessibility`): Barrierefreiheit (8)
- **Preise & Buchung** (`prices`): Preise (12); Ermäßigungen (11); Buchung (5)
- **Klassifizierung & Auszeichnungen** (`classification`): Unterkunft (8); Gastronomie (8); Ort (1); Weitere (1)
- **SEO & Internet** (`seo`): Suchmaschinen & soziale Medien (6); Einbindung (iFrame) (3); Partnersysteme (27); Referenzen (2)
- **Betrieb & Rechtliches** (`operator`): Rechtliche Angaben (Impressum) (5)

### Zusammengelegt

| bleibt | nimmt auf | Grund |
|---|---|---|
| `subtitle` | `subtitle_hotel` (Untertitel), `name2` (Bezeichnung2), `f_headline` (F_Headline) | gleiche Angabe aus anderem System/Projekt |
| `tip` | `blog_tip` (Blog_Tipp) | gleiche Angabe aus anderem System/Projekt |
| `f_location` | `location_description` (LOCATION_BESCHREIBUNG) | gleiche Angabe aus anderem System/Projekt |
| `arrival` | `info_arrival` (OBJECT_INFO_ANREISE), `text_arrival` (TextAnreise) | gleiche Angabe aus anderem System/Projekt |
| `public_transport_text` | `text_public_transport` (TextOeffentlicheVerkehrsmittel) | gleiche Angabe aus anderem System/Projekt |
| `distance_town_center` | `location_center` (LOCATION_ZENTRUM) | gleiche Angabe aus anderem System/Projekt |
| `distance_train_station` | `location_train_station` (LOCATION_BAHNHOF) | gleiche Angabe aus anderem System/Projekt |
| `distance_transit_stop` | `location_bus_station` (LOCATION_BUSSTATION) | gleiche Angabe aus anderem System/Projekt |
| `distance_airport` | `location_airport` (LOCATION_FLUGHAFEN) | gleiche Angabe aus anderem System/Projekt |
| `distance_to_lake` | `location_lake` (LOCATION_SEE) | gleiche Angabe aus anderem System/Projekt |
| `distance_thermal_bath_spa_treatment_center` | `distance_spa_park` (Entfernung_Kurpark) | gleiche Angabe aus anderem System/Projekt |
| `distance_ski_lift` | `location_ski_lift` (LOCATION_SKILIFT) | gleiche Angabe aus anderem System/Projekt |
| `distance_cross_country_trail` | `location_cross_country_trail` (LOCATION_LOIPE) | gleiche Angabe aus anderem System/Projekt |
| `room_count` | `rooms_room_total` (ROOMS_ZIMMER_GESAMT) | gleiche Angabe aus anderem System/Projekt |
| `bed_count` | `rooms_beds_total` (ROOMS_BETTEN_GESAMT) | gleiche Angabe aus anderem System/Projekt |
| `count_single_room` | `rooms_single_room` (ROOMS_EINZELZIMMER) | gleiche Angabe aus anderem System/Projekt |
| `count_double_room` | `rooms_double_room` (ROOMS_DOPPELZIMMER) | gleiche Angabe aus anderem System/Projekt |
| `count_multi_bed_room` | `rooms_multi_bed_room` (ROOMS_MEHRBETTZIMMER) | gleiche Angabe aus anderem System/Projekt |
| `count_suite` | `rooms_suite` (ROOMS_SUITE) | gleiche Angabe aus anderem System/Projekt |
| `holiday_apartment_count` | `holiday_apartment_total` (FEWO_GESAMT) | gleiche Angabe aus anderem System/Projekt |
| `count_holiday_homes` | `holiday_home_total` (FEHA_GESAMT) | gleiche Angabe aus anderem System/Projekt |
| `count_accessible` | `rooms_wheelchair` (ROOMS_ROLLSTUHL) | gleiche Angabe aus anderem System/Projekt |
| `f_equipment` | `facility_other` (FACILITY_SONSTIGE) | gleiche Angabe aus anderem System/Projekt |
| `f_board` | `catering_other` (CATERING_SONSTIGE) | gleiche Angabe aus anderem System/Projekt |
| `count_conference_room` | `vaz_info_rooms` (VAZ_INFO_RAUME) | gleiche Angabe aus anderem System/Projekt |
| `count_conference_room_max_person` | `vaz_info_max_persons` (VAZ_INFO_MAXPERSONEN), `vaz_info_max_persons_hall` (VAZ_INFO_MAXPERSONEN_SAAL), `vaz_info_indoor_capacity` (VAZ_INFO_KAPAZITAETINNEN) | gleiche Angabe aus anderem System/Projekt |
| `conference_rooms_to_size_in_m2` | `vaz_info_max_size` (VAZ_INFO_MAXGROESSE), `vaz_info_max_size_hall` (VAZ_INFO_MAXGROESSE_SAAL) | gleiche Angabe aus anderem System/Projekt |
| `conference_venue_teaser` | `vaz_text_teaser` (VAZ_TEXT_TEASER) | gleiche Angabe aus anderem System/Projekt |
| `conference_venue_description` | `vaz_text_description` (VAZ_TEXT_BESCHREIBUNG) | gleiche Angabe aus anderem System/Projekt |
| `conference_venue_program` | `vaz_info_program` (VAZ_INFO_PROGRAMM) | gleiche Angabe aus anderem System/Projekt |
| `room_side_room1_seats` | `room_extra_seats` (ROOM_SITZEEXTRA) | gleiche Angabe aus anderem System/Projekt |
| `covered_bike` | `sustainable_bike_parking_space_count` (NACHHALTIG_FAHRRADABSTELLPLATZ_ANZAHL) | gleiche Angabe aus anderem System/Projekt |
| `ebike_charging` | `sustainable_charging_station_ebike_count` (NACHHALTIG_LADEMOEGLICHKEIT_EBIKE_ANZAHL) | gleiche Angabe aus anderem System/Projekt |
| `count_ev_charging_station` | `sustainable_charging_station_electric_car_count` (NACHHALTIG_LADEMOEGLICHKEIT_EAUTO_ANZAHL) | gleiche Angabe aus anderem System/Projekt |
| `f_menu_url` | `link_menu` (LINK_MENU), `menu_link` (MENU_LINK) | gleiche Angabe aus anderem System/Projekt |
| `route_elevation` | `route_elevation_ascent` (ROUTE_HOEHENMETER_AUF) | gleiche Angabe aus anderem System/Projekt |
| `route_elevation_desc` | `route_elevation_from` (ROUTE_HOEHENMETER_AB) | gleiche Angabe aus anderem System/Projekt |
| `info_board_d` | `info_refreshment_stop_text` (INFO_EINKEHRMOEGLICHKEIT_TEXT) | gleiche Angabe aus anderem System/Projekt |
| `info_services` | `services_x` (OBJECT_TEXT_LEISTUNGEN) | gleiche Angabe aus anderem System/Projekt |
| `accessibility` | `additional_information_accessible` (ZusatzinfoBarrierefrei) | gleiche Angabe aus anderem System/Projekt |
| `accessibility_website` | `travel_for_all_report` (ReisenFuerAlleBericht) | gleiche Angabe aus anderem System/Projekt |
| `price_info` | `price_info_html` (PRICE_INFO_HTML) | gleiche Angabe aus anderem System/Projekt |
| `price_family` | `booking_price_from_family` (BOOKING_PREISAB_FAMILIE) | gleiche Angabe aus anderem System/Projekt |
| `price_local_tax` | `local_tax_details` (ORTSTAXE_DETAILS) | gleiche Angabe aus anderem System/Projekt |
| `minimum_stay` | `booking_minimum_stay` (BOOKING_MINDESTAUFENTHALT) | gleiche Angabe aus anderem System/Projekt |
| `booking_com_id` | `systemid_bookingcom` (SYSTEMID_BOOKINGCOM) | gleiche Angabe aus anderem System/Projekt |
| `holidu_id` | `systemid_holidu` (SYSTEMID_HOLIDU) | gleiche Angabe aus anderem System/Projekt |
| `legal_vat_id` | `booking_vat_id_number` (Booking_UStIdNr) | gleiche Angabe aus anderem System/Projekt |

### Umbenannt (neue Keys, gleiche ID)

- `location_motorway_exit` → `distance_motorway`
- `location_shopping` → `distance_shopping`
- `location_restaurant` → `distance_restaurant`
- `location_swimming_pool` → `distance_swimming_pool`
- `location_boat_jetty` → `distance_boat_jetty`
- `vaz_info_equipment` → `conference_equipment`
- `gemkzf` → `municipality_code`
- `rooms_price_cancellation` → `cancellation_terms`
- `rooms_price_final_cleaning` → `final_cleaning`
- `contact_email_inquiries` → `inquiry_email`
- `category_wika` → `classification_wko`
- `categorization` → `gastro_categorization`
- `systemid_feratel_dbcode` → `feratel_db_code`
- `systemid_seekda` → `seekda_id`
- `systemid_trustyou_survey` → `trustyou_survey_id`
- `systemid_alturos_deeplink` → `alturos_deeplink`
- `systemid_alturos_ticketid` → `alturos_ticket_id`
- `legalcontact_name` → `legal_name`
- `legalcontact_owner` → `legal_owner`
- `legalcontact_representative` → `legal_representative`
- `legalcontact_vat_id_number` → `legal_vat_id`
- `legalcontact_registration_number` → `legal_register_number`

### Weggefallen nach Grund

- **Kundenprojekt Strandbewertung (POI-Felder eines einzelnen Kunden)** – 793 Felder, z. B. 3 Worte, Adresse, Aktivität 1, Allgemeine Beschreibung der Gastronomie, Alter, Am Strand für Family-Time, Am Strand für Kitesurfen, Am Strand für Party
- **TTG-Projekt/Region (einzelne Tourismusverbände, Gästekarten, Druckprodukte)** – 354 Felder, z. B. DONAU_UKV_BESCHREIBUNG_MAXI, DONAU_UKV_BESCHREIBUNG_MIDI, DONAU_UKV_BETRIEBSART, DONAU_UKV_CAMPING_PREIS_AUTO, DONAU_UKV_CAMPING_PREIS_ERWACHSENER, DONAU_UKV_CAMPING_PREIS_KIND, DONAU_UKV_CAMPING_PREIS_STROM, DONAU_UKV_CAMPING_PREIS_WOHNMOBIL
- **kunden-/projektspezifisch (einzelner Kunde, Region oder Produkt)** – 159 Felder, z. B. Ab-Preis, Abreise bis, Aktuelles, Allg. Informationen zu den Unterkünften, Allg. Informationen zu den Unterkünften DT, Angelinformationen, Angelinformationen DT, Anreise ab
- **Verlags-/Kartendaten (Kompass, Wanderführer)** – 151 Felder, z. B. Antwort, Art der Tour, Auflage, Auftrag, Bandname, Bezeichnung_2, Buchtitel-/Ausgabe-Nr., Buchtitel-/Objektname-Nr.
- **System/Technik des Altsystems** – 147 Felder, z. B. Addon_AWHuette, Addon_Barrierefrei_A, Addon_Barrierefrei_B, Addon_Barrierefrei_C, Addon_Barrierefrei_D, Addon_Bauernhof, Addon_Bergbahn, Addon_Buchung
- **Druck-/Katalogproduktion (we2p)** – 113 Felder, z. B. Anrede, Aufpreis je weitere Person, Ausgangspunkt, Begin, Beschreibung FeWo, Beschreibung Print, Beschreibung Print FeWo, Beschreibung Print Zimmer
- **Ja/Nein-Angabe: wird Merkmal bzw. Kategorie (siehe Merkmal-/Kategoriebaum)** – 111 Felder, z. B. ACCESSIBILITY_AUSSENALAGEN_d, ACCESSIBILITY_BEGLEITPERSON_d, ACCESSIBILITY_EINGANG_d, ACCESSIBILITY_GANG_d, ACCESSIBILITY_LIFT_d, ACCESSIBILITY_RESTAURANT_d, ACCESSIBILITY_SANITAER_d, ACCESSIBILITY_SEMINARRAUM_d
- **Adresse/Kontaktperson: eigene Adressarten (0008), keine Felder** – 108 Felder, z. B. Abteilung, Anrede, Anschrift_2, ClearingMandant_Name, ClearingMandant_StrasseHausnummer, E-Mail, Fax, Firma
- **Milieu-Zusatzfelder (Urheber, Lizenz, Gewichtung) – die Milieu-Texte selbst bleiben** – 81 Felder, z. B. Anrede, Creative Commons Lizenz, E-Mail, Gewichtung, Nachname, Text, Titel, Vorname
- **nur in der DB (ohne Maske im Altsystem), nicht oder kaum genutzt** – 57 Felder, z. B. Angebotsart, AnspruchDerTour, Anzahl_FeWos, Anzahl_Rollstuhlzimmer, Anzeigentext_lang_plain_Zimmer_en, ArbeitsbedingungenEntlohnung, Auszeichnung, BASIC_AVAILABLELANGUAGE_VAL
- **Preise, Anzahlen und Spannen je Zimmer-/Wohnungstyp: gehören an die Unterelemente Zimmer bzw. Ferienwohnung** – 52 Felder, z. B. FEHA_GROESSE_BIS, FEHA_GROESSE_VON, FEHA_PERSONEN_BIS, FEHA_PERSONEN_VON, FEWO_GROESSE_BIS, FEWO_GROESSE_VON, FEWO_PERSONEN_BIS, FEWO_PERSONEN_VON
- **Prospekt-/Katalogdruck** – 50 Felder, z. B. Anzeigengroesse_FAFEkatalog, Anzeigengroesse_Fewokatalog, Anzeigengroesse_Hotelkatalog, Anzeigengroesse_Landkreisprospekt, Anzeigengroesse_Ortsprospekt, Anzeigengroesse_UADBkatalog, KartenNmr, Koordinate
- **Kunden-Fragment (Zusatzfelder einzelner Projekte, kaum genutzt)** – 49 Felder, z. B. Anfahrt, Anspruch, Ausgangspunkt, Beschreibung (Variante2), BesteZeit, Dauer in Std., DescriptionMore, Einkehr
- **Unterelement: kundenspezifisch, Druck, intern oder Doppelangabe in Fuß** – 31 Felder, z. B. Allgemeine Preisinformationen, Anrede, Asset-Id, Bad 2, Bad 3, Bootscode, Breite (in feet), BuchungsCode Transfer
- **Einzelentscheidung: kaum genutzt, unklar oder ersetzt (siehe Liste)** – 30 Felder, z. B. Aktionen, Alternative Tourbeschreibung Content-Hub, Anfahrt, Anzahl Zimmer/ Übernachtungsmöglichkeit, Auszeichnungen, Autor (Vor-, Nachname), Bemerkung, Beschreibung zur Barrierefreiheit
- **nur in den Excel-Auswertungen (kein Schema), kaum genutzt** – 25 Felder, z. B. BOOKING_FREIPLATZ, BOOKING_KOOPERATION_SUCHE, FERATEL_KATEGORIE_SMILEYS, INCENTIVE_ART, INCENTIVE_THEMA, INCENTIVE_TYP, INFO_REISETIPP, Klassifizierung
- **Textdublette (Entfernung als Text, Varianten-/Alternativtexte)** – 23 Felder, z. B. Beschreibung (Variante 2), Beschreibung (Variante), Detaillierte Beschreibung (Alternativ), Einleitung (Alternativ), Entfernung Bundesautobahn, Entfernung Dom, Entfernung Flughafen, Entfernung Innenstadt
- **Detailangabe ohne nennenswerte Nutzung (Reiten, Außenflächen, Sonder-Wegbeläge, Lizenzdetails)** – 23 Felder, z. B. Abwandlungslizenz, Befestigter Weg, Bodenbelag sonstige, FACILITY_MOTORRAD_SONSTIGE, FACILITY_REITEN_GASTBOXEN, FACILITY_REITEN_LEIHPFERDE, FACILITY_REITEN_SONSTIGE, FACILITY_REITEN_STAENDE
- **Barrierefreiheit/Hygiene: Detail- oder Zeitbezug ohne Nutzung, Kern bleibt (Texte je Zielgruppe, Prüfbericht)** – 21 Felder, z. B. Barrierefreiheit_TeilweiseKognitiven, Betrieb ist barrierefrei, Bewertung, Daten veröffentlichen?, Gehbehinderte und Rollstuhlfahrer – PDF Report URL, Gehbehinderte und Rollstuhlfahrer – freie Beschreibung, Hörbehinderte und Gehörlose – PDF Report URL, Hörbehinderte und Gehörlose – freie Beschreibung
- **Link/Medium: Bausteine Links bzw. Medien (0009)** – 13 Felder, z. B. Addon_Video, Anbieterlogo, BOOKING_ANFRAGE_URL, BOOKING_URL, BookingURL, DETAILS_ONLINE_URL, Externe Webseite, GASTGEBER_VIDEO_YOUTUBE
- **Auszeichnung: Varianten auf Gabeln/Punkte zusammengefasst, Gütesiegel (ECARF, bewusst tirol) gehören zu den Zertifikaten** – 10 Felder, z. B. AWARD_ALACARTE_WEIN, AWARD_BEWUSSTTIROL, AWARD_ECARF, AWARD_FALSTAFF, AWARD_FALSTAFF_GLAESER, AWARD_FALSTAFF_GLAESER_PUNKTE, AWARD_FALSTAFF_PUNKTE, AWARD_FALSTAFF_TASSEN
- **zusammengelegt mit dem Kernfeld description (Beschreibung der Artikel)** – 1 Feld, z. B. Beschreibung

### Einzelentscheidungen

| Feld | Grund |
|---|---|
| `accessibility_tour` (Beschreibung zur Barrierefreiheit) | Barrierefreiheit der Tour: ersetzt durch die Texte je Zielgruppe (Reiter Barrierefreiheit) |
| `author` (Autor (Vor-, Nachname)) | Autor einer Tour: Adressart Autor |
| `breakfast_type` (Frühstücksart) | Frühstücksart: Merkmalbaum (Verpflegung) |
| `conference_record_type` (Tagungsdatensatz Typ) | Tagungsdatensatz-Typ: internes Steuerfeld |
| `conference_venue_award` (Auszeichnungen) | Auszeichnungen des Tagungsorts: Merkmalbaum (Tagungsort Auszeichnung) |
| `distance_ice_rink` (Entfernung zum Eisstadion) | Entfernung zum Eisstadion: kaum genutzt (0,24 %) |
| `f_directions` (Anfahrt) | Anfahrt (Kundenfragment): Feld Anreise |
| `f_remark` (Bemerkung) | interne Bemerkung: gehört nicht in die Ausgabe, one.data hat Notizen/Aufgaben |
| `f_room_count` (Zimmer-Anzahl) | Zimmeranzahl als Text: Zahl im Reiter Ausstattung & Kapazität |
| `f_tourcharacter` (Tourcharacter) | Tourcharakter (Kundenfragment): kaum genutzt |
| `f_tourmoreinfos_alternative` (Alternative Tourbeschreibung Content-Hub) | alternative Tourbeschreibung für einen Content-Hub: kundenspezifisch |
| `f_tourmoreinfos_junctions` (Knotenpunkte) | Knotenpunkte: kaum genutzt (0,04 %) |
| `geo_type` (Regionaltyp) | Regionaltyp: internes Steuerfeld |
| `guided_tour_duration` (Dauer der Führung) | Dauer der Führung (Veranstaltung): kaum genutzt, Termine haben Beginn und Ende |
| `info_children_page_description` (Beschreibungtext für Kinderseite) | Text für eine Kinderseite: kaum genutzt |
| `info_climate_text` (Klimatische Faktoren) | Klimatische Faktoren (Ort): kaum genutzt |
| `info_season` (günstigste Jahreszeit) | günstigste Jahreszeit (Tour): Saisoneignung je Monat |
| `kvp_xml_priceinfo` (Weitere Preisinformationen) | weitere Preisinformationen als Schlüssel/Wert-XML: Allgemeine Preisinformationen |
| `marketing_name` (Marketingname) | Marketingname: kaum genutzt, Name/Untertitel |
| `more_information_poi` (Weitere Infos) | Weitere Infos (Kundenfeld): Feld Weitere Informationen |
| `price_presale_html` (Vorverkauf (HTML)) | Vorverkauf (HTML): kaum genutzt, Link zum Kartenverkauf |
| `promotions` (Aktionen) | Aktionen (Einkaufen): kaum genutzt |
| `public_press_rating` (Rating) | Rating eines Verlagsprojekts: kundenspezifisch |
| `room_overnight_info` (Anzahl Zimmer/ Übernachtungsmöglichkeit) | Zimmer/Übernachtungsmöglichkeit als Text: Zahlen und Unterelemente |
| `route_destination_place` (Endpunkt) | Endort als Text: Zielpunkt und Geodaten |
| `route_start_place` (Startort) | Startort als Text: Ausgangspunkt und Geodaten |
| `services` (Leistungen) | Leistungen (Kundenfeld POI): kaum genutzt |
| `snow_report_track_state` (Skigebiets-Status) | Skigebiets-Status am POI: Unterelement Schneebericht |
| `statement` (Statement zu Hotel) | Statement zum Hotel (Auswahl): kaum genutzt |
| `total_capacity` (Gesamtkapazität) | Gesamtkapazität: kaum genutzt, Betten-/Personenzahlen |

## Globaler Kategoriebaum „destination.one-tourism-default“

Neuer, thematisch gegliederter Kategoriebaum für den Standardkatalog. Er ersetzt den bisherigen Baum mit einer Rubrik je Modul
und löst die Sammelknoten „Nicht im Standardbaum (DB)“ auf. Ergebnis und Entscheidungen sind vollständig reproduzierbar.

| Datei | Inhalt |
|---|---|
| `build_categories.py` | Skript (Python 3, nur Standardbibliothek). Alle Entscheidungen stehen als Tabellen im Kopf des Skripts. |
| `categories.json` | `categories` (Rubriken im Katalogformat), `choices` (Objektart → gewählte IDs), `remap` (alte ID → überlebende ID), `stats` |
| `categories.md` | diese Beschreibung |

Aufruf: `python -I build_categories.py <tourism.json> categories.json`. Das Skript bricht ab, wenn eine Entscheidung nicht
mehr zu den Daten passt (Tippfehler im Namen, unbekannte ID, nicht entschiedener Sammelknoten-Eintrag, Altnamen-Konflikt).

Entscheidungstabellen im Skript: `RUBRICS` (Rubriken), `MODULE_DEFAULT` (wohin die Einträge einer alten Rubrik gehen),
`DISSOLVE` (Gruppen, deren Kinder in eine Rubrik wandern), `PLACE` (Verschiebungen), `ADOPT` (Aufnahmen aus Sammelknoten),
`RENAME`, `MERGE` (Synonyme, Überlebender ← Aufgelöste), `ABSORB` (Sammel-/Restbegriffe), `FIELDS` (TTG-Altspalten),
`LEGACY_ADD`/`LEGACY_MOVE` (Altnamen ergänzen/verschieben), `DROP_STD` und `DROP_COLL` (Streichungen mit Grund),
`CHOICES` (Auswahl je Objektart), `MANDATORY` (Pflicht-IDs). Einträge werden lesbar referenziert: `xxxxxxxxxxxx:Name`
(letzte 12 Stellen der ID + Name) für den Standardbaum, `Modul/Name` für Sammelknoten-Einträge.

### Kurzfassung

| | vorher | nachher |
|---|---:|---:|
| Rubriken | 18 (je Modul bzw. Unterelement) | 24 (thematisch bzw. je Unterelement) |
| Einträge | 9.055 | 970 |
| davon Standardbaum | 1.160 | – |
| davon in den 7 Sammelknoten | 7.888 | – |

- **2.076 Einträge zusammengelegt** (333 aus dem Standardbaum, 1.743 aus Sammelknoten): 1.977 echte Synonyme bzw. Schreibvarianten,
  99 Sammel- oder Restbegriffe („… sonstige“, „Wanderungen / Führungen“), die im Zieleintrag aufgehen. Name und Altnamen des
  aufgelösten Eintrags werden Altnamen des Überlebenden.
- **209 Einträge aus den Sammelknoten übernommen** (186 mit ≥ 0,1 % Nutzung, 23 klar generische Tourismusbegriffe darunter).
- Von den **1.208 Sammelknoten-Einträgen mit ≥ 0,1 %** Nutzung: 186 übernommen, 824 als Altname eines Eintrags, 198 bewusst gestrichen.
- **5.738 Sammelknoten-Einträge unter 0,1 %** entfallen ohne Einzelentscheidung (selten, kundenspezifisch oder nicht generisch).
- `remap`: 2.104 Einträge (2.076 Zusammenlegungen + 28 Buchstaben-Codes der Druck-/Ferienwohnungs-Rubriken).
- Alle Selbstprüfungen (`assert`) laufen durch.

### Aufbau der Rubriken

Leitidee: Eine Rubrik ist ein Thema, kein Modul. Wo dieselbe Sache in mehreren Modulen vorkam, gibt es genau einen Eintrag,
den mehrere Objektarten wählen. Rubriken bekommen keine migrationInfo und werden nie an einem Objekt gesetzt.

| Rubrik | Inhalt | gewählt von | Einträge |
|---|---|---|---:|
| Unterkunft | Betriebsarten der Unterkunft (Hotel, Gasthof, Pension, Ferienwohnung, Hütte, Besondere Unterkunft …) | hotel (Gasthof, Hütte auch gastro) | 59 |
| Zimmer & Wohneinheit | Zimmerarten mit OBJECT_TYP-Code (E, Z, D …) | hotel_room, hotel_holiday_apartment | 11 |
| Stellplatz | Wohnmobil, Wohnwagen, Zelt | hotel_pitch | 3 |
| Gastronomie | Betriebsarten (Restaurant, Café, Wirtshaus, Imbiss, Straußwirtschaft …) | gastro (Vinothek auch poi) | 46 |
| Küche | Küchenarten (deutsch, italienisch, regionale Küche mit bayerisch/fränkisch …) | gastro | 36 |
| Ausflugsziele & Sehenswürdigkeiten | Sehenswürdigkeiten, Bauwerke, Kirchen, Burgen, Höhlen, Freizeitparks, Zoo, Schifffahrt, Bergbahn, Schaubetriebe | poi (einzelne auch package, event, article) | 63 |
| Kultur & Unterhaltung | Museum, Galerie, Theater, Kino, Konzerthaus, Diskothek … | poi (Diskothek/Club auch gastro) | 47 |
| Natur & Landschaft | Natursehenswürdigkeit, See, Park, Garten, Naturschutzgebiet, Naturinformation … | poi | 43 |
| Sport & Freizeit | gemeinsame Aktivitäten: Wandern, Radfahren, Wintersport, Wassersport, Reiten, Golf, Bergsport … und Sportanlagen | poi, tour, event, package, hotel_package, article | 113 |
| Baden, Wellness & Gesundheit | Therme, Hallen-/Freibad, Badestelle, Sauna, Kneippanlage, Kur- und Gesundheitseinrichtung | poi | 11 |
| Einkaufen & Dienstleistung | Geschäft, Dienstleistung und Geschäftsarten (Bäckerei, Hofladen, Bekleidung …) | poi (Bäckerei auch gastro, Handwerk auch package) | 42 |
| Mobilität & Service | Haltestelle, Parken, Verleih, E-Mobilität, Tankstelle, Toilette, Rastplatz … | poi | 30 |
| Öffentliche Einrichtungen | Rathaus, Behörde, Tourist-Information, Schule, Arzt, Notdienst, Verein … | poi | 49 |
| Tagungs- & Veranstaltungsort | Veranstaltungsort, Eventlocation, Tagungszentrum, Tagungshaus, Stadthalle | poi, hotel | 5 |
| Interaktiv & Medien | Webcam, Video, Panorama, Audioguide, Bildergalerie | poi, article | 7 |
| Veranstaltungsarten | Format einer Veranstaltung: Konzert, Fest, Markt, Führung, Vortrag, Kurs, Bühnenkunst … | event, package (Führung/Festspiel auch poi) | 159 |
| Tourenarten | Wegtypen, die keine Aktivität sind: Themenweg, Themenstraße, Fernwanderweg, Pilgerweg, Stadtrundgang … | tour (Themenweg auch poi) | 10 |
| Wegpunkt-Symbole | Kartensymbole der Wegpunkte (unverändert) | tour_waypoint | 76 |
| Themen | inhaltliche Themen: Kultur (mit Brauchtum, Musik, Religion …), Natur, Kulinarik, Wellness, Gesundheit, Familie, Jahreszeit … | package, hotel_package, event, article | 49 |
| Angebotsarten | Art eines Angebots: Individual-, Gruppen-, Familien-Angebot, Spezialangebot, Kurzurlaub, Schulausflug, Incentive … | package (Spezialangebot auch hotel_package) | 11 |
| Orte | Ort, Gemeinde, Stadt … (unverändert) | city | 5 |
| Artikelarten | Inhalts- und Darstellungsarten (Redaktioneller Artikel, Blog-Artikel, News, Infoscreen, Karten, KI Wizard …) | article | 46 |
| Textblock-Layouts | Layouts mit OBJECT_TYP-Code (unverändert, „Akkordion“ → „Akkordeon“) | article_textblock | 9 |
| Biersorten | unverändert | poi_beer_type | 40 |

Warum so:

- **POI-Struktur bleibt erkennbar.** Jede bisherige POI-Gruppe ist jetzt eine Rubrik. Der Gruppeneintrag selbst bleibt mit
  seiner ID als *allgemeiner Eintrag* der Rubrik erhalten (z. B. „Ausflugsziele“ → „Ausflugsziel“, „Geschäfte und Dienstleistung“
  → „Geschäft“, „Sport und Freizeit“ → „Sport“), weil diese Einträge selbst stark genutzt sind (bis 12,8 %). Sie stehen in jeder
  Rubrik oben und nehmen die Sammelbegriffe der Altsysteme auf („Sehenswürdigkeiten“ TTG 15,9 %, „Einkaufen“ TTG 23,6 %).
- **Facetten statt Mischlisten.** Gastronomie trennt Betriebsart und Küche (bisher zwei Unterknoten „Betriebsart“/„Kuechenart“);
  Veranstaltungen trennen Format (Veranstaltungsarten) und Thema (Themen); Pauschalen trennen Thema und Angebotsart.
- **Gemeinsame Aktivitäten.** Wandern, Radfahren, Reiten, Langlauf, Golf … gab es getrennt bei POI, Tour, Veranstaltung und
  beiden Pauschalen. Jetzt gibt es je Aktivität einen Eintrag in „Sport & Freizeit“, den alle diese Objektarten wählen.
  „Tourenarten“ enthält nur noch Wegtypen, die keine Aktivität sind.
- **Unterelemente behalten eigene Rubriken** (Zimmer, Stellplatz, Wegpunkt, Biersorte, Textblock), weil ihre Einträge
  Codes bzw. Kartensymbole sind und nicht mit Betriebsarten verwechselt werden dürfen (Wegpunkt „Burg“ ≠ POI „Burg“).

### Regeln

- **IDs bleiben.** Behaltene Einträge, auch umbenannte und verschobene, behalten ihre ID. Neue Rubriken und der neue Eintrag
  „Wanderunterkunft“ haben eine fest im Skript hinterlegte UUIDv7. Rubriken, deren Bedeutung bleibt, behalten die alte
  Rubrik-ID (Unterkunft, Zimmer, Stellplatz, Gastronomie, Veranstaltung, Tour, Wegpunkt, Pauschale → Themen, Ortsinformation, Artikel, Textblock, Biersorte).
- **Überlebender beim Zusammenlegen:** Eintrag aus dem Standardbaum vor Sammelknoten, sonst der mit der höchsten Nutzung –
  das Skript prüft das. Ausnahme Pflicht-IDs (Basis von Felderweiterungen): Ski-Alpin und Langlauf aus POI überleben, obwohl
  die Pauschalen-/Tour-Einträge mehr Nutzung hatten (in `stats.survivorWithLessUsageBecauseMandatory`).
  Sammel- und Restbegriffe (`ABSORB`) gehen ohne Nutzungsvergleich im passenden Eintrag auf.
- **Beim Zusammenlegen:** Altnamen und Altspalten werden vereinigt, Name des aufgelösten Eintrags wird Altname,
  `migrationInfoUsed` je System/Objektart per Maximum, `schemaOrg`/`description`/`icon`/`x-exchange`/`x-ai` vom Überlebenden,
  sonst vom aufgelösten. `en-GB` wird übernommen, wenn der Überlebende keines hat. Kinder des aufgelösten Eintrags hängen am Überlebenden.
- **Umbenennungen** (Singular, eine Sache je Eintrag, Schreibfehler): Der alte Name wird immer Altname. Ändert sich die
  Bedeutung des Namens (z. B. „Erholung und Gesundheit“ → „Kur- und Gesundheitseinrichtung“), wird `en-GB` neu gesetzt und
  die übrigen Übersetzungen entfallen; sonst bleiben alle Übersetzungen.
- **Altnamen eindeutig je Objektart:** Ein Altnamen-Text (getrimmt, ohne Groß-/Kleinschreibung) steht je Objektart an höchstens
  einem gewählten Eintrag. Konflikte wurden zum spezifischeren Eintrag aufgelöst, siehe unten.
- **Pflicht-IDs:** Bergbahn, Burg, Freibad, Golf, Hallenbad, Kirche, Kloster, Langlauf, Museum, Schifffahrt, See, Ski-Alpin,
  Therme, Video, Weingut (von `poi` gewählt) und Karten (von `article`) sind vorhanden, keine Rubrik und gewählt.
- **Selbstprüfung im Skript:** IDs eindeutig und UUID, jeder Eintrag hat einen deutschen Namen, Pflicht-IDs, Altnamen-Eindeutigkeit
  je Objektart, jede TTG-Altspalte genau einmal und von der richtigen Objektart gewählt, keine leere Rubrik, Objektarten ohne
  bisherige Auswahl wählen weiter nichts, `remap` zeigt nur auf vorhandene Einträge, jeder Sammelknoten-Eintrag ≥ 0,1 % ist entschieden.

### Auswahl je Objektart (`choices`)

| Objektart | wählt |
|---|---|
| hotel | Unterkunft, Tagungs- & Veranstaltungsort |
| hotel_room, hotel_holiday_apartment | Zimmer & Wohneinheit |
| hotel_pitch | Stellplatz |
| hotel_package | Themen, Sport & Freizeit, Spezialangebot |
| gastro | Gastronomie, Küche, Gasthof, Hütte (mit Berghütte, Skihütte), Bäckerei, Diskothek, Club |
| event | Veranstaltungsarten, Themen, Sport & Freizeit, Betriebsbesichtigung |
| tour | Tourenarten, Sport & Freizeit |
| poi | alle POI-Rubriken (Ausflugsziele … Interaktiv & Medien, Tagungs- & Veranstaltungsort), Führung, Festspiel, Themenweg, Vinothek |
| package | Themen, Angebotsarten, Sport & Freizeit, Veranstaltungsarten, Museum, Schifffahrt, Betriebsbesichtigung, Sehenswürdigkeit, Zoo, Handwerk |
| article | Artikelarten, Themen, Sport & Freizeit, Interaktiv & Medien, Sehenswürdigkeit, Museum |
| city | Orte |
| tour_waypoint / article_textblock / poi_beer_type | Wegpunkt-Symbole / Textblock-Layouts / Biersorten |
| hotel_boat | nichts mehr (Boot1/Boot2 entfallen) |
| übrige Unterelemente (conference_room, additional_service, transfer, city_district, Lade-/Seilbahn-/Schneeberichte, Zertifikate) | nichts (wie bisher) |

`hotel_room_print` und `hotel_holiday_apartment_print` gibt es nicht mehr.

### Zusammenlegungen

2.076 Einträge, davon 333 aus dem Standardbaum. Typische Fälle:

- **Schreibvarianten und Singular/Plural:** Aparthotel ← Apartment-Hotel, Apart-/Apartmenthotel, Aparthotel/Apartmenthotel, Apparthotel;
  Gourmetrestaurant ← Gourmet-Restaurant; Freilichtmuseum ← Freichlichtmuseum, Freiluftmuseum; Multivisionsvortrag ← Mulitvisionsvortrag;
  Weihnachtsmarkt ← Adventmarkt, Adventsmarkt, Advent/Christkindlmarkt; Bierfest ← Bierfeste; Skischule ← Skischulen, Ski-Schule.
- **Synonyme:** Kneipe ← Pub; Privatzimmer ← Privatvermieter, Ferienzimmer; Straußwirtschaft ← Heuriger/Buschenschank,
  Besenwirtschaft, Heckenwirtschaft; Bank ← Geldinstitut, Banken/Geld; Zoo ← Zoo/Tierpark, Tierparks, Tiergarten;
  E-Auto-Ladestation ← E-Tankstelle, eTankstelle, Stromtankstelle(n), Elektrotankstellen; Flughafen ← Flugplatz.
- **Gleiche Sache über Module hinweg:**
  - Gasthof (Unterkunft + Gastronomie), Berghütte, Landgasthof – jetzt von hotel und gastro gewählt.
  - Themen von Pauschale und Pauschale (Unterkunft): alle 38 Einträge der Unterkunfts-Pauschalen sind in Themen bzw. Sport &
    Freizeit aufgegangen (Wellness, Familie/Familie und Kind/Familienurlaub, Kulinarik/Genuss/Schlemmer/Ge(h)nuss/Kulinarik und mehr,
    Stadt/Städtereise → Stadterlebnis, Special/Spezialangebot, Fit und Aktiv → Aktiv …).
  - Veranstaltungsthemen → Themen: Kultur, Romantik, Wellness, Gesundheit, Gastronomie und Genuss/Gourmet → Kulinarik, Kirche → Religion.
  - Aktivitäten → Sport & Freizeit: Wandern (Tour + Pauschalen + Veranstaltung „Wanderung“), Radfahren (Tour, Pauschalen, Biken,
    Radsport), Reiten (POI, Tour, Pauschalen, Pferdesport), Langlauf, Ski-Alpin, Golf, Angeln, Rodeln, Schneeschuhwandern,
    Wintersport, Wassersport, Motorrad, Inline-Skating, Luftsport, Schießsport, Funsport.
  - Führung (Veranstaltung + POI-Führung mit Unterführungen + „geführte Tour“), Betriebsbesichtigung (POI-Industrie-/
    Werksbesichtigung + Veranstaltungs-Betriebsbesichtigungen), Festspiel (Veranstaltung + POI), Panorama (Artikel + POI),
    Themenweg (POI + Tour).
- **Sammel- und Restbegriffe** (99, `ABSORB`): die 13 „… sonstige“-Einträge unter POI/Sonstiges und 20 unter Veranstaltung/Sonstiges
  gehen in ihren Zieleintrag auf (z. B. „Musik sonstige“ → Musik, „Unterhaltung sonstige“ → Kultureinrichtung), ebenso
  Mischbezeichnungen wie „Wanderungen / Führungen“ → Führung oder „Cafés und Bistros“ → Bistro.

### Aus den Sammelknoten übernommen

Kriterien: maximale Nutzung ≥ 0,1 % in einem System **und** ein echter, wiederverwendbarer Tourismusbegriff, der im Standardbaum
fehlte. Darunter wurden nur klar generische Begriffe übernommen (z. B. Tiny House, Glamping, vietnamesisch, Wasserfall, Kurpark).
Synonyme eines vorhandenen Eintrags wurden nicht übernommen, sondern Altname. Namen wurden in den Singular bzw. auf eine Sache
gebracht (alter Name bleibt Altname). In Klammern: alter Name, wenn umbenannt.

- **Unterkunft (14):** Hütte (Almwirtschaft/Hütte; TTG Gastronomie 6,1 %, TTG Unterkunft „Hütte“ 3,4 %), Besondere Unterkunft
  mit Baumhaus, Glamping, Hausboot, Tiny House; Boardinghouse (Boardinghaus), Gruppenunterkunft, Hostel, Pilgerherberge,
  Radunterkunft (Radfreundliche Unterkünfte), Reiterhof, Selbstversorgerhütte, Winzerhof.
- **Zimmer & Wohneinheit (1):** Familienzimmer.
- **Tagungs- & Veranstaltungsort (3):** Veranstaltungsort (Veranstaltungszentren, TTG 10,6 %), Eventlocation (Location, TTG 4,5 %), Tagungshaus (Tagungs- / Seminarhaus).
- **Gastronomie (14):** Wirtshaus (Gasthaus/Wirtshaus, TTG 29,6 %), Imbiss (Buffet/Imbiss/Fastfood, TTG 14,4 %),
  Sonstiger Gastronomiebetrieb (TTG 10,0 %), Konditorei, Pizzeria, Jausenstation, Straußwirtschaft (Heuriger/Buschenschank),
  Mostschänke, Steakhouse (Steakhouse & BBQ), Landcafé (Hof-/Mühlen-/Landcafé), Kaffeerösterei, Trinkhalle (Trinkhalle/Büdchen),
  Strandbar, Erlebnisgastronomie.
- **Küche (21):** amerikanisch, arabisch, balkanisch (Balkan), chinesisch, europäisch (European), Fischküche (Fisch/Meeresfrüchte),
  gehobene Küche (gehoben), gutbürgerlich, mexikanisch, saisonale Küche (saisonal), schweizerisch (Schweizer Küche), spanisch,
  südamerikanisch (South American), thailändisch, vietnamesisch, Wildküche (Wildspezialitäten), österreichisch (Austrian);
  unter regionale Küche: alpenländisch (Alpenküche), bayerisch, fränkisch, schwäbisch (schwäbische Küche).
- **Ausflugsziele & Sehenswürdigkeiten (16):** Bauwerk (Bauwerke/Gebäude, TTG 10,3 %), Kapelle (Kapelle/Marterl), Schaubetrieb
  (Schaubetriebe/Bergwerke), Brennerei (Schnapsbrennerei), Altstadt (Historischer Stadtkern), Brunnen (Brunnen/Wasserstelle),
  Brücke, Fachwerkhaus, Friedhof, Herrenhaus (Herrenhaus/Landsitz), Leuchtturm, Mühle, Platz, Ruine, Schleuse, Skulptur.
- **Kultur & Unterhaltung (2):** Galerie, Konzerthaus (Konzerthaus/Veranstaltungshaus).
- **Natur & Landschaft (12):** Natursehenswürdigkeit (Natur-Sehenswürdigkeiten, TTG 4,9 %), Strand, Naturpark, Geopark, Wald, Moor,
  Heide, Fluss, Wasserfall, Klamm (Klamm/Schlucht), Kurpark, Schlosspark.
- **Sport & Freizeit (13):** Eisstockschießen (Eisstock-Bahn), Klettersteig, Kletterhalle, Spaziergang, Trailrunning, Yoga, Grillplatz,
  Segeln, Stand-up-Paddling (SUP), Tauchen (Tauch-Basis), Surfen (Surf-Basis), Wasserski (Wasserski-/Wakeboard-Basis), Canyoning.
- **Baden, Wellness & Gesundheit (3):** Badestelle (Badegewässer), Wellnessanlage (Wellnesslandschaft), Kosmetikstudio (Kosmetik/Beauty/Massagen).
- **Einkaufen & Dienstleistung (24):** Dienstleistung (Dienstleistungen, TTG 14,0 %), Bekleidungsgeschäft, Friseur, Kfz-Werkstatt,
  Blumengeschäft, Schuhgeschäft, Trafik, Juwelier, Bioladen, Buchhandlung, Drogerie, Einrichtungsgeschäft, Optiker, Fotogeschäft,
  Reisebüro, Fahrradgeschäft, Spielwarengeschäft, Fotograf, Gartenfachmarkt, Reinigung, Sportgeschäft, Antiquitätengeschäft,
  Einkaufszentrum, Käserei. (Herkunft fast durchweg die detaillierte TTG-Branchenliste.)
- **Mobilität & Service (4):** Verleih (Verleihe), Rastplatz, Anlegestelle, Hafen.
- **Öffentliche Einrichtungen (6):** Verein (TTG 6,3 %), Behörde (Behörden/Institutionen), Notdienst (Notdienste), Apotheke, Post, Tourismusorganisation.
- **Interaktiv & Medien (1):** Bildergalerie.
- **Veranstaltungsarten (31):** Unterhaltungsveranstaltung (Vergnügungsveranstaltung, TTG 17,3 %), Kabarett, Gottesdienst
  (Gottesdienst, Messe), Vereinsveranstaltung (Vereine), Kulinarisches Fest, Fasching, Diskussion, Festival, Kreativkurs,
  Sportkurs, Verkostung (Degustation, Verkostung), Rundfahrt (Besondere Stadtrundfahrten), Versammlung, Handwerkskurs, Workshop,
  Kochkurs, Tag der offenen Tür, Sommerfest, Umzug (Folklore, Umzug), Informationsveranstaltung, Oper, Kindertheater,
  Bergführung (Berg- und Skiführer), Prozession, Zirkus, Almabtrieb, Figurentheater, Vernissage, Weltmusikkonzert,
  Schützenfest, Erntedankfest.
- **Themen (24):** Musik (Musikveranstaltung, TTG 28,1 %), Lifestyle, Ernährung, Jahreszeit (als Zwischenknoten über Frühling …
  Silvester), Fasten, Land & Leute, Stütz- und Bewegungsapparat, Silvester, Kunst, Literatur, Herz-Kreislauf, Ostern, Bildung,
  Atemwege, Schönheit, Wein, Shopping, Massage, Gesellschaft, Prävention, Maritim, Geschichte (Historie), Rehabilitation, Technik.
- **Angebotsarten (7):** Rahmenprogramm (TTG 27,0 %), Vereins- und Betriebsausflug (TTG 15,9 %), Schulausflug (TTG 10,2 %),
  Incentive, Kurzurlaub, Eintrittskarte (Tickets), Geschenkgutschein (Geschenkideen).
- **Tourenarten (6):** Stadtrundgang, Fernwanderweg, Rundweg, Fernradweg, Pilgerweg, Gesundheitsweg.
- **Artikelarten (7):** News, Highlight (Top Highlight), Amtliche Bekanntmachung, FAQ, Wissenswertes, Pressemitteilung, Broschüre.

Daneben wurden 824 relevante Sammelknoten-Einträge zu Altnamen, z. B. TTG „Wanderweg“ (56,1 %) → Wandern, „Rad-Tour“ → Radfahren,
„Nordic-Walking-Strecke, Laufstrecke“ → Laufen, „Loipe“ → Langlauf, „Sport und Freizeit“ (Pauschale 40,2 %) → Sport,
„Führungen“ (Pauschale 17,5 %) → Führung, „Vorträge“ (14,4 %) → Vortrag, „Italian“ → italienisch, „Bauernladen“ → Hofladen.

### Weggefallen

| Gruppe | Anzahl | markante Beispiele |
|---|---:|---|
| Druck-Dubletten und Buchstaben-Codes | 30 | Rubriken „Zimmer (Druck)“, „Ferienwohnung“, „Ferienwohnung (Druck)“ (E, Z, D …), „Boot“ (Boot1/Boot2). Codes stehen in `remap` auf der Zimmerart mit gleichem OBJECT_TYP-Wert. |
| Containernamen im Standardbaum | 5 | Betriebsart, Kuechenart, Angebotsart (Inhalt jeweils als Rubrik), POI/Sonstiges, Veranstaltung/Sonstiges (Inhalt aufgegangen) |
| Marke, Projekt, kundenspezifisch (Standardbaum) | 20 | Swiss Deluxe Hotel, Typisches Schweizer Hotel, Spitalkirche, MeineCardPlus-Freizeitbetrieb Kultur, Party 7054, Walpurgismarkt, Weserfähren, Teufelsmauergarten, Donaustädte, Goldsteig, Blog-Themen mit Produktnamen (one.conference, one.wiki, tourism.report, TYPO3, Zoho …) |
| Fehlzuordnung / kein Tourismusbegriff | 8 | „Fenster, Türen und Wintergärten“ und „Biergarten“ unter Garten, Campingparks, Hundeschulen, Arbeitsmarkt, Tierpensionen/-schulen |
| Merkmal statt Kategorie (Standardbaum) | 2 | Tour „Barrierefrei“ (gibt es als Merkmal), „nächster Bahnhof“ |
| Restkategorie/Zielgruppe ohne Ziel | 2 | „Verkaufsveranstaltung sonstige“, „Bürgerangebote sonstige“ |
| Sammelknoten: Container/Sammelbegriff | 71 | Unterkünfte (TTG 94,6 %), Infrastruktur (TTG 36,8 %), Themen sonstige, Themen, Sonstiges, Allgemein, Gastronomie, Unterkunftskategorie, Gastgeber, Übernachten, Veranstaltung, Highlights |
| Sammelknoten: kundenspezifisch | 63 | Regionen und Orte (Osnabrücker Land, Neustadt A-Z, Kieler Innenstadt), Projekte/Marken (Schwarzwald Plus, Erholungs-Reich, Science Comes to Town, UsedomCard, KielGutschein), Personenverzeichnis eines Kulturportals (Kulturschaffende, Komponist:innen, Band / Gruppe) |
| Sammelknoten: Merkmal, Zielgruppe, Dauer, Ausstattung | 51 | Dauer, Tageserlebnis, „3 Tage“, Mittagstisch, bio, glutenfrei, Abholservice, Nichtraucher-Lokalität, Senioren, Paare, Familientour, Qualitätswanderwege, Bürgerangebote |
| Sammelknoten: gehört zu anderer Objektart | 13 | POI „Ort“, „Gastronomie“, „Restaurants“, „Wohnmobilstellplatz“, Gastronomie „Hotel“, „Direktvermarkter“ |
| Sammelknoten: unter 0,1 % ohne Einzelentscheidung | 5.738 | Unterkunft 141, Veranstaltung 1.151, Gastronomie 357, Tour 198, POI 3.314, Pauschale 290, Artikel 287 – überwiegend Einzelnamen, Orte, Projekte, Kombinationen |

Die vier TTG-Spalten des Projekts Kulturhauptstadt 2024 (`CATEGORY_CULTUREINMOTION`, `GLOBALOKAL`, `POWERANDTRADITION`,
`SHARINGSALZKAMMERGUT`) sind bewusst nicht übernommen.

### TTG-Altspalten

| Spalte | Eintrag | Objektart |
|---|---|---|
| CATEGORY_KINDERHOTEL | Familienhotel (Altname „Kinderhotel“ ergänzt) | hotel |
| CATEGORY_REITEN | Reiterhof (neu aus Sammelknoten) | hotel |
| CATEGORY_WANDERN | Wanderunterkunft (neu, UUIDv7) | hotel |
| CATEGORY_BAUERNHOF | Bauernhof | hotel |
| CATEGORY_PRIVATZIMMER | Privatzimmer (bisher „Privatvermieter“) | hotel |
| CATEGORY_AUFFUEHRUNG | Aufführung (Veranstaltungsarten › Bühnenkunst) | package |
| CATEGORY_BETRIEBSBESICHTIGUNG | Betriebsbesichtigung | package |
| CATEGORY_FUEHRUNG | Führung | package |
| CATEGORY_KULINARIK | Kulinarik | package |
| CATEGORY_MUSEUM | Museum | package |
| CATEGORY_MUSIK | Musik (Themen › Kultur) | package |
| CATEGORY_NATUR | Natur | package |
| CATEGORY_RUNDFAHRT | Rundfahrt (Veranstaltungsarten › Ausflug) | package |
| CATEGORY_SCHIFFFAHRT | Schifffahrt | package |
| CATEGORY_SPORT | Sport | package |
| CATEGORY_STADTERLEBNIS | Stadterlebnis | package |
| CATEGORY_TECHNIK | Technik | package |
| CATEGORY_WORKSHOP | Workshop | package |
| CATEGORY_ZEITGESCHICHTE | Geschichte (Themen › Kultur) | package |

### Gelöste Altnamen-Konflikte

| Text | Konflikt | Lösung |
|---|---|---|
| Sport & Aktiv | Sport ↔ Aktiv | bleibt bei Sport (stand dort schon), Artikel-Eintrag zu Sport |
| Kongress / Kurs / Seminar | Kurs ↔ Tagung | bleibt bei Kurs (Altname des Standardeintrags) |
| Wein & Genuss | Kulinarik ↔ Wein | gehört zum spezifischeren Wein, bei Kulinarik entfernt |
| Bootstour | Wasserwandern ↔ Schifffahrt | beide Bootstour-Einträge zu Wasserwandern |
| Ausstellung, Sonderausstellung | Museum ↔ Veranstaltungsart | POI-Einträge zu Sammlung statt Museum |
| Park & Ride, Park + Ride | standen am Park | zu Parkmöglichkeit verschoben |
| Haus und Garten, Garten & Haustier, Garten/Heimwerken, Haus, Garten und Tiere | standen am Garten | zu Gartenfachmarkt verschoben |

### Zahlen vorher/nachher

Vorher je alter Rubrik (Standardbaum / Sammelknoten) und wohin die behaltenen Einträge gingen:

| alte Rubrik | Standard | Sammelknoten | behalten | zusammengelegt/umgeschlüsselt | entfallen | behaltene Einträge jetzt in |
|---|---:|---:|---:|---:|---:|---|
| Unterkunft | 54 | 283 | 57 | 123 | 157 | Unterkunft 53, Tagungs- & Veranstaltungsort 3, Zimmer & Wohneinheit 1 |
| Zimmer | 10 | 0 | 10 | 0 | 0 | Zimmer & Wohneinheit 10 |
| Zimmer (Druck) | 10 | 0 | 0 | 10 | 0 | – (Codes in `remap`) |
| Ferienwohnung | 9 | 0 | 0 | 9 | 0 | – (Codes in `remap`) |
| Ferienwohnung (Druck) | 9 | 0 | 0 | 9 | 0 | – (Codes in `remap`) |
| Pauschale (Unterkunft) | 40 | 0 | 0 | 38 | 2 | – (in Themen / Sport & Freizeit aufgegangen) |
| Stellplatz | 3 | 0 | 3 | 0 | 0 | Stellplatz 3 |
| Boot | 2 | 0 | 0 | 0 | 2 | – |
| Veranstaltung | 287 | 1.583 | 197 | 488 | 1.185 | Veranstaltungsarten 154, Sport & Freizeit 29, Themen 14 |
| Gastronomie | 65 | 567 | 87 | 154 | 391 | Gastronomie 46, Küche 36, Unterkunft 5 |
| Tour | 45 | 370 | 37 | 167 | 211 | Sport & Freizeit 29, Tourenarten 8 |
| Wegpunkt | 76 | 0 | 76 | 0 | 0 | Wegpunkt-Symbole 76 |
| POI | 394 | 3.971 | 343 | 655 | 3.367 | Ausflugsziele 63, Öffentl. Einrichtungen 49, Kultur 47, Sport 45, Natur 43, Einkaufen 42, Mobilität 30, Baden/Wellness 11, Medien 5, Veranstaltungsarten 4, Tourenarten 2, Tagung 2 |
| Biersorte | 40 | 0 | 40 | 0 | 0 | Biersorten 40 |
| Ortsinformation | 5 | 0 | 5 | 0 | 0 | Orte 5 |
| Pauschale | 52 | 651 | 52 | 326 | 325 | Themen 30, Angebotsarten 11, Sport & Freizeit 10, Veranstaltungsarten 1 |
| Artikel | 50 | 463 | 53 | 125 | 335 | Artikelarten 46, Themen 5, Interaktiv & Medien 2 |
| Textblock | 9 | 0 | 9 | 0 | 0 | Textblock-Layouts 9 |
| **Summe** | **1.160** | **7.888** | **969** | **2.104** | **5.975** | + 1 neuer Eintrag (Wanderunterkunft) = 970 |

(„Zusammengelegt/umgeschlüsselt“ = Einträge in `remap`, inkl. 28 Buchstaben-Codes. Die 7 Sammelknoten selbst sind nicht mitgezählt.)

Nachher je Rubrik: Unterkunft 59, Zimmer & Wohneinheit 11, Stellplatz 3, Gastronomie 46, Küche 36, Ausflugsziele &
Sehenswürdigkeiten 63, Kultur & Unterhaltung 47, Natur & Landschaft 43, Sport & Freizeit 113, Baden, Wellness & Gesundheit 11,
Einkaufen & Dienstleistung 42, Mobilität & Service 30, Öffentliche Einrichtungen 49, Tagungs- & Veranstaltungsort 5,
Interaktiv & Medien 7, Veranstaltungsarten 159, Tourenarten 10, Wegpunkt-Symbole 76, Themen 49, Angebotsarten 11, Orte 5,
Artikelarten 46, Textblock-Layouts 9, Biersorten 40 – zusammen 970.

### Offene Punkte und Empfehlungen

1. **Ferienwohnungs-Codes:** `hotel_holiday_apartment` wählt jetzt die Zimmerarten. Annahme: Die Buchstaben unter „Ferienwohnung“
   sind dieselbe OBJECT_TYP-Codeliste wie bei „Zimmer“ (identische Buchstaben, ohne M); deshalb zeigen sie in `remap` auf die
   Zimmerart mit gleichem Code. Bitte mit den Altdaten bestätigen – falls die Codes bei Ferienwohnungen etwas anderes bedeuten,
   die Remap-Einträge streichen und eigene Wohnungsarten anlegen.
2. **Ganze Rubrik „Sport & Freizeit“ für alle Aktivitäts-Objektarten.** Tour, Veranstaltung, Pauschale und Artikel sehen dadurch auch
   Anlagen wie Kegeln oder Kinderspielplatz. Wer das enger will, ersetzt in `CHOICES` die Rubrik durch die Aktivitätsfamilien
   (Wandern, Radfahren, Laufen, Wintersport, Wassersport, Bergsport, Reiten …).
3. **Einträge in fremden Rubriken:** POI wählt Führung und Festspiel (Veranstaltungsarten), Themenweg (Tourenarten) und Vinothek
   (Gastronomie); gastro wählt Gasthof/Hütte (Unterkunft) und Bäckerei; Pauschale wählt Museum, Schifffahrt usw. Prüfen, ob die
   Oberfläche des Schema Managers das gut darstellt.
4. **Nutzungsstarke Container ohne Ziel:** „Unterkünfte“ (TTG 94,6 %), „Infrastruktur“ (36,8 %), Angebotsart (d1 24 %), POI/Sonstiges (2,2 %),
   „Themen sonstige“ (13,4 %), „Bürgerangebote“ (zusammen 1,7 % der d1-Veranstaltungen) entfallen bewusst. Stichprobe empfohlen, ob
   betroffene Objekte daneben eine spezifische Kategorie haben.
5. **schema.org-Werte** sind nach Regel übernommen, einige alte sind fragwürdig und sollten geprüft werden: Theater = MovieTheater,
   Fest = DanceEvent, Party = Festival, Historische Stätte/Sehenswürdigkeit = „LandmarksOrHistoricalBuilder“ (Tippfehler), Kulinarik
   erbt FoodEvent von der Veranstaltungs-Gastronomie (passt für Pauschalen/Artikel nur bedingt), Sport erbt SportsActivityLocation.
6. **Englische Namen:** nur vorhandene `en-GB` übernommen, für Rubriken und bedeutungsändernde Umbenennungen neu gesetzt. Die meisten
   übernommenen Sammelknoten-Einträge haben noch kein `en-GB`; Schreibfehler im Bestand (z. B. „Nautre Park Info Centre“) sind unverändert.
7. **Unter 0,1 % pauschal gestrichen:** 5.738 Einträge ohne Einzelentscheidung (viele Varianten darunter sind trotzdem als
   Altnamen erfasst, weil sie gezielt in `MERGE` stehen). Vereinzelt bleiben generische Begriffe ohne Ziel, z. B. Verkaufsoffener
   Sonntag, Kochshow, Thementag. Bei Bedarf in `MERGE` bzw. `ADOPT` nachtragen; das Skript prüft die Namen.
8. **Neue bzw. dünn belegte Einträge:** „Wanderunterkunft“ hat außer der Spalte CATEGORY_WANDERN keine Altnamen; „Radunterkunft“
   enthält auch „Bett & Bike“ (eigentlich ein Gütesiegel) – ggf. als Merkmal führen.
9. **Herstellerspezifisches in Artikelarten:** one.intelligence Marketplace/KI Wizard (mit `x-ai`), TYPO3-Page/-Story und die B2B-Blogthemen
   (Datenbank, IT, KI, SEO …) sind geblieben, weil sie funktional genutzt werden; für einen allgemeinen Tourismus-Standard wäre ein
   eigener Herstellerkatalog sauberer.
10. **Grenzfälle der Zuordnung**, die eine fachliche Sicht verdienen: Gasthaus → Gasthof, aber Gasthaus/Wirtshaus → Wirtshaus;
    Lebenskraft/Kraft tanken → Erholung; Musikveranstaltung → Thema Musik (Format bleibt Konzert); Kreativ → Kreativkurs;
    Sport als allgemeiner Eintrag für POI-Anlagen und Sportveranstaltungen zugleich.

## Globaler Merkmalbaum „destination.one-tourism-default“

Ergebnis von `build_features.py` (Eingabe: `tourism.json`, Format ADR 0011). Das Skript ist reproduzierbar
(`python -I build_features.py <tourism.json> <out.json>`, nur Standardbibliothek); alle Entscheidungen stehen als Tabellen
im Skript, diese Doku fasst sie zusammen. Ausgabe `features.json` mit `features` (Rubriken), `choices` (Auswahl je
Objektart), `remap` (alte ID → überlebende ID) und `stats`.

### Zahlen vorher / nachher

| | vorher | nachher |
|---|---:|---:|
| Rubriken (oberste Ebene) | 20 (Global + je Modul/Unterelement) | 32 (thematisch + Unterelemente) |
| Untergruppen | – | 70 (neue Zwischenknoten, UUIDv7) |
| Einträge gesamt | 15.651 | 1.746 |
| davon in Sammelknoten „Nicht im Merkmalbaum (DB)“ / „Ja/Nein ohne Merkmalbaum“ | 13.291 | 0 |
| davon strukturierte Einträge inkl. Gruppenknoten | 2.360 | – |
| davon Felderweiterungen (15 Einträge mit 380 Unterpunkten, unverändert) | 395 | 395 |
| Merkmale ohne Felderweiterungen | – | 1.351 |

- **Zusammengelegt:** 685 Einträge sind aus mehreren alten Einträgen entstanden; 3.307 alte IDs stehen in `remap`.
  329 davon fassen mindestens zwei Einträge des strukturierten Baums zusammen (655 aufgelöste), 209 über Modulgrenzen
  hinweg (z. B. Global + Unterkunft + POI).
- **Aus den Sammelknoten übernommen:** 2.555 der 3.557 Kandidaten mit Nutzung ≥ 0,1 % (dazu einige Ja/Nein-Spalten
  unter 0,1 % über Regeln). 2.652 Sammel-Einträge wurden Synonyme bestehender Merkmale (Altname bzw. Altspalte),
  301 wurden neue Merkmale. Weitere 32 TTG-Felder (Ja/Nein-Spalten, bisher Felder) hängen als Altspalte an Merkmalen, 11 Merkmale
  entstehen nur daraus (feste UUIDv7).
- **schema.org:** 90 Merkmale mit `schemaOrg` (vorher 156 Einträge, viele davon Dubletten, die jetzt zusammenliegen);
  34 Werte neu gesetzt oder korrigiert.
- **Altnamen-Konflikte:** 4 per Regel aufgelöst, ohne dass eine Objektart einen Text verliert.

### Aufbau

Die oberste Ebene ist thematisch. Eine Rubrik wird nie an einem Objekt gesetzt; die Untergruppen (Zwischenknoten mit
neuer UUIDv7, ohne migrationInfo) ordnen nur. Ein Eintrag kann von beliebig vielen Objektarten gewählt werden.

| Rubrik | Untergruppen | Einträge | wählen u. a. |
|---|---|---:|---|
| Themen | – | 62 | alle Hauptarten |
| Saison & Anlässe | Jahreszeiten, Feiertage & Anlässe | 18 | alle Hauptarten |
| Highlights | – | 14 | alle Hauptarten |
| Eignung & Zielgruppen | Gästegruppen, Eignung, Haustiere, Sinus-Milieus & Segmente | 52 | alle Hauptarten |
| Familie & Kinder | – | 21 | hotel, gastro, poi, event, tour, package, Zimmer, FeWo |
| Barrierefreiheit | Einstufung, Ausstattung & Hilfen | 72 | alle Hauptarten, Zimmer, FeWo, Tagungsraum |
| Sprachen | – | 34 | alle Hauptarten |
| Zahlungsmöglichkeiten | – | 42 | hotel, event, gastro, tour, poi, package |
| Preise & Ermäßigungen | Eintritt & Tickets, Ermäßigungen, Preisniveau | 25 | hotel, event, gastro, tour, poi, package |
| Ausstattung | Allgemein, Gastronomie im Haus, Internet & Medien, Rauchen, Ambiente & Stil, Camping & Wohnmobil | 89 | hotel, gastro, poi, event … |
| Zimmer- & Wohnungsausstattung | Schlafen, Bad, Küche, Medien & Kommunikation, Komfort & Einrichtung, Balkon & Außenbereich, Lage im Haus & Blick | 105 | Zimmer, FeWo (ganz), hotel (was es bisher hatte) |
| Service | Serviceleistungen, Buchung & Aufenthalt, Sortiment | 53 | hotel, gastro, poi, event … |
| Küche & Verpflegung | Verpflegung, Gastronomische Angebote, Küchenrichtung, Ernährung & Unverträglichkeiten, Regionale & eigene Produkte, Speisekarte verfügbar in | 81 | hotel, gastro |
| Freizeit & Sport | Sport & Spiel, Reiten, Wasser & Strand, Winter, Rad & Motorrad, Unterhaltung | 67 | hotel, gastro, poi |
| Wellness & Gesundheit | – | 26 | hotel, gastro, poi, city |
| Lage | – | 33 | hotel, event, gastro, tour, poi, package |
| Anreise & Mobilität | Parken, Öffentlicher Verkehr & Erreichbarkeit, E-Mobilität | 26 | alle Hauptarten außer city |
| Öffnung & Ruhetage | – | 20 | hotel, event, gastro, tour, poi |
| Tagung & Gruppen | – | 15 | hotel, gastro, … |
| Nachhaltigkeit | – | 21 | hotel, gastro, poi, event … |
| Zertifikate & Gütesiegel | Nachhaltigkeit & Umwelt, Service- & Qualitätssiegel, Klassifizierung, Wandern & Rad, Wellness & Gesundheit, Kulinarik, Veranstaltungen, Weitere Gütesiegel, Ortsprädikate | 106 | alle Hauptarten |
| Kooperationen & Mitgliedschaften | – | 25 | hotel, gastro, poi, … |
| Tour-Eigenschaften | Eigenschaften, Tourart & Dauer, Anforderungen, Wegbelag, Landschaft & Erlebnis, Winter, Bike-Strecken & Segmente | 89 | tour (einzelne Einträge auch andere) |
| Veranstaltungs-Infos | Allgemein, Status, Ort & Wetter, Einlass & Bewirtung, Service vor Ort, Musikrichtung | 94 | event |
| Inhalte & Medien | – | 5 | article |
| **Unterelemente** | | | |
| Tagungsraum | Tagungstechnik, Art des Raumes, Bestuhlung, Lage im Gebäude | 65 | hotel_conference_room (ganz), hotel |
| Stellplatz | – | 2 | hotel_pitch |
| Boot | Ausstattung, Treibstoff + Wechseltage 1–3 (unverändert) | 59 | hotel_boat |
| Verpflegungsart (Pauschale) | – | 6 | hotel_package, package |
| Biersorte | – | 23 | poi_beer_type |
| Felderweiterungen | – | 395 | je Felderweiterung ihr Eintrag |
| Textblock | – | 1 | article_textblock |

#### Warum so

- **Thematisch statt je Modul:** Die alten Modulrubriken enthielten dieselben Dinge mehrfach (WLAN, Parkplatz,
  Haustiere, Sprachen, Zahlarten, Barrierefreiheit …). Jetzt gibt es je Sache einen Eintrag; welche Objektart ihn sieht,
  steuert `choices`.
- **Haus und Zimmer getrennt, wo der Kontext zählt:** „Ausstattung“ beschreibt den Betrieb/das Haus (Terrasse, Safe an der
  Rezeption, Klimaanlage in öffentlichen Bereichen, Sauna, Kamin im Aufenthaltsraum), „Zimmer- & Wohnungsausstattung“ die
  Wohneinheit (Balkon, Safe im Zimmer, Klimaanlage, eigene Sauna, Kamin im Zimmer). Ein Hotel mit Sauna ist etwas anderes
  als eine Ferienwohnung mit eigener Sauna; für Suche und Ausspielung zählt der Unterschied. Gleiches ohne Kontext-
  unterschied (Kühlschrank, Toaster, Kinderbett, Bettwäsche) liegt einmal da und wird von Hotel, Zimmer und FeWo gewählt
  (Ferienwohnungen werden oft als Objektart `hotel` gepflegt, deshalb wählt `hotel` die Zimmer-Merkmale, die es bisher
  über eigene Einträge oder Kundentexte hatte).
- **Unterelement-Rubriken** nur, wo die Merkmale nur dort Sinn ergeben: Tagungsraum (Technik, Raumart, Bestuhlung),
  Stellplatz, Boot (inkl. Wechseltage, unverändert übernommen), Verpflegungsart der Pauschale (Unterkunft – Pauschale
  „Verpflegung“ der Objektart `package` ist dieselbe Sache und liegt mit drin), Biersorte, Textblock.
- **Felderweiterungen:** Die 15 Einträge „<Name> (Felderweiterung)“ bleiben mit gleicher ID und allen Unterpunkten in der
  Rubrik „Felderweiterungen“ und werden weiter von ihrer Felderweiterung gewählt (`poi_mountain_railway` → „Bergbahn
  (Felderweiterung)“ usw.). Ihre Unterpunkte (Spalten `Addon_*`) sind feldspezifisch und wurden nicht mit globalen
  Einträgen verschmolzen (siehe offene Punkte).
- **Sinus-Milieus** bleiben als eigene Untergruppe: 30 % Nutzung, Modell ist nicht kundenspezifisch. Alte Milieu-Namen
  anderer Kunden (Liberal-Intellektuelle, Sozialökologische, Konservativ-Etablierte, Bürgerliche Mitte) sind auf die
  heutigen Milieus gelegt.

### Regeln (so arbeitet das Skript)

1. **Platzierung** (`PLACE`): Jede Gruppe des alten Baums hat eine Zeile „Pfad | * | Ziel“, abweichende Einträge eine
   eigene Zeile. Ziel ist eine Untergruppe, optional mit kanonischem Namen („`eignung.gaeste = für Familien`“), oder
   „`- grund`“ (gestrichen) bzw. „`keep`“ (Teilbaum unverändert).
2. **Zusammenlegen = gleicher Cluster:** Einträge mit gleicher Untergruppe und gleichem normalisiertem Namen
   (Groß-/Kleinschreibung, Umlaute, Satzzeichen) werden ein Eintrag.
3. **Überlebender** (behält die ID): Eintrag aus dem strukturierten Baum vor Sammelknoten, dann aus „Global“, dann höchste
   Nutzung. Der Name ist der kanonische Name; die übrigen Sprachen kommen vom Überlebenden bzw. vom gleichnamigen Eintrag
   mit den meisten Sprachen, Englisch für neue Einträge aus `EN`.
4. **Vereinigen:** Altnamen (inkl. Name des aufgelösten Eintrags, sofern er ein Text war – Beschriftungen reiner
   Ja/Nein-Spalten werden kein Altname), Altspalten, `migrationInfoUsed` je System/Objektart per Maximum.
   `migrationInfoLegacyValue`, `schemaOrg`/`schemaOrgValue`, `description`, `icon`, `x-exchange`, `x-ai` vom
   Überlebenden, sonst vom ersten aufgelösten Eintrag, der sie hat.
5. **Werte derselben Spalte:** Einträge mit unterschiedlichem `migrationInfoLegacyValue` werden nie zusammengelegt
   (Assert; z. B. bleiben Nichtraucherlokal / Raucherlokal / Raucherlokal mit Raucherraum = `ROOM_NICHTRAUCHER` J/N/G drei
   Einträge). `true` und „kein Wert“ gelten bei Ja/Nein-Spalten als gleich.
6. **Auswahl (`choices`):** Eine Objektart wählt einen neuen Eintrag, wenn sie einen der zusammengelegten alten Einträge
   gewählt hatte (Sammelknoten zählen für ihr Modul). Daraus wird die kleinste ID-Liste: ganze Rubrik/Untergruppe, wenn
   alles darunter gewählt ist, sonst einzelne Einträge. Ergänzt (`EXTRA_CHOICES`): Sprachen, Highlights, Saison für alle
   Hauptarten, Zahlungsmöglichkeiten für hotel/event/gastro/tour/poi/package, Tagungsraum ganz für
   `hotel_conference_room`, Zimmer- & Wohnungsausstattung ganz für Zimmer und FeWo. Entfernt (`REMOVE_CHOICES`):
   „Haustiere erlaubt“ und „mit Bergbahn erreichbar“ für `hotel_room` (kamen nur über die alte Gruppe „Sonstiges“).
   `hotel_room_print`, `hotel_holiday_apartment_print` und `article_map` fehlen in `choices`.
7. **Altnamen eindeutig je Objektart:** Wählt eine Objektart zwei Einträge mit demselben Text, bleibt er dort, wo sein
   Wegfall keiner Objektart einen Text nimmt, den ihre Altdaten tatsächlich hatten (nach Nutzung gewichtet). Ergebnis:
   4 Fälle, alle ohne Verlust (hotel: „Terrasse“ bei Terrasse / Freisitz statt Terrasse / Gastgarten, „Klimaanlage“ beim
   Zimmer statt öffentliche Bereiche, „Safe“ beim Zimmer-Safe; event: „Outdoor“ beim Thema).
8. **Neue IDs:** Rubriken, Untergruppen und die 11 Merkmale, die nur aus TTG-Feldern entstehen, haben einmal erzeugte
   UUIDv7 (fest im Skript). Alle anderen Einträge behalten ihre ID.

### Zusammenlegungen (Beispiele)

- **Eignung:** „für Familien“ fasst 51 alte Einträge zusammen (Eignung, Zielgruppe, Zielgruppen, Familienfreundlich-Thema,
  Sachsen-Spalte „Familie“, Pauschalen-Segment „Family“, Tour „Familienfreundlich“, TTG `OBJECT_FIT_FAMILIE`/`MITKIND`,
  `INFO_SUITABLE_FAMILIE`, Kundentexte „family friendly“, „Familievriendelijk“, „przyjazne dla rodzin“ …). Ebenso
  für Gruppen, Senioren, Jugendliche, Paare, Kinder je Alter, Geschäftsreisende, Alleinreisende.
- **Parken:** „Parkplatz“ (51) = Unterkunft-Parkplatz, „Parkplätze am Restaurant/POI vorhanden“, „PKW-Parkplatz am Haus“,
  `OBJECT_PARKINGAVAILABLE`, „Privatparkplatz“, „car parking lot“ … Die Negativ-Merkmale („keine Parkplätze …“) bleiben
  eigene Einträge, Restaurant und POI zusammengelegt.
- **WLAN:** „WLAN“, „WLAN kostenlos“, „WLAN kostenpflichtig“ statt rund 60 Varianten (Unterkunft, Gastro, POI,
  Veranstaltung-Service, TTG `FACILITY_SONSTIGE_WLAN_KOSTENLOS`, „WiFi“ 39,9 % …); „WLAN im Zimmer“ bleibt Zimmer-Merkmal.
- **Haustiere:** „Haustiere erlaubt“ (`petsAllowed` true) = Global „Haustiere erlaubt“ + „Tiere (Hunde) erlaubt“ +
  Unterkunft „Haustiere“ + Spezialisierung „Haustiere willkommen“ + „Haustiere willkommen“ 14,5 % …; daneben
  „hundefreundlich“, „Haustiere auf Anfrage“, neu „Haustiere nicht erlaubt“ (25 %).
- **Sprachen:** Sprachkenntnisse (hotel) + Fremdsprachen (event/gastro/poi/city/package) + Sprachen des Autors (article)
  + `BASIC_AVAILABLELANGUAGE_*` + Kundentexte „English“, „Engels“, „Anglais“ … → je Sprache ein Eintrag.
- **Zahlarten:** Zahlungsmöglichkeiten (Global) + Zahlungsmittel (Unterkunft) + Kundentexte; Eurocard → Mastercard,
  Girocard/EC/Bankomat → „EC-Karte (Girocard)“, Lastschrift → SEPA, Reka Card → Reka, PostCard → PostFinance Card.
- **Barrierefreiheit:** die doppelte Einstufungsliste (zwei Spaltensätze `ACCESSIBILITY_*` und `Barrierefreiheit_*`) ist
  eine; „Mindeststandards …“, Tour-Infos und Zimmer „Behindertengerecht“ hängen an den passenden Einstufungen.
- **Zimmer/FeWo:** Zimmer, Ferienwohnung und die Druck-Rubriken → je Ausstattung ein Eintrag (Druck-Einträge aufgelöst).
- **Zertifikate:** gleiche Siegel aus Nachhaltigkeit, Tagungsort-Auszeichnung, Event-Zertifizierung und Unterkunft-
  Klassifizierung (Green Globe, EU Ecolabel, Viabono, DEHOGA Umweltcheck, EMAS, TourCert, ServiceQualität, Bett+Bike,
  Wanderbares Deutschland, radler-/wanderfreundlicher Betrieb …).
- **Saison:** Saison_* (Teutoburger Wald), `OBJECT_SEASON_*` (TTG hotel/gastro), `INFO_PERFECTSEASON_*` (TTG tour) und
  „Empfehlenswert für …“ (article) → Frühling/Sommer/Herbst/Winter (+ Frühwinter, Hochwinter).

### Aus den Sammelknoten aufgenommen

**Kriterien:** Kandidat ist ein Sammel-Eintrag mit Nutzung ≥ 0,1 % in einem System (3.557). Regeln im Skript
(`RULES_TEXT` für Kundentexte, `RULES_COLUMN` für Ja/Nein-Spalten, beide mit optionaler Modul-Einschränkung) ordnen ihn
einem Merkmal zu oder streichen ihn mit Grund; ohne Regel wird ein Text genau dann übernommen, wenn er gleich Name/Altname
genau eines Merkmals ist (bzw. seine Spalte gleich einer Altspalte), modulspezifische Rubriken nur für dieselbe Objektart.
Regeln greifen auch unter der Schwelle (z. B. kleine TTG-Spalten und mehrsprachige Varianten).

- **„Nicht im Merkmalbaum (DB)“** (Unterkunft 9.550, Gastro 2.112, Ort 81 Texte): Die meisten Kandidaten sind Synonyme und
  Übersetzungen (de/en/nl/fr/cs/pl/da) bestehender Merkmale; sie sind jetzt deren Altnamen (1.885 Texte). Neue Merkmale
  daraus u. a.: Heizung, eigenes Badezimmer, Küche, Wasserkocher, Kleiderschrank, Kaffee- und Teezubehör, Streaming-Dienste,
  Rauchmelder, Erste-Hilfe-Kasten, Haustiere nicht erlaubt, für Alleinreisende, am Wanderweg, am Radweg, Strand zu Fuß
  erreichbar, Blickarten (Garten/Berg/See/Meer …), à la carte, Kindermenü, glutenfrei, vegan, saisonale Küche, Tischreservierung,
  Biergarten, Ambiente (gemütlich, modern, familiär …), Barrierefreiheitsdetails aus den Gastro-Checklisten (Stühle mit
  Armlehnen, unterfahrbare Tische, kontrastreiche Speisekarte …). Die Nachhaltigkeits-Checkliste (LED, Solar, Mülltrennung,
  faire Löhne …) hängt an den Einträgen der „Selbstauskunft zur Nachhaltigkeit“.
- **„Ja/Nein ohne Merkmalbaum (Altsystem)“** (670 Spalten übernommen): vor allem die TTG-Spalten `FACILITY_*`, `CATERING_*`,
  `KITCHEN*`, `OBJECT_FIT_*`, `OBJECT_CLOSED_*` (Ruhetage), `OBJECT_SEASON_*`, `INFO_WEGBELAG_*` (Wegbelag),
  `ACCESSIBILITY_*`, `MENU_LANGUAGE_*` (Speisekarte in …), `KITCHENCAT_*` (Küchenrichtung), `FACILITY_REITEN_*`,
  `FACILITY_MOTORRAD_*`, `VAZ_FACILITY_*` (Tagungstechnik), `PRICE_DISCOUNT_*`, `HIGHLIGHT_*`; dazu die `MM_*`-Spalten
  eines Gastro-Kunden (= vorhandene Gastro-Merkmale) und die Event-Zertifikate/-Nachhaltigkeit.

### Weggefallen (mit Gründen)

| Grund | strukturierter Baum | Sammelknoten (gesamt / davon ≥ 0,1 %) | Beispiele |
|---|---:|---:|---|
| Überschrift/Gruppenknoten | 127 | 128 / 103 | „Service“, „Ausstattung Gesamtunterkunft“, „Lage“, „Allgemeine Themen“, Gruppen der alten Bäume |
| kundenspezifisch: Region/Gebiet/Route | 47 | 275 / 188 | Regionale Verortung Teutoburger Wald, einzelne Naturparks Niedersachsens, Gebirgsgruppen (`Albula_Alpen` … 72 Spalten), SubArea Schlei, Donauradweg, Aachen-/Schwarzwald-Texte |
| kundenspezifisch: Projekt/Kampagne | 53 | 101 / 83 | Sachsen-Familienrubriken („Freizeitspaß“, „Das passende Dach“ …), „Barrierefreiheit Sachsen 1_1 …“, Partner-Programme Teutoburger Wald, Quellmärkte TMN, Strand-Interview-Projekt (`INTERVIEW_*`, `STRAND_*`), SGF-Segmente, Kulturhauptstadt/Bruckner-Highlights |
| Gästekarte einzelner Orte | 4 | 93 / 34 | Leipzig Card, ErlebnisCard Bispingen, `PRICE_MEMBER_*CARD_f` (Linz, Pyhrn-Priel, Donau …), Harzcard, OberbayernCard |
| Corona/Hygiene | 27 | 195 / 143 | Gruppe „Hygiene- und Infektionsschutzmaßnahmen“, „geschlossen wegen Corona“, Clean & Safe, Covid-Label, Desinfektions-/Abstandstexte |
| Systemspalte | 1 | 381 / 275 | `Translation_*`, `OnlineImport`, `CopyrightFallback`, `BOOKING_*`, `C_Has*`, `WEB_VALID_*`, „TODO“, Buchungs-/Portal-Optionen, `IsTrackPoint` (Wegpunkt) |
| gehört in ein Feld | 2 | 295 / 75 | Hausregeln/Ruhezeiten, Anzahl Betten/Zimmer, Entfernungen in km, Sterne-Anzahl, „Bis 10 km“, Notfallinfo |
| gehört in den Kategoriebaum | 1 | 104 / 82 | `CATEGORY_*`, Unterkunftsarten („Ferienwohnung“, „Pension“, „Einzelzimmer“ …) |
| Meta-/Negativangabe | 1 | 4 / 4 | „Keine Zertifizierung vorhanden“, „Sonstige“ |
| Druck-/Layout | 1 | – | „Hausprospekt“ |
| unklar / zu unspezifisch | 4 | 14 / 14 | „Cool“, „Exklusiv“, „Sonderaktion“, „Toilettenpapier“, „Zugang mit Schlüssel“ |
| geringe Nutzung, nicht generisch | 3 | 8.748 / 1 | Langläufer der Kundentexte unter 0,1 % ohne Regel |

Außerdem: die Druck-Rubriken „Zimmer (Druck)“ und „Ferienwohnung (Druck)“ sind vollständig in die Zimmer-/FeWo-Merkmale
aufgelöst (IDs in `remap`), die Objektarten `hotel_room_print`/`hotel_holiday_apartment_print` haben keine `choices` mehr.
Die Outdooractive-Report-Detailknoten bleiben als generische Barrierefreiheits-Ausstattung erhalten (Stufenlose Dusche,
Induktive Höranlage, Leitsystem …, auch für Reisen für Alle nutzbar); gestrichen ist nur die Systemspalte „Report zur
Barrierefreiheit ausgeben“.

### TTG-Ja/Nein-Spalten (bisher Felder)

| Spalte(n) | Ziel |
|---|---|
| `COOPERATION_HEUMILCHPARTNERBETRIEB` | Kooperationen › Heumilch-Partnerbetrieb (neu) |
| `COOPERATION_FAMILIENNEST`, `…_FAMILIENNEST_PREMIUM` | Kooperationen › Familiennest (neu) |
| `COOPERATION_GENIESSERHOTELS` | Kooperationen › Genießerhotels (neu) |
| `COOPERATION_TIROLERWANDERHOTELS`, `…_WANDERHOTELS`, `…_WANDERSPEZKALKALPEN`, `…_BERGAKTIV` | Kooperationen › Wanderhotels |
| `COOPERATION_BIKEBETRIEBEZILLERTAL`, `…_BIKESPEZKALKALPEN`, `…_MTBSALZKAMMERGUT`, `…_MOUNTAINBIKEHOTELS`, `…_TOPRADSTOP` | Kooperationen › Bike-Kooperation (Bikehotels) |
| `COOPERATION_ROADBIKEHOLIDAYS` | Kooperationen › Rennrad-Kooperation (neu) |
| `COOPERATION_NATURPARKZILLERTAL`, `…_NATURPARKBAUERNLAND`, `…_NATURPARKEOOE` | Kooperationen › Naturpark-Partner (generisch, Park entfällt) |
| `COOPERATION_PVTIROL`, `…_URLAUBGANZPRIVAT`, `…_PVOOE`, `…_OEPRIVATVERMIETER` | Kooperationen › Privatvermieter-Verband |
| `COOPERATION_TIROLERWELLNESSHOTEL`, `…_ALPINEWELLNESS`, `…_BESTWELLNESSAUSTRIA` | Kooperationen › Wellnesshotel-Kooperation |
| `COOPERATION_TIROLERWIRTHAUS`, `MEMBER_MVWIRTSHAUSKULTUR` | Kooperationen › Wirtshaus-Kooperation |
| `COOPERATION_URLAUBAMBAUERNHOF`, `…_BETTUNDBIKE`, `…_AMAGENUSSREGION`, `…_GENUSSREGION`, `…_KLIMABUENDNIS`, `…_ROMANTIKHOTELS`, `…_LANDHOTELS`, `…_SCHOSSHOTELS`, `…_HISTORICHOTELSEUROPE`, `…_ALPINEGASTGEBER`, `…_OEHV`, `…_CONVENTIONBUREAU*`, `…_FAIRTRADE`, `…_AUSTRIAGUIDE`, `…_MOTOURRAD`, `…_KINDERHOTELSEUROPA` | jeweils generisches Merkmal (Urlaub auf dem Bauernhof, Bett+Bike, AMA Genuss Region, Klimabündnis, Romantik Hotels, Landhotels, Schlosshotels, Historic Hotels, Alpine Gastgeber, Mitglied im Hotel- und Gaststättenverband, Convention Bureau, FAIRTRADE, Austria Guides, motorradfreundlich, Familienhotel) |
| **weggelassen** (Orts-/Regionsprojekte, nicht generisch formulierbar) | `ARENAFUNTISSIMO`, `PLAYARENA`, `IGLUSUITEN`, `GLETSCHERHOTELS` (Zillertal/Hintertux), `AUSGEZEICHNETETIROLERGASTGEBER`, `MGTVTRAUNSEEALMTAL`, `B2BWELS`, `BUSINESSCLASS(MEMBER)STEYR`, `KULTURKAMMERGUT`, `NACHTWAECHTERRESTAURANT`, `BIERMAERZ`, `BIOFESTE`, `MEDIAARTS`, `WALDRAUM`, `URLAUBSGSPYHRNPRIEL`, `BRUCKNEREVENT`, `KHS`, `BIERREGIONINNVIERTEL`, `DONAUSTEIGWANDERN`, `TAUCHENATTERSEE`, `GOLFUNDSEEN`, `RADREGIONTRAUNVIERTEL` u. a.; `COOPERATION_SONSTIGE` (Meta); Kleinstmarken unter 0,05 % (Kuschelhotels, Small Luxury Hotels …) |
| `OBJECT_FIT_JAKOBSWEG`, `…_KLETTERN`, `…_LANGLAUF`, `…_MOUNTAINBIKE`, `…_RENNRAD` | Eignung › für Pilger (Jakobsweg) / für Kletterer / für Langläufer / für Mountainbiker / für Rennradfahrer (neu) |
| `OBJECT_FIT_FAMILIENHOTEL` | Familie & Kinder › Familienhotel |
| `OBJECT_FIT_KINDERFREUNDLICH` | Familie & Kinder › kinderfreundlich |
| `FACILITY_GASTRO_CAFE/BAR/RESTAURANT/FRUEHSTUECKSRAUM_NICHTRAUCHER` | Ausstattung › Rauchen › rauchfreie Gastronomiebereiche (neu, ein Merkmal für alle vier) |
| `FERATEL_INTERNET_BOOKABLE` | Service › online buchbar |
| `KITCHEN_BRUNCH_d`, `…_CATERING_d`, `…_FRUEHSTUECK_d`, `…_ZUSTELLUNG_d`, `…_MITTAGSMENUE_d`, `…_TAKEAWAY_d` | nur als Altspalte (Hinweis) an Brunch, Catering, Frühstück, Lieferservice, Mittagstisch / Mittagsmenü, Abholservice / Take-away; der Text bleibt Feld |
| `KITCHEN_PICKNICK` | Gastronomische Angebote › Picknick (neu) |

Die Felder bleiben bestehen; die Merkmale bekommen die Spalte als `migrationInfoLegacyFieldNames` und ihre Nutzung.

### schema.org

Vorhandene Werte bleiben (Sprachen → `availableLanguage` mit englischem Sprachnamen, Zahlarten → `paymentAccepted` mit dem
Namen, Eintritt frei → `isAccessibleForFree`, abgesagt/verlegt → `eventStatus`). Ergänzt bzw. korrigiert (`SCHEMA`):
`petsAllowed` false (Haustiere nicht erlaubt), `smokingAllowed` false/true (Nichtraucherbetrieb, Nichtraucherlokal /
Rauchen erlaubt, Raucherlokal), `isAccessibleForFree` (kostenfrei / jederzeit zugänglich true, kostenpflichtig false),
`publicAccess` (öffentlich zugänglich / nicht öffentlich zugänglich), `eventAttendanceMode` (Online/Mixed), weitere Sprachen
(Finnish, Norwegian, Ukrainian, Low German, North Frisian, Swiss German, Serbian, Bulgarian, Persian), neue Zahlarten und
korrigierte Werte (`PRICE_PAYMENT_QUICK` → Quick, ApplePay → Apple Pay …). Alles andere bleibt `amenityFeature` (Standard).

### Prüfungen

Am Ende des Skripts (`check`): IDs eindeutig und UUID, jeder Eintrag hat einen deutschen Namen, `schemaOrgValue` nie ohne
`schemaOrg`, 15 Felderweiterungs-Einträge mit alter ID vorhanden und weiter von ihrer Felderweiterung gewählt, Altnamen je
Objektart eindeutig (wie `validate` im Schema Manager), `x-exchange` je Objektart eindeutig, jede alte ID ist erhalten,
in `remap` oder gestrichen, `choices` zeigen nur auf vorhandene IDs, keine Spalte mit zwei Werten in einem Eintrag.
Zusätzlich gegengeprüft mit `validate()` des Schema Managers (Katalog mit neuen `features`/`choices`): 0 Probleme bei
Merkmalen und Objektarten.

### Offene Punkte

1. **Felderweiterungen:** Unterpunkte wie Sauna, Wickelraum, Parkplätze der Felderweiterungen Hallenbad/Freibad/Burg sind
   eigene Einträge mit `Addon_*`-Spalten. Zusammenlegen mit den globalen Merkmalen wäre möglich, wenn die Felderweiterung
   statt ihres Teilbaums globale Einträge wählen darf.
2. **Englische Namen:** Neue Merkmale haben Englisch; viele alte Einträge (Zimmer, Boot, Biersorte, Musikrichtung, Teile von
   Global) hatten schon vorher nur Deutsch.
3. **Haus/Zimmer-Überschneidung bei `hotel`:** `hotel` wählt einen Teil der Zimmer-Merkmale (Ferienwohnungen als Objektart
   `hotel`). Wo derselbe Text beide meint, entscheidet die Konfliktregel (4 Fälle, Abschnitt Regeln). Ob `hotel` die
   Zimmer-Rubrik ganz wählen soll, ist offen.
4. **Grenzfälle der Zuordnung:** „Gastgarten“ ist bei Unterkunft (Gästegarten, Booking-Texte) Garten, bei Gastro
   Außengastronomie; „Kultur Highlight“/„Natur Highlight“ aus der POI-Eignung liegen bei Highlights; die Pauschalen-Segmente
   (Best Ager, Nature Lover …) liegen bei den Milieus.
5. **Klassifizierungs-Merkmale** (Hotelsterne DEHOGA, G-Klassifizierung, DTV-Sterne, Campingplatz-Sterne) sind Ja/Nein ohne
   Stufe; die Sterne-Anzahl gehört in ein Feld bzw. den Kategoriebaum (Abgleich mit dem Kategoriebaum).
6. **Lade- und Parkmerkmale** fassen gratis/kostenpflichtig zusammen (`OBJECT_EVCHARGE_*`); bei Bedarf wieder trennen.
7. **Sammelknoten unter 0,1 %:** 8.748 Texte ohne Regel sind gestrichen; 14 Texte ab 0,1 % blieben ohne Zuordnung (Liste im
   Skript-Lauf über `dropped`, Grund „unklar“).

## Offene Punkte (gesammelt)

Vor der Übernahme als Standard bzw. vor einer Migration zu klären. Details in den Abschnitten oben.

1. **Einheiten der TTG-Entfernungen:** Die TTG-Spalten `LOCATION_*` (Zentrum, Bahnhof, Flughafen, See, Skilift …) sind in
   unsere Entfernungsfelder (Meter) aufgegangen. Ob TTG in Metern oder Kilometern liefert, ist nicht geprüft – vor der
   Migration an echten Werten klären (sonst Faktor 1.000).
2. **Zimmerpreise je Typ (TTG `ROOMS_PRICE_*`, `FEWO_/FEHA_*` Spannen):** fallen als Felder des Gastgebers weg, weil
   Preise und Größen an die Unterelemente Zimmer/Ferienwohnung gehören. TTG hat diese Unterelemente heute nicht – die
   Migration müsste sie daraus erzeugen oder die Angaben gehen verloren. Entscheidung nötig.
3. **Adressen und Links statt Felder:** Autor, Betreiber, Organisation, Vermittler, Urheberrecht (`COPYRIGHT_*`, 18 %),
   Impressumsadresse (`LEGALCONTACT_STRASSE/PLZ/ORT`), TTG-Telefonnummern in Teilen (Vorwahl/Nummer/Durchwahl) und die
   „Externe Webseite“ der Veranstaltungen (47 %) sind keine Felder mehr. Die Migration muss sie den Adressarten bzw. dem
   Baustein Links zuordnen; der Katalog enthält diese Zuordnung nicht.
4. **Dauer der Pauschale:** `duration` (Dauer, Zahl), `info_duration` (TTG `INFO_DAUER`, Text, 99,7 %), `info_nights`,
   `info_hours` und `length_of_stay` (Auswahl) beschreiben Ähnliches. Nach einem Blick in die Werte auf zwei Felder
   (Nächte, Stunden) reduzieren.
5. **Klassifizierung doppelt:** Hotelsterne (DEHOGA, DTV, …) sind Auswahlfelder mit Stufen; im Merkmalbaum gibt es
   zusätzlich Klassifizierungs-Merkmale ohne Stufe. Eine Form wählen (Empfehlung: die Felder).
6. **Milieu-Texte** (10 Felder) bleiben nur, weil sie per Migration in jeder Instanz stehen; genutzt sind sie kaum
   (≤ 0,3 %). Für den Standard wäre auch Weglassen vertretbar.
7. **Ladestation (Unterelement):** 10 × 4 Felder je Ladepunkt – besser später als wiederholbares Objekt.
8. **Boot (Unterelement):** stammt aus einem Kundenprojekt (Angelreisen); Felder bereinigt, Objektart beibehalten.
9. **Englische Namen:** neue und umbenannte Felder, Reiter und neue Einträge haben `en-GB`, viele übernommene Einträge
   (noch) nicht – mit der Übersetzungsfunktion des Schema Managers ergänzen.
10. **Kategorien:** Deutung der Ferienwohnungs-Codes als Zimmerarten, weggefallene stark genutzte Sammelbegriffe
    („Unterkünfte“ TTG 94,6 %, „Infrastruktur“ 36,8 %), Umfang der Rubrik „Sport & Freizeit“ für Tour/Veranstaltung/
    Artikel, fragwürdige alte schema.org-Typen (siehe Abschnitt Kategorien).
11. **Merkmale:** Unterpunkte der Felderweiterungen nicht mit globalen Merkmalen zusammengelegt, Zimmer-Rubrik für
    `hotel`, kostenlose/kostenpflichtige Ladestation zusammengefasst, Zuordnung der Kundentexte per Regeln (Fehlzuordnungen
    im Bereich um 0,1 % möglich) (siehe Abschnitt Merkmale).

## Dateien

- `destination.one-tourism-default.json` – der Katalog (geprüft mit `validate` des Schema Managers: 0 Probleme)
- `destination.one-tourism-default.md` – diese Doku
- `destination.one-tourism-default.build/` – die Skripte zum Nachbauen aus `tourism.json`:
  `build_categories.py`, `build_features.py` (Bäume nach `trees/*.json`), `build_default.py` (Felder, Zusammenbau),
  `validate.mjs` (Prüfung und Formatierung wie der Schema Manager). Reihenfolge:
  `python -I build_categories.py tourism.json trees/categories.json`,
  `python -I build_features.py tourism.json trees/features.json`,
  `python -I build_default.py tourism.json trees destination.one-tourism-default.json fields.md`,
  `node validate.mjs <Schema Manager>/src/catalog.ts destination.one-tourism-default.json --write`.

Ist der Katalog einmal übernommen und wird im Schema Manager weiter gepflegt, ist die Datei die Quelle, nicht die Skripte.
