![The asset of a sign](../../_img/header-asset.jpg)

# `asset` specification

>Part of the OpenOOH [`signage-properties`](../../README.md) specification.

The `asset` of a `sign` is the physical object, surface or structure that carries the `sign`.

## Properties

| Property           | Type  | Notes and Guidance                          | Example                |
| ------------------ | ----- | :------------------------------------------ | :--------------------- |
| `sign.asset.type`  | Value | A type, from the taxonomy below             | `architectural.facade` |
| `sign.asset.alias` | List  | A comma-separated list of regional aliases. | `spectacular`          |
## `asset.type`

IDs will be assigned to this taxonomy once the feedback period ends.

### Dedicated Advertising Structures `advertising`

A structure that exists only to carry advertising.

| Asset     | Child | Value                   | Description                                                                                                                                                                                                                                                                      | Known Aliases                                                                         |
| --------- | ----- | ----------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------- |
| Billboard |       | `advertising.billboard` | Typically a large or medium format `sign`, often with an `elevation` above ground level that's more than the `height` of the `sign`'s visible ad area. A `billboard` is often mounted on one or many structural poles, legs, or trusses. One asset can contains multiple `signs` | Unipole, Bulletin,<br>Megacom<br>Super 6                                              |
| Hoarding  |       | `advertising.hoarding`  | Typically a large format `sign`, typically starting at ground level, or dressed with cladding or fencing down to ground level, and with a `sign` elevation not greater than its height. Often installed roadside, or around the perimeter of properties.                         | Billboard (UK), Barricade, Town Fence                                                 |
| Totem     |       | `advertising.totem`     | A free-standing advertising structure, typically around 3m in total height, which often contains multpiple signs.                                                                                                                                                                | MUPI, DUPI, Digital MUPI, Urban Panel, 6 Sheet, D6, Digital 6 Sheet, Citybright, Link |
| Pillar    |       | `advertising.pillar`    | A free-standing cylindrical structure with (often multiple) advertising `signs` around its curved surface.                                                                                                                                                                       | Morris Column, Litfaßsäule                                                            |
| Standee   |       | `advertising.standee`   | A free-standing `sign` that is not fixed in place, typically used indoors, e.g. cut-outs, roll-up banners and portable floor-standing digital screens.                                                                                                                           | Digital Standee, Digital Poster, Roll-Up Banner                                       |
| Flag      |       | `advertising.flag`      | A hanging flexible media, not fully framed, and rarely illuminated, whose support may or may not be fixed fixed in one location. The `sign` hangs from one or more (but not all) sides, on its own pole or frame. Banners on lamp posts are Lamp Post.                           | Banner                                                                                |
| Balloon   |       | `advertising.balloon`   | An elevated balloon, fixed to a single spot on the ground, with `signage` around its surface. Often found on beaches.                                                                                                                                                            |                                                                                       |

### Architectural

The fabric of a building or structure, including its walls, openings, floors, ceilings and structural members.

| Asset          | Child | Value                          | Description                                                                                                                                                                                                                      | Known Aliases                                                                                                                 |
| -------------- | ----- | ------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| Wall           |       | `architectural.wall`           | An advertising `sign` on part of an interior or exterior wall, whether fixed to it, painted on it or projected onto it. Differentiated from Wall Wrap and Facade in that it covers only a small portion of the total wall space. | Light Box, Diorama, Mural, Restroom Panel, Escalator Panel, Digital Escalator Panel, Digital Escalator Frame, Escalator Shaft |
| Wall Wrap      |       | `architectural.wall_wrap`      | Advertising media covering the majority of an interior wall, corridor or tunnel. The exterior equivalent is Facade.                                                                                                              | Corridor Branding, Tunnel Wrap                                                                                                |
| Facade         |       | `architectural.facade`         | Advertising media covering the majority of the walls and/or windows of one or many elevations of an entire building.                                                                                                             | Building Wrap, Wallscape, Building Banner, Mesh Banner                                                                        |
| Roof           |       | `architectural.roof`           | A large format advertising `sign`, similar to a hoarding but installed on the roof of a building.                                                                                                                                | Rooftop                                                                                                                       |
| Bulkhead       |       | `architectural.bulkhead`       | A horizontal architectural member, going overhead, used as an advertising surface. Typically seen in indoor environments like malls and rail stations.                                                                           | Soffit                                                                                                                        |
| Ceiling-Hung   |       | `architectural.ceiling_hung`   | `signs` suspended from a ceiling.                                                                                                                                                                                                | Sky Banner, Hanging Banner                                                                                                    |
| Column         |       | `architectural.column`         | A vertical architectural member, covered on more than one side with advertising media. Single-side wraps fit the definition of Wall.                                                                                             | Pillar Wrap                                                                                                                   |
| Window         |       | `architectural.window`         | Advertising media applied to a window, or displayed behind it and facing out.                                                                                                                                                    | Windowscape, Window Cling, In-Window, Storefront Posting                                                                      |
| Door           |       | `architectural.door`           | Advertising media on a door, including the sliding doors between a rail platform and the tracks. Lift and elevator doors use Elevator.                                                                                           | Door Decal, Platform Screen Door, Platform Edge Door                                                                          |
| Floor          |       | `architectural.floor`          | A flat surface people walk on, indoors or outdoors.                                                                                                                                                                              | Floor Decal, Ground Decal, Floor Covering                                                                                     |
| Stairs         |       | `architectural.stairs`         | A series of steps between two levels, e.g. media on the risers.                                                                                                                                                                  | Stair Riser, Stair Decal                                                                                                      |
| Escalator      |       | `architectural.escalator`      | An escalator or moving walkway: media on its cladding, handrails or steps, or `signs` fixed to it. `signs` on the walls beside an escalator use Wall.                                                                            | Escalator Wrap                                                                                                                |
| Elevator       |       | `architectural.elevator`       | A lift or elevator, with media inside its car, on its car or landing doors, or `signs` fixed to it. `signs` on the walls of a lift lobby use Wall.                                                                               | Adlift, In-Elevator, Elevator Display, Elevator Door Wrap                                                                     |
| Bridge         |       | `architectural.bridge`         | An advertising `sign` covering the overhead visible face of a bridge, with a span that is typically perpendicular to the direction of travel of the audience passing through the `viewshed`.                                     | Bridge Cling                                                                                                                  |
| Viaduct Pillar |       | `architectural.viaduct_pillar` | Architectural support pillars wrapped in advertising media, typically supporting a viaduct for road or rail infrastructure.                                                                                                      |                                                                                                                               |

### Fixture

Equipment installed in a place, that is not part of its fabric and is not moved around.

| Asset | Child | Value | Description | Known Aliases |
| --- | --- | --- | --- | --- |
| Ticket Barrier |  | `fixture.ticket_barrier` | Ticket gates and turnstiles. | Ticket Gateway, Turnstile |
| Projection Screen |  | `fixture.projection_screen` | A surface that exists to receive a projected image, e.g. a cinema screen. Projections onto other surfaces use that surface's asset (e.g. Facade, Wall, Floor). | Cinema Screen |
| Counter |  | `fixture.counter` | Media on a service counter or bar, e.g. its front panel or top. | Bar Front, Counter Mat, Reception Desk |
| Checkout |  | `fixture.checkout` | Media on a retail checkout, e.g. its conveyor belt, belt dividers or bagging area. | Checkout Belt, Divider Bar |

### Street Furniture

Furniture in the public realm whose primary function is not advertising.

| Asset      | Child | Value                         | Description                                                                                                             | Known Aliases                                        |
| ---------- | ----- | ----------------------------- | ----------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------- |
| Shelter    |       | `street_furniture.shelter`    | An advertising `sign` forming part of the structure of a bus, tram or taxi shelter, typically in the format of a totem. | Bus Shelter, Bus Stop, Transit Shelter               |
| Bench      |       | `street_furniture.bench`      | Advertising on the backrest or body of a public bench.                                                                  | Bus Bench                                            |
| Lamp Post  |       | `street_furniture.lamp_post`  | An advertising `sign` mounted on the pole of a lamp post or utility pole. Often double-sided, and rear-illuminated.     | Light Pole, Lamppost Banner, Pole Banner, Power Pole |
| Receptacle |       | `street_furniture.receptacle` | Litter bins and recycling containers.                                                                                   | Bin                                                  |
| Stall      |       | `street_furniture.stall`      | A small staffed structure selling goods or services, with advertising on one or more sides.                             | Newsstand, Kiosk, Market Stall, Coffee Kiosk         |


### Merchandising

Retail furniture that holds or shows products.

| Asset          | Child | Value                          | Description                                                                     | Known Aliases                                  |
| -------------- | ----- | ------------------------------ | ------------------------------------------------------------------------------- | ---------------------------------------------- |
| Shelf          |       | `merchandising.shelf`          | Media on a retail shelf, e.g. on its front edge, or fixed to it and facing out. | Shelf Edge, Shelf Strip, Shelf Talker, Wobbler |
| Refrigerator   |       | `merchandising.refrigerator`   | Media on a refrigerated cabinet or freezer, e.g. on its doors.                  | Cooler Door, Freezer Door, Fridge              |
| Heated Cabinet |       | `merchandising.heated_cabinet` | Media on a heated food cabinet or warmer.                                       | Hot Food Cabinet, Warmer                       |
| Gondola End    |       | `merchandising.gondola_end`    | Media on the end of a run of shelving.                                          | End Cap, Aisle End                             |
| Display Stand  |       | `merchandising.display_stand`  | A free-standing unit that holds products, with media on it.                     | FSDU, Floor Stand, Dump Bin                    |
| Shopping Cart  |       | `merchandising.shopping_cart`  | Media on a shopping cart.                                                       | Trolley                                        |

### Machine

Unstaffed, powered equipment that the public uses. Toppers mounted on machines are children of the machine.

| Asset             | Child  | Value | Description                                                                                                                                                | Known Aliases                                            |
| ----------------- | ------ | --- | ---------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------- |
| Vending Machine   |        | `machine.vending_machine` | An advertising `sign` as part of a structure whose primary function is to dispense products.                                                               |                                                          |
| Fuel Pump         |        | `machine.fuel_pump` | Media on the body, built-in screen or nozzle of a fuel dispenser.                                                                                          | Gas Pump, Pump Screen, Gas Station TV, Nozzle            |
| Fuel Pump         | Topper | `machine.fuel_pump.topper` | An advertising structure mounted on top of a fuel dispenser.                                                                                               | Pump Topper                                              |
| ATM               |        | `machine.atm` | Media on a cash machine, including its own screen.                                                                                                         | Cash Machine                                             |
| ATM               | Topper | `machine.atm.topper` | An advertising structure mounted on top of a cash machine.                                                                                                 | ATM Topper                                               |
| Ticket Machine    |        | `machine.ticket_machine` | A self-service ticket or fare machine.                                                                                                                     |                                                          |
| Interactive Kiosk |        | `machine.interactive_kiosk` | An unstaffed structure that gives information or a service, e.g. wayfinding, Wi-Fi, phone calls or device charging, with advertising on one or more sides. | Link Kiosk, Wayfinding Kiosk, Phone Box, Charging Locker |
| Charging Station  |        | `machine.charging_station` | An electric vehicle charger, with advertising on its body or its own screen.                                                                               | EV Charger, Charge Point                                 |
| Tablet            |        | `machine.tablet` | A tablet the public can use, fixed to a table, counter or wall, e.g. for ordering, payment, games or device charging.                                      | Table Tablet, Charging Tablet, Ordering Tablet           |

### Vehicle Body

The exterior body of a vehicle. Toppers mounted on vehicles are children of the vehicle.

| Asset            | Child        | Value                                 | Description                                                                                                              | Known Aliases                                          |
| ---------------- | ------------ | ------------------------------------- | ------------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------ |
| Bus              |              | `vehicle_body.bus`                    | Advertising media covering all or part of the body and/or windows of a bus or coach.                                     | Bus Wrap, Bus Livery                                   |
| Taxi             |              | `vehicle_body.taxi`                   | Advertising media covering all or part of the body and/or windows of a taxi or rideshare vehicle.                        | Taxi Wrap, Taxi Livery                                 |
| Taxi             | Topper       | `vehicle_body.taxi.topper`            | An advertising structure mounted on top of a taxi or rideshare vehicle.                                                  | Taxi Top, Taxi Rooftop                                 |
| Rail             |              | `vehicle_body.rail`                   | Advertising media covering all or part of the body and/or windows of a rail carriage (tram, train, metro, subway, etc.). | Rail Wrap, Tram Wrap, Brand Train                      |
| Truck            |              | `vehicle_body.truck`                  | Advertising media on the body of a truck or van in normal service.                                                       | Truckside, Fleet Wrap                                  |
| Private Vehicle  |              | `vehicle_body.private_vehicle`        | Advertising media on the body of a privately owned car.                                                                  | Car Wrap                                               |
| Bicycle          |              | `vehicle_body.micromobility.bicycle`  | Advertising media on a bicycle or e-bike, including shared hire bikes and cargo bikes.                                   | Bike Wrap, Hire Bike, Bike Share, Cargo Bike           |
| Scooter          |              | `vehicle_body.micromobility.scooter`  | Advertising media on a kick scooter or e-scooter, including shared hire scooters.                                        | Scooter Wrap, E-Scooter, Hire Scooter                  |
| Pedicab          |              | `vehicle_body.micromobility.pedicab`  | Advertising media on a pedal-powered passenger vehicle.                                                                  | Rickshaw, Cycle Rickshaw, Bike Taxi, Trishaw           |
| Boat             |              | `vehicle_body.boat`                   | Advertising media on a boat or ferry in normal service.                                                                  | Ferry Wrap                                             |
| Aircraft         |              | `vehicle_body.aircraft`               | Advertising media on the body of an aircraft in normal service.                                                          | Aircraft Livery                                        |
| Mobile Billboard |              | `vehicle_body.mobile_billboard`       | A vehicle or trailer built or converted only to carry advertising.                                                       | Advan, Digital Mobile Billboard, Adbike                |
| Floating Signage |              | `vehicle_body.floating_signage`       | A boat or barge built or converted only to carry advertising.                                                            | Floating Billboard, Billboard Boat                     |
| Motorbike        |              | `vehicle_body.motorbike`              | Advertising media on the body of a motorbike or moped.                                                                   | Moped, Motorcycle, Motor Scooter, Moto Taxi, Boda Boda |
| Motorbike        | Delivery Box | `vehicle_body.motorbike.delivery_box` | An advertising box or case mounted on the back of a motorbike or moped, typically used for deliveries.                   | Top Box, Delivery Box, Rear Box                        |

### Vehicle Interior

Surfaces and fittings found only inside a vehicle. Floors, windows and doors inside a vehicle use their own assets (e.g. Floor, Window), with the vehicle interior as the venue.

| Asset         | Child | Value | Description                                                                                                                                                                      | Known Aliases                                                      |
| ------------- | ----- | --- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------ |
| On-Wall       |       | `vehicle_interior.on_wall` | A frame or screen on the interior wall of a vehicle, between or beside its windows or doors.                                                                                     | Car Card, Interior Frame, Wall Screen, Door Panel                  |
| Overhead Card |       | `vehicle_interior.overhead_card` | A card or screen in the curved cove between the interior wall and the ceiling of a vehicle.                                                                                      | Cove Card, Header Card, Above-Window Card                          |
| Grab Handle   |       | `vehicle_interior.grab_handle` | Media on a hand strap, grab handle or rail.                                                                                                                                      | Strap Hanger, Hand Strap                                           |
| Partition     |       | `vehicle_interior.partition` | Media on the partition between a vehicle's driver and its passengers, including screens built into it.                                                                           | Taxi TV, Rideshare Tablet, Partition Screen                        |
| Seat Back     |       | `vehicle_interior.seat_back` | Media on the back of a seat or headrest, a tip seat or a tray table, including screens built into them, e.g. in aircraft, coaches, trains and taxis.                         | Headrest, Tip Seat, Tray Table, Seat-Back Screen, In-Flight Screen |
| Interior Body |       | `vehicle_interior.interior_body` | Advertising media applied directly to the inside walls, ceiling or panels of a vehicle, covering the majority of them. Frames and screens added to the walls are On-Wall. | Carriage Wrap, Train Interior Wrap, Bus Interior Wrap              |

### Aerial

Media in the air.

| Asset            | Child | Value                     | Description                                                                          | Known Aliases                       |
| ---------------- | ----- | ------------------------- | ------------------------------------------------------------------------------------ | ----------------------------------- |
| Dirigible        |       | `aerial.dirigible`        | Any lighter-than-air advertising medium such as balloons, zeppelins and inflatables. | Blimp, Airship, Balloon, Inflatable |
| Plane Banner Tow |       | `aerial.plane_banner_tow` | A banner towed by an aircraft.                                                       | Aerial Banner                       |
| Kite             |       | `aerial.kite`             | A kite carrying or forming advertising media, flown from the ground.                 |                                     |

## `sign.asset.alias`

Regional and trade names for assets, with the `asset.type` they most often match. Where an alias matches more than one `asset.type`, choose using other data. Size classes and selling formats are included, because they appear in many inventory models, but their detail belongs in other fields as noted.

The accepted values are listed in the [asset aliases registry](../../registries/asset-aliases.md).

-------
## Changelog

- 2026-12-11 - [Daniel Harkin](https://www.linkedin.com/in/danielharkin) - First published for comment
- 2026-12-14 - [Daniel Harkin](https://www.linkedin.com/in/danielharkin) - Moved the table of accepted values to the [asset aliases registry](../../registries/asset-aliases.md)
- 2026-12-14 - [Daniel Harkin](https://www.linkedin.com/in/danielharkin) - Renamed Wall-Mounted to Wall, Roof Panel to Roof, and Building Wrap to Facade
- 2026-12-14 - [Daniel Harkin](https://www.linkedin.com/in/danielharkin) - Added Elevator, which now includes lift and elevator doors
