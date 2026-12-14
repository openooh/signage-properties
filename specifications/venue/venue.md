![The venue of a sign](../../_img/header-venue.jpg)
# `sign.venue` specification

>Previously `venue-taxonomy` 1.x. Now part of the OpenOOH [`signage-properties`](../../README.md) specification.

The OpenOOH `venue-taxonomy` is a widely adopted specification, at version 1.2 at the time of publication of this `signage-properties` specification. The other specifications in this `signage-properties` model introduce conflicts and other implications for `venue-taxonomy` adopters, and so it is suggested that a 2.0 version of the `venue-taxonomy` is published as part of `signage-properties`, and the 1.x versions are archived. The proposed changes between 1.x and 2.x are outlined below, with reasoning. The existing 1.2 `venue-taxonomy` remains the formal specification, and is still accessible at its original location.

The conflicts outlined below should be noted by adopters, and any feedback should be submitted in the OpenOOH [discussions](https://github.com/orgs/openooh/discussions) tab.

## `venue` definition

The `venue` of a sign is currently ambiguous, as it conflates the location in which the sign is installed, the location it is viewed from, and the type of structure housing the sign (asset).

As each of these properties now have a dedicated data specification, it is proposed that a venue is defined concretely in versions 2.x onwards as the **type** of location the `sign` is **visible from**, as illustrated by the shaded area in the image above. 

As such a venue is **not** the type of location where the `sign` is installed on/in, nor is it the type of sign. As an example, the image above shows a large format `sign` on the front of a retail building. The `venue` of the `sign` is the outdoor plaza in front of the `sign`, not the retail building itself.

The wall-mounted position of the `sign` is instead modelled by its `asset` in this data model, the outdoor plaza is defined by the `venue`.

## Transit

| ID | Child | Grandchild | String Value (Deprecated) | Description |
| --- | --- | --- | --- | --- |
| 1 |  |  | <code>transit</code> |  |
| 101 | Airport |  | <code>transit.<wbr>airports</code> | Signage located throughout terminals in arrival and departure areas, ticketing areas, baggage claim, gate-hold rooms, concourses, retail shops, and VIP lounges. |
| 10101 | Airport | Arrival Hall | <code>transit.<wbr>airport.<wbr>arrivals_<wbr>hall</code> | Locations for meeting passengers arriving on flights |
| 10102 | Airport | Baggage Claim | <code>transit.<wbr>airport.<wbr>baggage_<wbr>claim</code> | Locations to retrieve baggage not carried during a flight |
| 10103 | Airport | Departures Hall | <code>transit.<wbr>airport.<wbr>departures_<wbr>hall</code> | Location for dropping off passengers leaving on flights |
| 10104 | Airport | Food Court | <code>transit.<wbr>airport.<wbr>food_<wbr>court</code> | Location within an airport for food, typically casual |
| 10105 | Airport | Gates | <code>transit.<wbr>airport.<wbr>gates</code> | Location to wait for or embark or disembark from a specific plane |
| 10106 | Airport | Lounges | <code>transit.<wbr>airport.<wbr>lounges</code> | (typically private) places to wait for flights, separate from public spaces |
| 10107 | Airport | Shopping Area | <code>transit.<wbr>airport.<wbr>shopping_<wbr>area</code> | Retail areas contained within facilities primarily used for servicing flights |
| 10108 | Airport | Bar | <code>transit.<wbr>airport.<wbr>bar</code> | Location within an airport that serves alcoholic beverages. |
| 102 | Bus |  | <code>transit.<wbr>buses</code> | Displays located on or in city or intercity buses. |
| 10201 | Bus | Bus Interior | <code>transit.<wbr>bus.<wbr>bus_<wbr>interior</code> | Displays located within the interior of city or intercity buses. |
| 10202 | Bus | Terminal | <code>transit.<wbr>bus.<wbr>terminal</code> | Advertising at facilities for embarking or disembarking from a bus. |
| ~~10203~~ | ~~Bus~~ | ~~Bus (Outside)~~ | ~~<code>transit.<wbr>bus.<wbr>bus_<wbr>exterior</code>~~ | ~~**Deprecated in v2** A vehicle exterior is not a venue. The audience is wherever the viewer stands. Use `sign.asset.type` Bus, with the venue where viewers are (e.g. Outdoor › Road).<br>Displays located on the exterior of city or intercity buses.~~ |
| 103 | Taxi & Rideshare | Interior | <code>transit.<wbr>taxi_<wbr>rideshare_<wbr>tv</code> | **Renamed in v2** from Taxi & Rideshare TV.<br>Old string value <code>transit.<wbr>taxi_<wbr>rideshare_<wbr>tv</code><br>New string value <code>transit.<wbr>taxi_<wbr>rideshare.<wbr>interior</code><br>Renamed so that it meets the definition of a `venue`. The proposed venue names the area inside the vehicle as the venue, while the new `sign.asset.type` as part of `signage-properties` names `vehicle_interior.partition` as the object, which also allows for other asset types inside taxi  vehicles.<br>Advertising displays placed inside taxis and rideshare vehicles visible to passengers in the back seat. |
| ~~104~~ | ~~Taxi & Rideshare Top~~ |  | ~~<code>transit.<wbr>taxi_<wbr>rideshare_<wbr>top</code>~~ | ~~**Deprecated in v1.2** This venue was already deprecated in 1.2 (see `307`), but it is better suited to as a `sign.asset.type` Taxi › Topper, with the venue where viewers are (e.g. Outdoor › Road)<br>(DEPRECATED) - See Outdoor Category (ID - 307) Advertising displays placed on top of taxi and rideshare vehicles visible to nearby pedestrian and drivers.~~ |
| 105 | Subway |  | <code>transit.<wbr>subway</code> | Advertising displays placed inside subway trains or inside stations or on subway platforms. |
| 10501 | Subway | Subway Train Interior | <code>transit.<wbr>subway.<wbr>interior</code> | Advertising displays placed on the interior of subway trains |
| 10502 | Subway | Subway Platform | <code>transit.<wbr>subway.<wbr>platform</code> | Areas to wait for, board, or unboard a subway |
| 10503 | Subway | Subway Station | <code>transit.<wbr>subway.<wbr>station</code> | Displays placed within the concourse areas of a station |
| ~~10504~~ | ~~Subway~~ | ~~Subway Train Exterior~~ | ~~<code>transit.<wbr>subway.<wbr>exterior</code>~~ | ~~**Deprecated in v2** A vehicle exterior is not a venue. Use `sign.asset.type` Rail, with the venue where viewers are (e.g. `10502` Subway Platform).<br>Advertising displays placed on the exterior of subway trains~~ |
| 106 | Train |  | <code>transit.<wbr>train</code> | Advertising displays placed inside commuter or long distance trains, stations or on platforms. |
| 10601 | Train | Train Interior | <code>transit.<wbr>train.<wbr>train_<wbr>interior</code> | Displays placed in the interior of a railroad or commuter style train |
| 10602 | Train | Platform | <code>transit.<wbr>train.<wbr>platform</code> | Areas to wait for, board, or unboard a train |
| ~~10603~~ | ~~Train~~ | ~~Train Exterior~~ | ~~<code>transit.<wbr>train.<wbr>train_<wbr>exterior</code>~~ | ~~**Deprecated in v2** A vehicle exterior is not a venue. Use `sign.asset.type` Rail, with the venue where viewers are (e.g. `10602` Platform).<br>Displays placed on the exterior of a railroad or commuter style train~~ |
| 10604 | Train | Station | <code>transit.<wbr>train.<wbr>station</code> | Displays placed within the concourse or exterior areas of a commuter style train station. |
| 107 | Ferry |  | <code>transit.<wbr>ferry</code> | Advertising displays placed inside a passenger water transport. |
| 10701 | Ferry | Ferry Interior | <code>transit.<wbr>ferry.<wbr>interior</code> | Displays located within the interior of city or intercity ferries |
| ~~10702~~ | ~~Ferry~~ | ~~Ferry Exterior~~ | ~~<code>transit.<wbr>ferry.<wbr>exterior</code>~~ | ~~**Deprecated in v2** A vehicle exterior is not a venue. Use `sign.asset.type` Boat, with the venue where viewers are.<br>Displays located on the exterior of city or intercity ferries~~ |
| 10703 | Ferry | Ferry Terminal | <code>transit.<wbr>ferry.<wbr>terminal</code> | Advertising at facilities for embarking or disembarking from a ferry or boat |
| 108 | Tram |  | <code>transit.<wbr>tram</code> | Displays placed on the interior, exterior, or at the stations of urban light rail trams or streetcars. |
| 10801 | Tram | Tram Interior | <code>transit.<wbr>tram.<wbr>interior</code> | Displays located within the interior of tram or street cars |
| ~~10802~~ | ~~Tram~~ | ~~Tram Exterior~~ | ~~<code>transit.<wbr>tram.<wbr>exterior</code>~~ | ~~**Deprecated in v2** A vehicle exterior is not a venue. Use `sign.asset.type` Rail, with the venue where viewers are (e.g. `10803` Tram Station, Outdoor › Road).<br>Displays located on the exterior of tram or street cars~~ |
| 10803 | Tram | Tram Station | <code>transit.<wbr>tram.<wbr>terminal</code> | Advertising at facilities for embarking or disembarking from a tram or streetcar |
| 109 | Highway Rest Area |  | <code>transit.<wbr>highway_<wbr>rest_<wbr>area</code> | A rest area or service stop designed for drivers, often found along highways or motorways. These areas provide facilities like fuel stations, restaurants and restrooms. |
| 10901 | Highway Rest Area | Exterior | <code>transit.<wbr>highway_<wbr>rest_<wbr>area.<wbr>exterior</code> | Displays located outside of any service buildings within the confines of a rest area |
| 10902 | Highway Rest Area | Concourse | <code>transit.<wbr>highway_<wbr>rest_<wbr>area.<wbr>concourse</code> | Displays located with the pedestrian concourse of a rest area, typically interior atrium or hallway type areas |
| 10903 | Highway Rest Area | Food Court | <code>transit.<wbr>highway_<wbr>rest_<wbr>area.<wbr>food_<wbr>court</code> | A Common area with multiple food vendors and common tables. |
| 10904 | Highway Rest Area | Restroom | <code>transit.<wbr>highway_<wbr>rest_<wbr>area.<wbr>restroom</code> | Displays within the restrooms of a highway rest area |

## Retail

| ID | Child | Grandchild | String Value (Deprecated) | Description |
| --- | --- | --- | --- | --- |
| 2 |  |  | <code>retail</code> |  |
| 201 | Fueling Station |  | <code>retail.<wbr>gas_<wbr>stations</code> | An establishment beside a road selling fuel for motor vehicles. |
| 20101 | Fueling Station | Forecourt | <code>retail.<wbr>gas_<wbr>station.<wbr>pump</code> | **Renamed in v2** from Fuel Dispenser.<br>Old string value <code>retail.<wbr>gas_<wbr>station.<wbr>pump</code><br>New string value <code>retail.<wbr>gas_<wbr>station.<wbr>forecourt</code><br>Renamed so that it meets the definition of a `venue`. The proposed venue names the area, while the new `sign.asset.type` as part of `signage-properties` names Fuel Pump as the object.<br>A (typically self-service) device for dispensing fuel to vehicles. |
| 20102 | Fueling Station | Shop | <code>retail.<wbr>gas_<wbr>station.<wbr>shop</code> | A store attached to a location who's primary audience is people fueling vehicles |
| 202 | Convenience Store |  | <code>retail.<wbr>convenience_<wbr>store</code> | A store with extended opening hours and in a convenient location, stocking a limited range of household goods and groceries. |
| 20201 | Convenience Store | Entrance | <code>retail.<wbr>convenience_<wbr>store.<wbr>entrance</code> | Areas near the entrance to a store, often (but not always) visible from outside |
| 20202 | Convenience Store | Check Out | <code>retail.<wbr>convenience_<wbr>store.<wbr>check_<wbr>out</code> | Areas primarily dedicated to paying for purchased goods |
| 20203 | Convenience Store | Aisles | <code>retail.<wbr>convenience_<wbr>store.<wbr>aisles</code> | Areas primarily dedicated to the display or retrieval of goods |
| 20204 | Convenience Store | Exterior | <code>retail.<wbr>convenience_<wbr>store.<wbr>exterior</code> | Area on or near the outside of the building |
| 203 | Grocery |  | <code>retail.<wbr>grocery</code> | A retail shop that primarily sells food, either fresh or preserved. |
| 20301 | Grocery | Entrance | <code>retail.<wbr>grocery.<wbr>entrance</code> | Areas near the entrance to a store, often (but not always) visible from outside |
| 20302 | Grocery | Check Out | <code>retail.<wbr>grocery.<wbr>check_<wbr>out</code> | Areas primarily dedicated to paying for purchased goods |
| 20303 | Grocery | Aisles | <code>retail.<wbr>grocery.<wbr>aisles</code> | Areas primarily dedicated to the display or retrieval of goods |
| 20304 | Grocery | Exterior | <code>retail.<wbr>grocery.<wbr>exterior</code> | Area on or near the outside of the building |
| 204 | Liquor Store |  | <code>retail.<wbr>liquor_<wbr>stores</code> | A retail shop that predominantly sells prepackaged alcoholic beverages, typically in bottles, intended to be consumed off the store’s premises. |
| 20401 | Liquor Store | Entrance | <code>retail.<wbr>liquor_<wbr>store.<wbr>entrance</code> | Areas near the entrance to a store, often (but not always) visible from outside |
| 20402 | Liquor Store | Check Out | <code>retail.<wbr>liquor_<wbr>store.<wbr>check_<wbr>out</code> | Areas primarily dedicated to paying for purchased goods |
| 20403 | Liquor Store | Aisles | <code>retail.<wbr>liquor_<wbr>store.<wbr>aisles</code> | Areas primarily dedicated to the display or retrieval of goods |
| 20404 | Liquor Store | Exterior | <code>retail.<wbr>liquor_<wbr>store.<wbr>exterior</code> | Area on or near the outside of the building |
| 205 | Mall |  | <code>retail.<wbr>mall</code> | A large building or series of connected buildings containing a variety of retail stores and typically also restaurants. |
| 20501 | Mall | Concourse | <code>retail.<wbr>mall.<wbr>concourse</code> | A large open area (including hallways and escalators) |
| 20502 | Mall | Food Court | <code>retail.<wbr>mall.<wbr>food_<wbr>court</code> | A Common area with multiple food vendors and common tables. |
| ~~20503~~ | ~~Mall~~ | ~~Spectacular~~ | ~~<code>retail.<wbr>mall.<wbr>spectacular</code>~~ | ~~**Deprecated in v2** Spectacular is a sign descriptor, not a venue. It does not meet the definition of a venue. The Venue is the mall, the spectacular nature of the screen should be modelled with other properties, like `asset` or `dimensions`<br>Large and impactful screen(s) at a prime location. It often utilizes special embellishments.~~ |
| 206 | Cannabis Dispensary |  | <code>retail.<wbr>dispensaries</code> | A store that sells and dispenses cannabis and CBD products. |
| 207 | Pharmacy |  | <code>retail.<wbr>pharmacies</code> | A store where medicinal drugs are dispensed and sold. |
| 20701 | Pharmacy | Entrance | <code>retail.<wbr>pharmacy.<wbr>entrance</code> | Areas near the entrance to a store, often (but not always) visible from outside |
| 20702 | Pharmacy | Check Out | <code>retail.<wbr>pharmacy.<wbr>check_<wbr>out</code> | Areas primarily dedicated to paying for purchased goods |
| 20703 | Pharmacy | Aisles | <code>retail.<wbr>pharmacy.<wbr>aisles</code> | Areas primarily dedicated to the display or retrieval of goods |
| 20704 | Pharmacy | Exterior | <code>retail.<wbr>pharmacy.<wbr>exterior</code> | Area on or near the outside of the building |
| 208 | Parking Garage |  | <code>retail.<wbr>parking_<wbr>garages</code> | A building in which people usually pay to park their cars, trucks and other vehicles. |
| 209 | Furniture |  | <code>retail.<wbr>furniture</code> | An establishment that sells furniture. |
| 210 | Apparel |  | <code>retail.<wbr>apparel</code> | An establishment that sells clothing and accessories. |
| 21001 | Apparel | Entrance | <code>retail.<wbr>apparel.<wbr>entrance</code> | Areas near the entrance to a store, often (but not always) visible from outside |
| 21002 | Apparel | Check Out | <code>retail.<wbr>apparel.<wbr>check_<wbr>out</code> | Areas primarily dedicated to paying for purchased goods |
| 21003 | Apparel | Aisles | <code>retail.<wbr>apparel.<wbr>aisles</code> | Areas primarily dedicated to the display or retrieval of goods |
| 21004 | Apparel | Exterior | <code>retail.<wbr>apparel.<wbr>exterior</code> | Area on or near the outside of the building |
| 211 | Automotive |  | <code>retail.<wbr>automotive</code> | An establishment where a person engages in the Business of selling, offering for sale, or providing servicing or maintenance of a motor vehicle. |
| 212 | Laundromat |  | <code>retail.<wbr>laundromat</code> | An establishment with coin-operated washing machines and dryers for public use. |
| 213 | Vape Shop |  | <code>retail.<wbr>vape_<wbr>shop</code> | An establishment specializing in the selling of vaping products. |
| 21301 | Vape Shop | Entrance | <code>retail.<wbr>vape_<wbr>shop.<wbr>entrance</code> | Areas near the entrance to a store, often (but not always) visible from outside |
| 21302 | Vape Shop | Check Out | <code>retail.<wbr>vape_<wbr>shop.<wbr>check_<wbr>out</code> | Areas primarily dedicated to paying for purchased goods |
| 21303 | Vape Shop | Aisles | <code>retail.<wbr>vape_<wbr>shop.<wbr>aisles</code> | Areas primarily dedicated to the display or retrieval of goods |
| 21304 | Vape Shop | Exterior | <code>retail.<wbr>vape_<wbr>shop.<wbr>exterior</code> | Area on or near the outside of the building |
| 214 | Mass Merchandising |  | <code>retail.<wbr>mass_<wbr>merchandising</code> | An establishment with a wide range of goods where customers can purchase products, sometimes in bulk. |
| 21401 | Mass Merchandising | Entrance | <code>retail.<wbr>mass_<wbr>merchandising.<wbr>entrance</code> | Areas near the entrance to a store, often (but not always) visible from outside |
| 21402 | Mass Merchandising | Check Out | <code>retail.<wbr>mass_<wbr>merchandising.<wbr>check_<wbr>out</code> | Areas primarily dedicated to paying for purchased goods |
| 21403 | Mass Merchandising | Aisles | <code>retail.<wbr>mass_<wbr>merchandising.<wbr>aisles</code> | Areas primarily dedicated to the display or retrieval of goods |
| 21404 | Mass Merchandising | Exterior | <code>retail.<wbr>mass_<wbr>merchandising.<wbr>exterior</code> | Area on or near the outside of the building |
| 215 | Consumer Electronic |  | <code>retail.<wbr>consumer_<wbr>electronics</code> | An establishment that sells electronic devices intended for personal or household use, such as appliances, home entertainment systems, and communication devices. These stores may also offer repair services and occasionally sell used goods. |
| 21501 | Consumer Electronic | Entrance | <code>retail.<wbr>consumer_<wbr>electronic.<wbr>entrance</code> | Areas near the entrance to a store, often (but not always) visible from outside |
| 21502 | Consumer Electronic | Check Out | <code>retail.<wbr>consumer_<wbr>electronic.<wbr>check_<wbr>out</code> | Areas primarily dedicated to paying for purchased goods |
| 21503 | Consumer Electronic | Aisles | <code>retail.<wbr>consumer_<wbr>electronic.<wbr>aisles</code> | Areas primarily dedicated to the display or retrieval of goods |
| 21504 | Consumer Electronic | Exterior | <code>retail.<wbr>consumer_<wbr>electronic.<wbr>exterior</code> | Area on or near the outside of the building |
| 216 | Retail Other |  | <code>retail.<wbr>other</code> | A retail business not currently defined by the taxonomy. |
| 217 | Sporting Good |  | <code>retail.<wbr>sporting_<wbr>goods</code> | An establishment that specializes in selling new sporting equipment, apparel, and related accessories. |
| 21701 | Sporting Good | Entrance | <code>retail.<wbr>sporting_<wbr>good.<wbr>entrance</code> | Areas near the entrance to a store, often (but not always) visible from outside |
| 21702 | Sporting Good | Check Out | <code>retail.<wbr>sporting_<wbr>good.<wbr>check_<wbr>out</code> | Areas primarily dedicated to paying for purchased goods |
| 21703 | Sporting Good | Aisles | <code>retail.<wbr>sporting_<wbr>good.<wbr>aisles</code> | Areas primarily dedicated to the display or retrieval of goods |
| 21704 | Sporting Good | Exterior | <code>retail.<wbr>sporting_<wbr>good.<wbr>exterior</code> | Area on or near the outside of the building |
| 218 | Pet Store |  | <code>retail.<wbr>pet_<wbr>stores</code> | An establishment that sells domestic animals and supplies related to their care, like food, toys, and accessories. |
| 21801 | Pet Store | Entrance | <code>retail.<wbr>pet_<wbr>store.<wbr>entrance</code> | Areas near the entrance to a store, often (but not always) visible from outside |
| 21802 | Pet Store | Check Out | <code>retail.<wbr>pet_<wbr>store.<wbr>check_<wbr>out</code> | Areas primarily dedicated to paying for purchased goods |
| 21803 | Pet Store | Aisles | <code>retail.<wbr>pet_<wbr>store.<wbr>aisles</code> | Areas primarily dedicated to the display or retrieval of goods |
| 21804 | Pet Store | Exterior | <code>retail.<wbr>pet_<wbr>stores.<wbr>exterior</code> | Area on or near the outside of the building |
| 219 | Office Supply |  | <code>retail.<wbr>office_<wbr>supply</code> | An establishment that sells domestic animals and supplies related to their care, like food, toys, and accessories. |
| 21901 | Office Supply | Entrance | <code>retail.<wbr>office_<wbr>supply.<wbr>entrance</code> | Areas near the entrance to a store, often (but not always) visible from outside |
| 21902 | Office Supply | Check Out | <code>retail.<wbr>office_<wbr>supply.<wbr>check_<wbr>out</code> | Areas primarily dedicated to paying for purchased goods |
| 21903 | Office Supply | Aisles | <code>retail.<wbr>office_<wbr>supply.<wbr>aisles</code> | Areas primarily dedicated to the display or retrieval of goods |
| 21904 | Office Supply | Exterior | <code>retail.<wbr>office_<wbr>supply.<wbr>exterior</code> | Area on or near the outside of the building |
| 220 | Home Renovation |  | <code>retail.<wbr>home_<wbr>renovation</code> | An establishment that sells a wide range of products for home improvement, repair, and decoration. A home renovation store, also known as a home improvement center or home center. |
| 22001 | Home Renovation | Entrance | <code>retail.<wbr>home_<wbr>renovation.<wbr>entrance</code> | Areas near the entrance to a store, often (but not always) visible from outside |
| 22002 | Home Renovation | Check Out | <code>retail.<wbr>home_<wbr>renovation.<wbr>check_<wbr>out</code> | Areas primarily dedicated to paying for purchased goods |
| 22003 | Home Renovation | Aisles | <code>retail.<wbr>home_<wbr>renovation.<wbr>aisles</code> | Areas primarily dedicated to the display or retrieval of goods |
| 22004 | Home Renovation | Exterior | <code>retail.<wbr>home_<wbr>renovation.<wbr>exterior</code> | Area on or near the outside of the building |

## Outdoor

| ID | Child | Grandchild | String Value (Deprecated) | Description |
| --- | --- | --- | --- | --- |
| 3 |  |  | <code>outdoor</code> |  |
| ~~301~~ | ~~Billboard~~ |  | ~~<code>outdoor.<wbr>billboard</code>~~ | ~~**Deprecated in v2** A format, not a venue. Use `sign.asset.type` Billboard, or Hoarding, with a venue such as Outdoor › Road.<br>Located primarily on major roads, they attract high-density consumer exposure (mostly to vehicular traffic, but often to pedestrians).~~ |
| ~~30101~~ | ~~Billboard~~ | ~~Roadside  (Deprecated)~~ | ~~<code>outdoor.<wbr>billboards.<wbr>roadside</code>~~ | ~~**Deprecated in v1.2** A format, not a venue. Already deprecated in 1.2. Use Outdoor › Road.<br>Primarily vehicular environments~~ |
| ~~30102~~ | ~~Billboard~~ | ~~Highway  (Deprecated)~~ | ~~<code>outdoor.<wbr>billboards.<wbr>highway</code>~~ | ~~**Deprecated in v1.2** A format, not a venue. Already deprecated in 1.2. Use Outdoor › Road › Highway.<br>High-speed vehicular environments, typically with controlled entrance/<wbr>exit (e.g. "exits" or "interchanges")~~ |
| ~~30103~~ | ~~Billboard~~ | ~~Spectacular (Deprecated)~~ | ~~<code>outdoor.<wbr>billboards.<wbr>spectacular</code>~~ | ~~**Deprecated in v1.2** Spectacular is a category, not a venue. Already deprecated in 1.2.<br>(DEPRECATE - see child category 304) A bulletin that is usually larger than 14’ x 48’ and is positioned at a prime location in a market. A spectacular often utilizes special embellishments.~~ |
| ~~302~~ | ~~Urban Panel~~ |  | ~~<code>outdoor.<wbr>urban_<wbr>panel</code>~~ | ~~**Deprecated in v2** A format, not a venue. Use `sign.asset.type` Totem.<br>Digital screens in urban environments, typically providing a public amenity. Typically facing perpedicular to pedestrians, and in some cases vehicular traffic.~~ |
| ~~303~~ | ~~Bus Shelter~~ |  | ~~<code>outdoor.<wbr>bus_<wbr>shelter</code>~~ | ~~**Deprecated in v2** A format, not a venue. Use `sign.asset.type` Shelter<br>Enclosures where individuals may wait for buses in an urban environment. Signage may be attached to the interior or exterior of the enclosure.~~ |
| ~~304~~ | ~~Spectacular~~ |  | ~~<code>outdoor.<wbr>spectacular</code>~~ | ~~**Deprecated in v2** Spectacular is a status, not a venue.<br>A bulletin that is usually larger than 14’ x 48’ and is positioned at a prime location in a market. A spectacular often utilizes special embellishments.~~ |
| ~~305~~ | ~~Window Panel~~ |  | ~~<code>outdoor.<wbr>window_<wbr>panel</code>~~ | ~~**Deprecated in v2** A format, not a venue. Use `sign.asset.type` Window.<br>An exterior facing digital display located either in front of or directly behind the window of a building. Typically facing parallel to pedestrians, and in some cases vehicular traffic.~~ |
| ~~306~~ | ~~Moving Billboard~~ |  | ~~<code>outdoor.<wbr>moving_<wbr>billboard</code>~~ | ~~**Deprecated in v2** A format, not a venue. Use `sign.asset.type` Mobile Billboard, or the vehicle (e.g. Truck).<br>A digital display appended to or built into the sides and/<wbr>or back of a vehicle or boat visible to nearby pedestrians and drivers.~~ |
| ~~307~~ | ~~Car Top~~ |  | ~~<code>outdoor.<wbr>car_<wbr>top</code>~~ | ~~**Deprecated in v2** A format, not a venue. Use `sign.asset.type` Taxi › Topper.<br>Advertising displays placed on top of taxi and rideshare vehicles visible to nearby pedestrian and drivers.~~ |
| ~~308~~ | ~~Aerial~~ |  | ~~<code>outdoor.<wbr>aerial</code>~~ | ~~**Deprecated in v2** A format, not a venue. Use the `sign.asset.type` Aerial group.<br>Advertising displays that are flown in the sky.~~ |
| ~~30801~~ | ~~Aerial~~ | ~~Aerial Banner~~ | ~~<code>outdoor.<wbr>aerial.<wbr>banner</code>~~ | ~~**Deprecated in v2** A format, not a venue. Use `sign.asset.type` Banner Tow.<br>Advertising display that is carried or pulled behind a flying vehicle (i.e.; helicopter or airplane)~~ |
| ~~30802~~ | ~~Aerial~~ | ~~Aerial Drone~~ | ~~<code>outdoor.<wbr>aerial.<wbr>drone</code>~~ | ~~**Deprecated in v2** A format, not a venue. Use `sign.asset.type` Drone.<br>Drone light shows that are used to showcase/<wbr>represent brands and advertising placements~~ |
| ~~309~~ | ~~EV Charging Station~~ |  | ~~<code>outdoor.<wbr>ev_<wbr>charging_<wbr>station</code>~~ | ~~**Deprecated in v2** An asset type, not a venue. A charging hub may be found in many venue types. A dedicated EV charging forecourt may be kept as a venue (e.g. adjacent to a traditional Fuelling Station). The structure itself may now be modelled in `sign.asset.type` Charging Station.<br>A digital display associated with a piece of infrastructure that allows electric vehicles to recharge their batteries.~~ |
|  | Road |  |  | **Added in v2** |
|  | Road | Highway |  | **Added in v2** Beside a road, where the audience is entirely vehicular, i.e there is no sidewalk for normal usage.<br>AKA: Motorway, Freeway |
|  | Road | Arterial |  | **Added in v2** Beside a road, where the audience is primarily vehicular, but with sidewalks and infrequent dedicated pedestrian crossing opportunities.<br>AKA: Dual Carriageway, Trunk Road |
|  | Road | Commercial |  | **Added in v2** Beside a road lined with shops, offices, restaurants and other businesses, with busy sidewalks and frequent pedestrian crossings. |
|  | Road | Residential |  | **Added in v2** Beside a road lined mainly with homes, with light vehicle and pedestrian traffic. |
|  | Road | Industrial |  | **Added in v2** Beside a road in an industrial area, lined with factories, warehouses and depots, where the audience is mostly commercial vehicles and workers. |
|  | Road | Rural |  | **Added in v2** Beside a road outside a town or city, with few buildings and little pedestrian traffic. |
|  | Pedestrian |  |  | **Added in v2** |
|  | Pedestrian | Plaza |  | **Added in v2** An open public square or forecourt, e.g. in front of a public building, or at an intersection of pedestrianised streets. |
|  | Pedestrian | Shopping Street |  | **Added in v2** A pedestrianised street lined with shops, restaurants and cafés. |
|  | Pedestrian | Recreational Street |  | **Added in v2** A pedestrianised street lined mainly with bars, restaurants, theatres and other places to go out. |
|  | Pedestrian | Underpass / Tunnel / Subway |  | **Added in v2** A covered walkway that takes pedestrians under a road or railway. |
|  | Pedestrian | Footbridge |  | **Added in v2** A bridge that takes pedestrians over a road, railway or river. |
|  | Recreational |  |  | **Added in v2** |
|  | Recreational | Beach |  | **Added in v2** The sand or shore of a beach. |
|  | Recreational | Waterfront |  | **Added in v2** A quayside, harbour, marina or riverside walk. |
|  | Recreational | Beach / Promenade |  | **Added in v2** A promenade or boardwalk beside a beach. |
|  | Recreational | Park |  | **Added in v2** A public park, garden, common or other green space. |
|  | Parking Lot |  |  | **Added in v2** An open-air car park that is not part of another venue, such as a mall or station. |
|  | Event Space |  |  | **Added in v2** An open-air space used for temporary events, e.g. festivals, fairs and outdoor concerts. |

## Health & Beauty

| ID | Child | Grandchild | String Value (Deprecated) | Description |
| --- | --- | --- | --- | --- |
| 4 |  |  | <code>health_<wbr>beauty</code> |  |
| 401 | Gym |  | <code>health_<wbr>beauty.<wbr>gym</code> | A club, building, or large room, usually containing special equipment, where people go to do physical exercise and get fit. |
| 40101 | Gym | Lobby | <code>health_<wbr>beauty.<wbr>gym.<wbr>lobby.<wbr></code> | Area for waiting or meeting guests |
| 40102 | Gym | Equipment Area | <code>health_<wbr>beauty.<wbr>gym.<wbr>equipment</code> | **Renamed in v2** from Fitness Equipment.<br>Old string value <code>health_<wbr>beauty.<wbr>gym.<wbr>equipment</code><br>New string value <code>health_<wbr>beauty.<wbr>gym.<wbr>equipment_<wbr>area</code><br>Renamed so that it is not misread as the `sign` being **on** or part of the fitness equipment itself (unintended ambiguity)<br>Area primarily for exercise or the usage of fitness equipment |
| 402 | Salon |  | <code>health_<wbr>beauty.<wbr>salon</code> | An establishment where a hairdresser, beautician, or couturier conducts business. |
| 40201 | Salon | Unisex Salon | <code>health_<wbr>beauty.<wbr>salon.<wbr>unisex</code> | Salon catering to clients of any sex |
| 40202 | Salon | Men's Salon | <code>health_<wbr>beauty.<wbr>salon.<wbr>mens</code> | Salon primarily catering towards men |
| 40203 | Salon | Women's Salon | <code>health_<wbr>beauty.<wbr>salon.<wbr>womens</code> | Salon primarily catering towards women |
| 40204 | Salon | Nail | <code>health_<wbr>beauty.<wbr>salon.<wbr>nail</code> | Salon primarily catering towards men |
| 40205 | Salon | Tanning | <code>health_<wbr>beauty.<wbr>salon.<wbr>tanning</code> | Salon primarily catering towards women |
| 403 | Spa |  | <code>health_<wbr>beauty.<wbr>spa</code> | A commercial establishment offering health and beauty treatment through such means as steam baths, exercise equipment, and massage. |
| 404 | Tattoo |  | <code>health_<wbr>beauty.<wbr>tattoo</code> | An establishment in which tattooing is carried out professionally. |

## Point of Care

| ID | Child | Grandchild | String Value (Deprecated) | Description |
| --- | --- | --- | --- | --- |
| 5 |  |  | <code>point_<wbr>care</code> |  |
| 501 | Doctor’s Office |  | <code>point_<wbr>care.<wbr>doctor_<wbr>office</code> | Non-hospital facility run by a physician - for treatment of people. |
| 502 | Veterinary Office |  | <code>point_<wbr>care.<wbr>veterinary_<wbr>office</code> | Non-hopsital facility run by a veterinarian - for treatment of animals. |
| 503 | Dentist Office |  | <code>point_<wbr>care.<wbr>dentist_<wbr>office</code> | A place where dental professionals practice dentistry and offer oral health care to patients. |
| 504 | Hospital |  | <code>point_<wbr>care.<wbr>hospital</code> | An institution providing medical and surgical treatment and nursing care for sick or injured people. |
| 505 | Urgent Care |  | <code>point_<wbr>care.<wbr>urgent_<wbr>care</code> | A medical facility or clinic that provides prompt treatment for illnesses and injuries that aren't life-threatening. |
| 506 | Physiotherapy |  | <code>point_<wbr>care.<wbr>physiotherapy</code> | A healthcare facility who focuses on restoring movement and function after injury, illness, or disability. |

## Education

| ID | Child | Grandchild | String Value (Deprecated) | Description |
| --- | --- | --- | --- | --- |
| 6 |  |  | <code>education</code> |  |
| 601 | School |  | <code>education.<wbr>schools</code> | An educational institution designed to provide learning spaces and learning environments for the teaching of students between K - 12 under the direction of teachers. |
| 602 | College  and University |  | <code>education.<wbr>college</code> | An education institution designed for instruction, examination, or both, of students  in many branches of advanced learning, conferring degrees in various faculties, and often embodying colleges and similar institutions. |
| 60201 | College  and University | Residence | <code>education.<wbr>college.<wbr>residence</code> | Places where faculty or students live |
| 60202 | College  and University | Common Area | <code>education.<wbr>college.<wbr>common</code> | Shared spaces for study, dining, or leisure activities |
| 60203 | College  and University | Athletic Facility | <code>education.<wbr>college.<wbr>athletic_<wbr>facility</code> | Facillities or stadiums for sporting competition |
| 60204 | College  and University | Dining | <code>education.<wbr>college.<wbr>dining</code> | On campus facility where food is served for students, staff and visitors |

## Office Building

| ID | Child | Grandchild | String Value (Deprecated) | Description |
| --- | --- | --- | --- | --- |
| 7 |  |  | <code>office_<wbr>building</code> |  |
| 701 | Office Building |  | <code>office_<wbr>building.<wbr>office_<wbr>building</code> | An office building, also known as an office block or business center is a form of commercial building which contains spaces mainly designed to be used for offices. Advertising displays may be in building lobbies, common areas, or in elevators. |
| 70101 | Office Building | Elevator | <code>office_<wbr>building.<wbr>office_<wbr>building.<wbr>elevator</code> | Enclosed, Vertical conveyance for people and goods |
| 70102 | Office Building | Lobby | <code>office_<wbr>building.<wbr>office_<wbr>building.<wbr>lobby</code> | Common space for tenants to meet and greet visitors and guests, typically near entrances |
| 70103 | Office Building | Gym | <code>office_<wbr>building.<wbr>office_<wbr>building.<wbr>gym</code> | Area within an office building that usually contains special equipment, where people go to do physical exercise and get fit. |
| 70104 | Office Building | Break Room | <code>office_<wbr>building.<wbr>office_<wbr>building.<wbr>break_<wbr>room</code> | A designated area in a workplace where employees can take breaks, relax, eat, and socialize. It serves as a space away from the main work area, offering a place for employees to de-stress, recharge, and interact with colleagues. |
| 702 | Warehouse |  | <code>office_<wbr>building.<wbr>warehouse</code> | A large building where raw materials or manufactured goods may be stored before their export or distribution for sale. |

## Recreational

| ID | Child | Grandchild | String Value (Deprecated) | Description |
| --- | --- | --- | --- | --- |
| 8 |  |  | <code>entertainment</code> | **Renamed in v2** from Entertainment.<br>Old string value <code>entertainment</code><br>New string value <code>recreational</code><br>Category rename, as some children are poorly categorised in "Entertainment", and a broader "Recreational" name is more versatile and accurate. |
| 801 | Recreational Location |  | <code>entertainment.<wbr>recreational</code> | Location where recreational and/<wbr>or leisure activities take place. |
| 80101 | Recreational Location | Theme Park | <code>entertainment.<wbr>recreational.<wbr>theme_<wbr>park</code> | An amusement park with a unifying setting or idea. |
| 80102 | Recreational Location | Museums and Gallery | <code>entertainment.<wbr>recreational.<wbr>museums_<wbr>gallery</code> | A building in which objects of historical, scientific, artistic, or cultural interest are stored and exhibited. e.g. "the Museum of Modern Art" |
| 80103 | Recreational Location | Concert Venue | <code>entertainment.<wbr>recreational.<wbr>concert_<wbr>venue</code> | Any location used for a concert or musical performance |
| 80104 | Recreational Location | Bowling Alley | <code>entertainment.<wbr>recreational.<wbr>bowling</code> | A location where patrons can take part in bowling activities |
| 80105 | Recreational Location | Restroom | <code>entertainment.<wbr>recreational.<wbr>restroom</code> | The restroom of a recreational facility, a location where recreational and/<wbr>or leisure activities take place. |
| 802 | Movie Theater |  | <code>entertainment.<wbr>movie_<wbr>theater</code> | Location for displaying long-format content on large screens. |
| 80201 | Movie Theater | Lobby | <code>entertainment.<wbr>movie_<wbr>theater.<wbr>lobby</code> | A corridor or hall connected with a larger room or series of rooms and used as a passageway or waiting room: such as a large hall serving as a foyer (as of a hotel or theater) |
| 80202 | Movie Theater | Food Court | <code>entertainment.<wbr>movie_<wbr>theater.<wbr>food_<wbr>court</code> | An area within a building (such as a shopping mall) set apart for food concessions. |
| 80203 | Movie Theater | Auditorium | <code>entertainment.<wbr>movie_<wbr>theater.<wbr>on_<wbr>screen</code> | **Renamed in v2** from On Screen.<br>Old string value <code>entertainment.<wbr>movie_<wbr>theater.<wbr>on_<wbr>screen</code><br>New string value <code>entertainment.<wbr>movie_<wbr>theater.<wbr>auditorium</code><br>Renamed so that it meets the definition of a `venue`. The proposed venue names the area, while the new `sign.asset.type` as part of `signage-properties` names `fixture.projection_screen` as the object.<br>An area within a theater where films are displayed on large screens, typically within an auditorium |
| 80204 | Movie Theater | Restroom | <code>entertainment.<wbr>movie_<wbr>theater.<wbr>restroom</code> | The restroom of a movie theater, a location for displaying long-format content on large screens |
| 803 | Sports Entertainment |  | <code>entertainment.<wbr>sports</code> | A venue that individuals or groups can play an active sport or activity. |
| 80301 | Sports Entertainment | Sport Arena | <code>entertainment.<wbr>sports.<wbr>arena</code> | A central area used for sports or other forms of entertainment and surrounded by seats for spectators. |
| 80302 | Sports Entertainment | Club House | <code>entertainment.<wbr>sports.<wbr>club_<wbr>house</code> | Locker rooms used by an athletic team |
| 80303 | Sports Entertainment | Restroom | <code>entertainment.<wbr>sports.<wbr>restroom</code> | The restroom of a venue that individuals or groups can play an active sport or activity. |
| 804 | Bar |  | <code>entertainment.<wbr>bars</code> | A retail business that serves alcoholic beverages. |
| 80401 | Bar | Restroom | <code>entertainment.<wbr>bar.<wbr>restroom</code> | The restoom of a retail business that serves alcoholic beverages. |
| 805 | Casual Dining |  | <code>entertainment.<wbr>casual_<wbr>dining</code> | A restaurant that serves moderately priced food in a casual atmosphere. |
| 80501 | Casual Dining | Restroom | <code>entertainment.<wbr>casual_<wbr>dining.<wbr>restroom</code> | The restroom of a restaurant that serves moderately priced food in a casual atmosphere. |
| 806 | QSR |  | <code>entertainment.<wbr>qsr</code> | A fast food restaurant, also known as a quick service restaurant within the industry, is a specific type of restaurant that serves fast-food cuisine and has minimal table service. |
| 80601 | QSR | Restroom | <code>entertainment.<wbr>qsr.<wbr>restroom</code> | The restroom of a fast food restaurant, also known as a quick service restaurant within the industry, is a specific type of restaurant that serves fast-food cuisine and has minimal table service. |
| 807 | Hotel |  | <code>entertainment.<wbr>hotels</code> | An establishment providing accommodations, means, and other services for travelers and tourists. |
| 80701 | Hotel | Lobby | <code>entertainment.<wbr>hotel.<wbr>lobby</code> | Commonly accessible shared spaces for guests at a hotel |
| 80702 | Hotel | Elevator | <code>entertainment.<wbr>hotel.<wbr>elevator</code> | Commonly accessible, enclosed spaces used to move between floors. |
| 80703 | Hotel | Room | <code>entertainment.<wbr>hotel.<wbr>room</code> | Locations occupied and restricted to a single guest |
| 80704 | Hotel | Bar | <code>entertainment.<wbr>hotel.<wbr>bar</code> | An area within a hotel that serves alcoholic beverages |
| 80705 | Hotel | Gym | <code>entertainment.<wbr>hotel.<wbr>gym</code> | Area within a hotel that usually contains special equipment, where people go to do physical exercise and get fit. |
| 80706 | Hotel | Restroom | <code>entertainment.<wbr>hotels.<wbr>restroom</code> | The restroom of an establishment providing accommodations, means, and other services for travelers and tourists. |
| ~~808~~ | ~~Golf Cart~~ |  | ~~<code>entertainment.<wbr>golf_<wbr>cart</code>~~ | ~~**Deprecated in v2** A vehicle, not a venue. The venue is the golf club. The cart may be modelled in `sign.asset.type`<br>A small motorized vehicle for golfers and their equipment.~~ |
| 809 | Night Club |  | <code>entertainment.<wbr>night_<wbr>club</code> | An establishment for nighttime entertainment, typically serving drinks and offering music, dancing, etc. |
| 80901 | Night Club | Restroom | <code>entertainment.<wbr>night_<wbr>club.<wbr>restroom</code> | The restroom of an establishment for nighttime entertainment, typically serving drinks and offering music, dancing, etc. |
| ~~810~~ | ~~High-End Dining~~ |  | ~~<code>entertainment.<wbr>high_<wbr>end_<wbr>dining</code>~~ | ~~**Deprecated in v1.2** Already deprecated in 1.2.<br>(Deprecate) A restaurant that serves expensive food. Often in a more formal atmosphere, and accepting or requiring reservations~~ |
| 811 | Casinos |  | <code>entertainment.<wbr>casino</code> | A public room or building where gambling games are played. |
| 81101 | Casinos | Restroom | <code>entertainment.<wbr>casino.<wbr>restroom</code> | The restroom of a public room or building where gambling games are played. |
| 812 | Convention Center |  | <code>entertainment.<wbr>convention_<wbr>center</code> | A large building or complex of buildings designed to host conventions, trade shows, exhibitions, and other large-scale events |
| 81201 | Convention Center | Restroom | <code>entertainment.<wbr>convention_<wbr>center.<wbr>restroom</code> | The restroom of a large building or complex of buildings designed to host conventions, trade shows, exhibitions, and other large-scale events |

## Public Services

| ID | Child | Grandchild | String Value (Deprecated) | Description |
| --- | --- | --- | --- | --- |
| 9 |  |  | <code>government</code> | **Renamed in v2** from Government.<br>Old string value <code>government</code><br>New string value <code>public_<wbr>services</code><br>Category rename, as some markets do not operate children venues as government entities (e.g Post Office), and Public services is more versatile and accurate. |
| 901 | DMV |  | <code>government.<wbr>dmv</code> | An office building, also known as an office block or business center is a form of commercial building which contains spaces mainly designed to be used for offices. Advertising displays may be in building lobbies, common areas, or in elevators. |
| 902 | Military Base |  | <code>government.<wbr>military_<wbr>bases</code> | A facility that houses and facilitates training for military personnel and operations. |
| 903 | Post Office |  | <code>government.<wbr>postal</code> | A facility that handles the receipt, delivery, and processing of mail, packages, or other postal services. |
| 904 | First Responder Facility |  | <code>government.<wbr>first_<wbr>responder_<wbr>facility</code> | A facility that houses and facilitates training and/<wbr>or living quarters for Police, Fire, EMS and other first responders |

## Financial

| ID | Child | Grandchild | String Value (Deprecated) | Description |
| --- | --- | --- | --- | --- |
| 10 |  |  | <code>financial</code> |  |
| 1001 | Bank |  | <code>financial.<wbr>bank</code> | A bank is a financial institution licensed to store or invest accountholders money |

## Residential

| ID | Child | Grandchild | String Value (Deprecated) | Description |
| --- | --- | --- | --- | --- |
| 11 |  |  | <code>residential</code> |  |
| 1101 | Apartment Building  and Condominium |  | <code>residential.<wbr>apartment</code> | A building that contains different residential units |
| 110101 | Apartment Building  and Condominium | Lobby | <code>residential.<wbr>apartment_<wbr>building.<wbr>lobby</code> | A corridor or hall connected with a larger room or series of rooms and used as a passageway or waiting room: such as a large hall serving as a foyer (as of a hotel or theater) |
| 110102 | Apartment Building  and Condominium | Elevator | <code>residential.<wbr>apartment_<wbr>building.<wbr>elevator</code> | Enclosed, Vertical conveyance for people and goods |
| 110103 | Apartment Building  and Condominium | Gym | <code>residential.<wbr>apartment_<wbr>building.<wbr>gym</code> | Area within a residential building that usually contains special equipment, where people go to do physical exercise and get fit. |

-------
## Changelog

- 2026-12-14 - [Daniel Harkin](https://www.linkedin.com/in/danielharkin) - First draft, for comment
