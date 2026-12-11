![The venue of a sign](../../_img/header-venue.jpg)

# `sign.venue` Specification

> `venue` is currently defined by the 1.x venue taxonomy, which remains valid, and accessible from its [dedicated repository](https://www.github.com/openooh/venue-taxonomy). 

The OpenOOH `venue-taxonomy` is a widely adopted specification, at version 1.2 at the time of publication of this `signage-properties` specification. The other specifications in this `signage-properties` model introduce conflicts and other implications for `venue-taxonomy` adopters, and so it is suggested that a 2.0 version of the `venue-taxonomy` is published as part of `signage-properties`, and the 1.x versions are archived. The proposed changes between 1.x and 2.x are outlined below, with reasoning. The existing 1.2 `venue-taxonomy` remains the formal specification, and is still accessible at its original location.

The conflicts outlined below should be noted by adopters, and any feedback should be submitted in the OpenOOH [discussions](https://github.com/orgs/openooh/discussions) tab.

# `venue` definition

The `venue` of a sign is currently ambiguous, as it conflates the location in which the sign is installed, the location it is viewed from, and the type of structure housing the sign (asset).

As each of these properties now have a dedicated data specification, it is proposed that a venue is defined concretely in versions 2.x onwards as the **type** of location the `sign` is **visible from**, as illustrated by the shaded area in the image above. 

As such a venue is **not** the type of location where the `sign` is installed on/in, nor is it the type of sign. As an example, the image above shows a large format `sign` on the front of a retail building. The `venue` of the `sign` is the outdoor plaza in front of the `sign`, not the retail building itself.

The wall-mounted position of the `sign` is instead modelled by its `asset` in this data model, the outdoor plaza is defined by the `venue`.

# Proposed changes from `venue` 1.x > 2.0

## Venue Renames

A small number of venue names in the 1.x venue-taxonomy describe categories that to not fit the proposed definition of a venue, but do directly map to an appropriate venue. It is proposed that these are simply renamed:

| Before                                            | After                                              | Reason                                                                                                                                                                                                                                                                            |
| ------------------------------------------------- | -------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `20101` Retail › Fueling Station › Fuel Dispenser | `20101` Retail › Fueling Station › Forecourt       | Renamed so that it meets the definition of a `venue`. The proposed venue names the area, while the new `sign.asset.type` as part of `signage-properties` names Fuel Pump as the object.                                                                                              |
| `80203` Entertainment › Movie Theater › On Screen | `80203` Entertainment › Movie Theater › Auditorium | Renamed so that it meets the definition of a `venue`. The proposed venue names the area, while the new `sign.asset.type` as part of `signage-properties` names `fixture.projection_screen` as the object.                                                                                    |
| `40102` Health & Beauty › Gym › Fitness Equipment | `40102` Health & Beauty › Gym › Equipment Area     | Renamed so that it is not misread as the `sign` being **on** or part of the fitness equipment itself (unintended ambiguity)                                                                                                                                                       |
| `8` Entertainment                                 | `8` Recreational                                   | Category rename, as some children are poorly categorised in "Entertainment", and a broader "Recreational" name is more versatile and accurate.                                                                                                                                    |
| `9` Government                                    | `9` Public Services                                | Category rename, as some markets do not operate children venues as government entities (e.g Post Office), and Public services is more versatile and accurate.                                                                                                                     |
| `103` Transit › Taxi & Rideshare TV               | `103` Transit › Taxi & Rideshare › Interior        | Renamed so that it meets the definition of a `venue`. The proposed venue names the area inside the vehicle as the venue, while the new `sign.asset.type` as part of `signage-properties` names `vehicle_interior.partition` as the object, which also allows for other asset types inside taxi  vehicles. |
| `104` Transit › Taxi  Rideshare Top               | (none)                                             | This venue was already deprecated in 1.2 (see `307`), but it is better suited to as a `sign.asset.type` Taxi › Topper, with the venue where viewers are (e.g. Outdoor › Road)                                                                                           |
## Proposed Deprecations
A large number of venue names in the 1.x venue-taxonomy describe categories that to not fit the proposed versatile definition of a venue, but instead describe the `asset` of a `sign`. It is proposed that these are entirely deprecated.

| Before                                           | After  | Reason & Resolution                                                                                                                                                                                                                                                      |
| ------------------------------------------------ | ------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| `10203` Transit › Bus › Bus (Outside)            | (none) | A vehicle exterior is not a venue. The audience is wherever the viewer stands. Use `sign.asset.type` Bus, with the venue where viewers are (e.g. Outdoor › Road).                                                                                              |
| `10504` Transit › Subway › Subway Train Exterior | (none) | A vehicle exterior is not a venue. Use `sign.asset.type` Rail, with the venue where viewers are (e.g. `10502` Subway Platform).                                                                                                                                          |
| `10603` Transit › Train › Train Exterior         | (none) | A vehicle exterior is not a venue. Use `sign.asset.type` Rail, with the venue where viewers are (e.g. `10602` Platform).                                                                                                                                                 |
| `10702` Transit › Ferry › Ferry Exterior         | (none) | A vehicle exterior is not a venue. Use `sign.asset.type` Boat, with the venue where viewers are.                                                                                                                                                                         |
| `10802` Transit › Tram › Tram Exterior           | (none) | A vehicle exterior is not a venue. Use `sign.asset.type` Rail, with the venue where viewers are (e.g. `10803` Tram Station, Outdoor › Road).                                                                                                                   |
| `301` Outdoor › Billboard                        | (none) | A format, not a venue. Use `sign.asset.type` Billboard, or Hoarding, with a venue such as Outdoor › Road.                                                                                                                                                      |
| `30101` Outdoor › Billboard › Roadside           | (none) | A format, not a venue. Already deprecated in 1.2. Use Outdoor › Road.                                                                                                                                                                                          |
| `30102` Outdoor › Billboard › Highway            | (none) | A format, not a venue. Already deprecated in 1.2. Use Outdoor › Road › Highway.                                                                                                                                                                              |
| `30103` Outdoor › Billboard › Spectacular        | (none) | Spectacular is a category, not a venue. Already deprecated in 1.2.                                                                                                                                                                                                       |
| `302` Outdoor › Urban Panel                      | (none) | A format, not a venue. Use `sign.asset.type` Totem.                                                                                                                                                                                                                      |
| `303` Outdoor › Bus Shelter                      | (none) | A format, not a venue. Use `sign.asset.type` Shelter                                                                                                                                                                                                                     |
| `304` Outdoor › Spectacular                      | (none) | Spectacular is a status, not a venue.                                                                                                                                                                                                                                    |
| `305` Outdoor › Window Panel                     | (none) | A format, not a venue. Use `sign.asset.type` Window.                                                                                                                                                                                                                     |
| `306` Outdoor › Moving Billboard                 | (none) | A format, not a venue. Use `sign.asset.type` Mobile Billboard, or the vehicle (e.g. Truck).                                                                                                                                                                              |
| `307` Outdoor › Car Top                          | (none) | A format, not a venue. Use `sign.asset.type` Taxi › Topper.                                                                                                                                                                                                              |
| `308` Outdoor › Aerial                           | (none) | A format, not a venue. Use the `sign.asset.type` Aerial group.                                                                                                                                                                                                           |
| `30801` Outdoor › Aerial › Aerial Banner         | (none) | A format, not a venue. Use `sign.asset.type` Banner Tow.                                                                                                                                                                                                                 |
| `30802` Outdoor › Aerial › Aerial Drone          | (none) | A format, not a venue. Use `sign.asset.type` Drone.                                                                                                                                                                                                                      |
| `309` Outdoor › EV Charging Station              | (none) | An asset type, not a venue. A charging hub may be found in many venue types. A dedicated EV charging forecourt may be kept as a venue (e.g. adjacent to a traditional Fuelling Station). The structure itself may now be modelled in `sign.asset.type` Charging Station. |
| `20503` Retail › Mall › Spectacular              | (none) | Spectacular is a sign descriptor, not a venue. It does not meet the definition of a venue. The Venue is the mall, the spectacular nature of the screen should be modelled with other properties, like `asset` or `dimensions`                                            |
| `810` Entertainment › High-End Dining            | (none) | Already deprecated in 1.2.                                                                                                                                                                                                                                               |
| `808` Entertainment › Golf Cart                  | (none) | A vehicle, not a venue. The venue is the golf club. The cart may be modelled in `sign.asset.type`                                                                                                                                                                        |
## Proposed Additions

IDs will be assigned to these venues once the feedback period ends.

This model is a proposed skeleton structure of a new extension of the outdoor model, describing various outdoor contexts as valid venues, all of which are open for [discussion](https://github.com/orgs/openooh/discussions).

| Parent  | Child        | Grandchild                  | Description                                                                                                                                                                   |
| ------- | ------------ | --------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| Outdoor | Road         | Highway                     | Beside a road, where the audience is entirely vehicular, i.e there is no sidewalk for normal usage.<br>AKA: Motorway, Freeway                                                 |
|         |              | Arterial                    | Beside a road, where the audience is primarily vehicular, but with sidewalks and infrequent dedicated pedestrian crossing opportunities.<br>AKA: Dual Carriageway, Trunk Road |
|         |              | Commercial                  | Beside a road lined with shops, offices, restaurants and other businesses, with busy sidewalks and frequent pedestrian crossings.                                             |
|         |              | Residential                 | Beside a road lined mainly with homes, with light vehicle and pedestrian traffic.                                                                                             |
|         |              | Industrial                  | Beside a road in an industrial area, lined with factories, warehouses and depots, where the audience is mostly commercial vehicles and workers.                               |
|         |              | Rural                       | Beside a road outside a town or city, with few buildings and little pedestrian traffic.                                                                                       |
| Outdoor | Pedestrian   | Plaza                       | An open public square or forecourt, e.g. in front of a public building, or at an intersection of pedestrianised streets.                                                      |
|         |              | Shopping Street             | A pedestrianised street lined with shops, restaurants and cafés.                                                                                                              |
|         |              | Recreational Street         | A pedestrianised street lined mainly with bars, restaurants, theatres and other places to go out.                                                                             |
|         |              | Underpass / Tunnel / Subway | A covered walkway that takes pedestrians under a road or railway.                                                                                                             |
|         |              | Footbridge                  | A bridge that takes pedestrians over a road, railway or river.                                                                                                                |
| Outdoor | Recreational | Beach                       | The sand or shore of a beach.                                                                                                                                                 |
|         |              | Waterfront                  | A quayside, harbour, marina or riverside walk.                                                                                                              |
|         |              | Beach / Promenade           | A promenade or boardwalk beside a beach.                                                                                                                           |
| | | Park | A public park, garden, common or other green space. |
| Outdoor | Parking Lot  |                             | An open-air car park that is not part of another venue, such as a mall or station.                                                                                            |
|         | Event Space  |                             | An open-air space used for temporary events, e.g. festivals, fairs and outdoor concerts.                                                                                      |
| etc     | etc          | etc                         | see [discussion](https://github.com/orgs/openooh/discussions).                                                                                                                |





-------
### Changelog

- 2026-12-11 - [Daniel Harkin](https://www.linkedin.com/in/danielharkin) - First published for comment
