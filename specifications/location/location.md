![The location of a sign](../../_img/header-location.png)

# `sign.location` Specification 

>Part of the OpenOOH [`signage-properties`](../../README.md) specification.

This specification outlines fields that describe the geographical position of the `sign`, relative to earth.

| Field                            | Type    | Description                                                                                   |
| -------------------------------- | ------- | --------------------------------------------------------------------------------------------- |
| `sign.location.latitude`         | Number  | The latitude of the `sign`, in WGS 84 decimal degrees.                                        |
| `sign.location.longitude`        | Number  | The longitude of the `sign`, in WGS 84 decimal degrees.                                       |
| `sign.location.accuracy`         | Number  | The likely error in the latitude and longitude, in metres.                                    |
| `sign.location.bearing`          | Number  | The compass direction the `sign` faces, in degrees from Map North.                            |
| `sign.location.pitch`            | Number  | The forward or backward tilt of the `sign`, in degrees.                                       |
| `sign.location.roll`             | Number  | The tilt of the `sign`'s baseline from level, in degrees.                                     |
| `sign.location.level.index`      | Integer | The floor the `sign` is on, with the ground floor as `0`.                                     |
| `sign.location.level.label`      | Text    | The building's own name for that floor.                                                       |
| `sign.location.moving.bounds`    | GeoJSON | The area a moving `sign` mostly operates in, as a GeoJSON MultiPolygon.                       |
| `sign.location.moving.features`  | List    | The kinds of map feature a moving `sign` travels along.                                       |
| `sign.location.moving.type`      | Value   | Whether a moving `sign` runs to a fixed route, or moves freely.                               |
| `sign.location.moving.routename` | Text    | The name of the route a moving `sign` travels along.                                          |
| `sign.location.country`          | Code    | The country, as an ISO 3166-1 alpha-2 code.                                                   |
| `sign.location.region`           | Code    | The region, as an ISO 3166-2 subdivision code.                                                |
| `sign.location.city`             | Code    | The city or town, as a GeoNames ID.                                                           |
| `sign.location.addresstext`      | Text    | Any other address details, as free text.                                                      |
| `sign.location.postalcode`       | Text    | The postal code, as free text.                                                                |
| `sign.location.zones`            | List    | The regional media zones the `sign` is in, as namespaced strings.                             |
| `sign.location.site.name`        | Text    | The name of the **site** the `sign` is at, e.g. the name of a mall or an airport terminal.    |
| `sign.location.site.ids`         | List    | The IDs of the site in other systems, as namespaced strings, with its Overture Maps ID first. |
# Positioning Fixed Assets

| Field                         | Example  | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                               |
| ----------------------------- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sign.location.latitude`      | 51.51002 | Use DECIMAL WGS 84 GPS coordinates, to a minimum of 4 decimal places (corresponding to approximately <11 metres accuracy globally). 5 or 6 decimal places is ***recommended***.<br><br>Coordinates for planar and horizontal profile `signs` ***should*** be positioned on the surface of the `sign`, at the horizontal centrepoint of its width, including curved and irregular media.<br><br>For cylindrical, vertical profile, or freeform `shape` `signs`, the pin ***should*** be positioned at the centre of the bounding box of the `sign`.                                                                                                                                                                                                    |
| `sign.location.longitude`     | -0.13456 | Use DECIMAL WGS 84 GPS coordinates, to a minimum of 4 decimal places (corresponding to approximately <11 metres accuracy globally). 5 decimal places is ***recommended***.<br><br>Coordinates for planar and horizontal profile `signs` ***should*** be positioned on the surface of the `sign`, at the horizontal centrepoint of its width, including curved and irregular media.<br><br>For cylindrical, vertical profile, or freeform `shape` `signs`, the pin ***should*** be positioned at the centre of the bounding box of the `sign`.                                                                                                                                                                                                         |
| `sign.location.accuracy`      | 200      | It may be difficult to specify correct latitude / longitude values for indoor environments, or in areas where satellite imagery or source data is poor quality or outdated.<br><br>Based on the source of the positioning data, and confidence, an `accuracy` in METRES ***should*** be specified, to give an indication of the potential placement error.                                                                                                                                                                                                                                                                                                                                                                                |
| `sign.location.bearing` (yaw) | 30       | The direction which the `sign` faces (i.e. the direction you would be facing if you had your back to the `sign`), as measured from Map North.<br><br>If the `sign` is non-planar you ***should*** specify the bearing as if standing with your back perpendicular to the horizontal centrepoint of the `sign`.<br><br>If the `sign` is continuous in the x plane (e.g. a sphere, or a vertical cylinder), leave the bearing empty. Its `shape` shows that no bearing applies.<br><br>A bearing of 0 should only be provided if the bearing is truly 0.<br><br>If the bearing is unknown, provide empty data, not `0`.<br><br>Do not use cardinal directions (N, E, S, W), instead use numerical equivalents, e.g 0, 90, 180, 270 etc. |

# Floors and Indoor `signs`

| Field                       | Example   | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| --------------------------- | --------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sign.location.level.index` | 1         | For `signs` in multi-storey environments. Provide the level on which the `sign`'s **bottom edge** sits within.  Counted from `0` being the ground floor of the building.<br><br>Where ground is ambiguous, choose either the building's own ground floor signage convention, or the highest floor of the building with direct, level access to outdoor street level as `0`.<br><br>Negative numbers, relative to this are also supported.<br><br>For `signage` that moves between floors (e.g elevators, or in-building vehicles, leave this value blank) |
| `sign.location.level.label` | Mezzanine | Free text of the building's own name for the floor.                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                       |

## Multi-level `signs`
A `sign` that spans multiple levels is still modelled as one level (that of its bottom edge). The visibility across levels is a supported feature of the [`sign.visibility.viewshed`](../visibility/visibility.md) model.

Examples:

| Case                                                                                         | `sign.location.level.index` | `sign.dimensions.elevation` |
| -------------------------------------------------------------------------------------------- | --------------------------- | --------------------------- |
| Wall-mounted `sign` on level 1                                                               | `1`                         | `120`                       |
| Banner hanging through an atrium, spanning level 4 to level 2                                | `2`                         | `50`                        |
| Exposed floor edge in an atrium, overhead from level 1 (below the feet of people on level 2) | `1`                         | `350`                       |
| Floor graphic on level 2                                                                     | `2`                         | `0`                         |

# Positioning moving assets

Many `sign` types cannot be well modelled with a static latitude and longitude, for example `signs` on or in buses, trains, taxis, or any other moving media.

Today, this is commonly handled by assigning a fixed location, for example a depot, or the centre of a city, often paired with a large `accuracy` value to define the radius of coverage.

Moving media is more accurately modelled as a polygon `bounds` of coverage, and an optional set of map features it may move along, within that region.

| Field                            | Examples                          | Notes                                                                                                                                                              |
| -------------------------------- | --------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `sign.location.moving.bounds`    | GeoJSON MultiPolygon of Manhattan | The "jurisdiction" that the `sign` generally operates within (for more than 50% of a typical week of its operating hours).                                         |
| `sign.location.moving.features`  | road                              | The type of map features the `sign` travels along (e.g. roads for taxis, and train lines for trains).                                                              |
| `sign.location.moving.type`      | scheduled \| dynamic              | Scheduled ***should*** be used for any moving media that follows a fixed route, like a bus or train.<br>Dynamic is freely moving media like a `sign` on taxi, or aerial. |
| `sign.location.moving.routename` |                                   | Free text. The name of the route the `sign` travels along.                                                                                                         |

### `sign.location.moving.features` values

| Value           | Meaning                                 | Overture `subtype` / `class`                                            | OpenStreetMap tags                                                              |
| --------------- | --------------------------------------- | ----------------------------------------------------------------------- | ------------------------------------------------------------------------------- |
| `road`          | Any road.                               | `road`                                                                  | `highway=*`                                                                     |
| `road.major`    | Motorways and main roads.               | `motorway`, `trunk`, `primary`                                          | `highway=motorway`, `trunk`, `primary`                                          |
| `road.minor`    | Secondary, local and residential roads. | `secondary`, `tertiary`, `residential`, `unclassified`, `living_street` | `highway=secondary`, `tertiary`, `residential`, `unclassified`, `living_street` |
| `rail`          | Any railway.                            | `rail`                                                                  | `railway=*`                                                                     |
| `rail.mainline` | Mainline and regional railways.         | `standard_gauge`, `narrow_gauge`                                        | `railway=rail`, `narrow_gauge`                                                  |
| `rail.subway`   | Metro and underground railways.         | `subway`                                                                | `railway=subway`                                                                |
| `rail.light`    | Light rail and trams.                   | `light_rail`, `tram`                                                    | `railway=light_rail`, `tram`                                                    |
| `water`         | Ferry and other water routes.           | `water`                                                                 | `route=ferry`                                                                   |
| `none`          | Does not follow mapped routes.          |                                                                         |                                                                                 |

Values are matched to [Overture transportation segments](https://docs.overturemaps.org/guides/transportation/) and [OpenStreetMap](https://wiki.openstreetmap.org/wiki/Key:highway) tags. A `sign` may list more than one value, e.g. a bus on `road.major` and `road.minor`.

For legacy support, `latitude`, `longitude`, and `accuracy` of moving media ***should*** still be specified, choosing a centroid and radius that most closely matches the `sign.location.moving.bounds`.

# Pitch and Roll

| Field                         | Example                                                                                                                                      | Notes                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| ----------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `sign.location.pitch`         | 45 (bottom edge angled towards you)<br><br>90 (flat on ground)<br><br>-45 (top edge angled towards you)<br><br>-90 (overhead on the ceiling) | The angle subtended between the top edge and the bottom edge of the `sign`, relative to a plumbline. A vertical `sign` has a pitch of 0.<br><br>45<br>![A sign with a pitch of 45](../../_img/location-pitch-45.jpg)<br><br>90<br>![A sign with a pitch of 90](../../_img/location-pitch-90.jpg)<br><br>-45<br>![A sign with a pitch of -45](../../_img/location-pitch-minus-45.jpg)<br><br>-90<br>![A sign with a pitch of -90](../../_img/location-pitch-minus-90.jpg)                                                                                                                                                                                                                                                                                                                              |
| `sign.location.roll`          | 45                                                                                                                                           | The angle of the baseline of the `sign`, relative to the ground. Positive roll is clockwise, looking at the front of the `sign`.<br><br>![A sign with a roll](../../_img/location-roll.jpg)                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |



# Addresses

OpenOOH `signage-properties` has global applicability, yet address contents and structure vary by country, region, and even city.

In most modern systems, address data is surplus to requirement, as the geolocation of a `sign` is well defined in this `signage-properties` scheme by its `location` fields, and so integrators can apply any geospatial filtering conditions they wish. In any case, any given `sign` is very unlikely to have an actual street address in the traditional (postal) sense, though where a `sign` is in or on a building, that building will indeed typically have an address.

Globally, there are few rows of data that are universally applicable, which should be provided.

| Field                   | Type                                                                                     | Example |
| ----------------------- | ---------------------------------------------------------------------------------------- | ------- |
| `sign.location.country` | **ISO 3166-1 alpha-2**                                                                   | `GB`    |
| `sign.location.region`  | **ISO 3166-2** subdivision; the smallest applicable subdivision available from the list. | `WSM`   |
| `sign.location.city`    | **[GeoNames](https://www.geonames.org) ID** of the city or town, e.g. `2643743` (London)                 | `2643743`   |

All other fields of addresses are non-standard, globally, but several schemes exist to unify global variation into one model, for reference:

- [schema.org: PostalAddress](https://schema.org/PostalAddress)
- [OpenAddresses (GitHub organisation)](https://github.com/openaddresses)
- [Overture Maps: Places › address type](https://docs.overturemaps.org/schema/reference/places/types/address/)
- [ISO 19160-4:2017](https://www.iso.org/standard/64242.html)

Due to the lack of utility or applicability of postal address data, the `signage-properties` model accepts additional address fields as metadata only, with two free text fields.

| Field                       | Type      |
| --------------------------- | --------- |
| `sign.location.addresstext` | Free Text |
| `sign.location.postalcode`  | Free Text |

# `sign.location.zones` Special regional media zones

In many advertising markets, advertising campaigns are planned or analysed using regional zones, specific to that market, often associated with voting, census, surveying, or broadcasting regions. Many markets plan and report campaigns by regional media zone, so zones are included here, even though a `sign`'s location is already defined by its coordinates.

| Country   | Type                                 | Example                                              |
| --------- | ------------------------------------ | ---------------------------------------------------- |
| USA       | Nielsen DMA (Designated Market Area) | `501` (New York)                                     |
| USA       | CBSA (Core Based Statistical Area)   | `35620` (New York-Newark-Jersey City)                |
| Canada    | CMA (Census Metropolitan Area)       | `535` (Toronto)                                      |
| UK        | ISBA TV region                       | `London`                                             |
| UK        | BARB region                          | `London` (a `sign` in an overlap area may be in two) |
| Germany   | Nielsen area (Nielsengebiet)         | `Nielsen 1`                                          |
| France    | INSEE urban unit (unité urbaine)     | `00851` (Paris)                                      |
| Australia | OzTAM metropolitan TV market         | `Sydney`                                             |

These location zones may be provided in a namespaced string, with supported namespaces below:

| Namespace        | Example Value | Values                                                                                                                                       |
| ---------------- | ------------- | -------------------------------------------------------------------------------------------------------------------------------------------- |
| `us_nielsen_dma` | `501`         | [Nielsen DMA regions](https://www.nielsen.com/dma-regions/)                                                                                  |
| `us_cbsa`        | `35620`       | [US Census Bureau delineation files](https://www.census.gov/geographies/reference-files/time-series/demo/metro-micro/delineation-files.html) |
| `ca_cma`         | `535`         | [Statistics Canada, Standard Geographical Classification](https://www.statcan.gc.ca/en/subjects/standard/sgc/2021/index)                     |
| `gb_isba`        | `London`      | [ISBA](https://www.isba.org.uk/)                                                                                                             |
| `gb_barb`        | `London`      | [BARB](https://www.barb.co.uk/)                                                                                                              |
| `de_nielsen_de`  | `1`           | [Nielsen Germany](https://www.nielsen.com/de/)                                                                                               |
| `fr_insee_uu`    | `00851`       | [INSEE, Base des unités urbaines 2020](https://www.insee.fr/fr/information/4802589)                                                          |
| `au_oztam`       | `Sydney`      | [OzTAM metropolitan coverage maps](https://oztam.com.au/documents/Other/Metropolitan%20Coverage%20Maps%202024.pdf)                           |

To add a namespace to this list, [open an issue](https://github.com/openooh/signage-properties/issues) on this repository.

# Sites
Sites are named locations with clear boundaries, such as buildings, airports, malls, university campuses, etc, in which `signage` may be present, often as a collective project. A street or neighbourhood is very rarely a `site`.

It is not proposed that this specification defines its own model for sites, as there is an entire industry of existing, established, adopted, and mature vendors offering services for this exact purpose.

Common examples include Google Maps, HERE Maps, OpenStreetMap, and the Overture Maps Foundation. Each of these platforms has licensing, data quality, and stability considerations, a basic assessment of which is in the table below:

| Platform                           | Namespace          | Dataset   | Licensing   | Stability               | Example                                                                                                                                                             |
| ---------------------------------- | ------------------ | --------- | ----------- | ----------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Google Maps                        | googlemaps_<wbr>placeid | Excellent | Paid APIs   | Excellent               | [Google Maps API - Place ID](https://developers.google.com/maps/documentation/javascript/examples/places-placeid-finder)                                            |
| HERE Maps                          | here_pds           | Good      | Paid APIs   | Excellent               | [here_pds:<wbr>here:pds:place:<wbr>276u0vhj-<wbr>b0bace6448ae4b0f<wbr>bc1d5e323998a7d2](https://docs.here.com/geocoding-and-search/reference/lookup)                                             |
| OpenStreetMap                      | osm                | Excellent | Open Source | Volatile<br>(Crowdsourced) | [Relation 8250949](https://www.openstreetmap.org/relation/8250949)                                                                                                                      |
| GERS<br>(Overture Maps Foundation) | gers               | Good      | Open Source | Excellent               | [903cb789-<wbr>ec76-<wbr>444f-<wbr>a5e8-<wbr>7a6d27434efd](https://explore.overturemaps.org/?feature=buildings.building.903cb789-ec76-444f-a5e8-7a6d27434efd#18.36/51.510166/-0.134658) |
In all cases, these 3rd party systems define a place as geospatial data, an ID, and a set of metadata. IDs can change if the geospatial data changes (e.g. a building is renamed, extended, demolished), but in the case of OpenStreetMap, the crowd-sourced nature of the data means anybody can easily delete or rename this data, and thus affect the ID. While crowd moderation means this happens infrequently, the utility of an OSM ID is certainly called into question.

Google and HERE both have stable, mature datasets, but their terms of use may introduce licensing complications for adopters, so they are not recommended as the primary identifier.

Overture is run by the Linux Foundation, and was founded by Meta, Amazon, Microsoft and TomTom, to address this exact issue. The data is released under open licences, but critically, the data is curated, not crowdsourced. The IDs within the Overture system are stable, so long as 50% of the geometry persists as extensions, demolitions, or remodels happen.

A name of the site, along with one or multiple ids from these systems may be provided to associate a `sign` with a `site`. It is proposed that Overture is used as the primary identifier for a place, but additional IDs may be specified in the same field.

| Field                     | Type                | Notes                                                                                                                                                            | Example                                                                                |
| ------------------------- | ------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------- |
| `sign.location.site.name` | Text                | The name of the site the `sign` is located at, e.g. the name of a mall or an airport.                                                                            | `London Heathrow Airport Terminal 5`                                                 |
| `sign.location.site.ids`  | List                | A namespaced list of ids from named location providers, which ***should*** include an Overture Maps ID of the place the `sign` is located at as the first in the list. | `gers:903cb789-ec76-444f-a5e8-7a6d27434efd,`<br>`osm:2893740923,`<br>`googlemaps_placeid:ChIJdd4hrwug2EcRmSrV3Vo6llI` |



-------
### Changelog

- 2026-12-11 - [Daniel Harkin](https://www.linkedin.com/in/danielharkin) - First published for comment
