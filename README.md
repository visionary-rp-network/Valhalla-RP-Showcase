# Valhalla RP

**A Visionary Role Play Network (VRP) project · Creator / project lead: sovereign_rp**

A GTA6 roleplay city built on **LeonidaMP** and **LeonidaOS**, bringing our Valhalla FiveM/Qbox and Broken Spur RedM experience into Leonida. Characters, inventory, money, vehicles, businesses and activities connect through the same server records and economy.

**[Community Discord](https://discord.gg/KgXWuEBrSg)** · [sovereign_rp on Twitch](https://www.twitch.tv/sovereign_rp)

## Join Valhalla

- **Server browser name:** Valhalla RP
- **Direct Connect:** `128.254.184.73:30140`
- **Configured slots:** 32
- **Client:** [LeonidaMP launcher](https://sixm.run/en/download)
- **Help:** [Player setup guide](PLAYER-SETUP.md) · [Download help package](downloads/Valhalla-Player-Setup.zip)

## Server showcase

![Valhalla RP: inventory, equipment wheel, criminal tablet and vehicle customization](images/valhalla-ui-showcase-20261230.png)

A share board composed from actual UI captures with sample state. The equipment wheel is an earlier capture. [Full gallery](GALLERY.md) · [Media notes](MEDIA-NOTES.md) · [Latest changes and player checks](LATEST-UPDATES.md).

| Inventory and storage | City hub |
|---|---|
| ![Valhalla inventory and carried storage](images/01-inventory-vice-glass.jpg) | ![Valhalla city hub and settings navigation](images/35-valhalla-city-hub.png) |

| Weapon and item wheel | Clothing studio |
|---|---|
| ![Valhalla equipment wheel](images/08-equipment-wheel-weapons.jpg) | ![Valhalla clothing studio](images/11-clothing-studio.jpg) |

| Vehicle dealerships | Crafting and processing |
|---|---|
| ![Valhalla specialist dealership interface](images/17-dealership-categories.png) | ![Valhalla processing workbench](images/21-processing-workbench.png) |

## Crime, HUD and activities

![Drug processing, HUD, fishing and register robbery](images/valhalla-gameplay-showcase-20261230.png)

## Radio, clothing and progression

![Radio, clothing studio, vehicle collections and street reputation](images/valhalla-radio-style-showcase-20261230.png)

These boards combine actual UI captures with sample state. Individual captures and earlier-version notes are in the [media record](MEDIA-NOTES.md).

## The server

The latest inspected installation runs **83 resources**. The city is in active development and play testing. This overview covers the whole project; individual systems have different testing and location-readiness requirements.

### Characters, appearance and arrivals

- Multiple character slots, identity details and character previews.
- Character creation, clothing selection, saved appearance and temporary clothing controls.
- Last-location return, selectable arrival destinations and starter-vehicle entitlement for new characters.
- Work on reliable reconnects, safe ground loading and consistent appearance between sessions.

### Inventory, money and equipment

- Item inventory, bags, item pictures, ground drops and pickup.
- Cash, bank balances and dirty money connected to the existing account ledger.
- Wallet inventory actions for cash and dirty money, including Give and Drop flows.
- Food, drinks, bandages and other consumables tied to needs/effects and item consumption.
- Weapons, compatible ammunition, reload handling and armour integrations.
- A custom weapon/item wheel with mouse and controller support.
- Equipment and tool integrations, including repair kits, lockpicks, slim jims and binoculars. Unshared native-car access and some native equipment remain limited by runtime support.

### HUD, menus and communication

- Vice City styling across shared menus, prompts, progress panels and notifications.
- Configurable HUD placement, health, hunger, thirst, stamina, stress and voice presentation.
- Vehicle speed/fuel display, compass and navigation-related interfaces.
- Third-eye interactions, nearby key prompts and keyboard/controller input handling.
- F1 actions, F4 city hub, radio roster, channel controls and push-to-talk.
- City update notes, coming updates, known bugs and staff-reviewed public bug notices.
- Native/RP control coordination to reduce overlapping menus and unintended actions.

### Vehicles and transport

- Vehicle ownership, keys, garage storage and retrieval.
- Dealership configurations by vehicle type, including cars, motorcycles, off-road vehicles, boats and aircraft; individual sites and delivery bays are being reviewed.
- Starter-vehicle entitlement, rentals, work vehicles and service fleets.
- Fuel and EV-charging integrations, repair and workshop workflows.
- Saved paint, fitted parts, livery, extras and roof/preset handling, with remaining native-preset limitations documented.
- Chop-shop sales, staged dismantling, salvage materials and vehicle export/boost contracts.
- Registration of eligible stolen shared street cars, paid from bank, with a new plate and garage storage.
- Vehicle locator and transport/location administration tools.

### Jobs, businesses and services

- Job-center and duty infrastructure, job grades, society accounts, banking and bills.
- Police/medical foundations: service fleets, equipment, restraints/searches, fines, rescue and dispatch notifications.
- Shops and service categories for general goods, hardware, clothing, weapons, clinics and fuel.
- Crafting benches, editable recipes, supply points and collection locations for activity/business development.
- Delivery, courier, freight, forestry/mining and other career templates. A route without placed, accessible objectives remains a draft.
- Existing phone, residence, casino, taxi, advertisements, emotes and social resources provide foundations for further city development; their presence does not certify every service or location.
- Deeper mechanic integrations, LB Phone/tablets, racing/heist tablets and expanded player-run businesses/housing remain later work.

### Crime, progression and player interaction

- Cannabis/cocaine collection, processing, packaging and supply chains.
- Reviewed cultivation/drying adaptations connected to Valhalla's product names and economy.
- NPC street sales, refusal/cancellation, street reputation and progression-based pricing.
- Contraband buyers, valuables buyers and a separate dirty-money laundering flow.
- Heist templates with tools, stages and cooldowns; accessible targets still require location review.
- Third-eye register robbery with two timing pins, a timed drawer search and store/player cooldowns.
- Player pocket robbery for hands-up, restrained or downed targets, with separate worn-bag access rules and server-side distance/session checks.
- Vehicle theft, chop/export contracts and eligible stolen-car registration.

### Scavenging, fishing and crafting

- Native trash-bin discovery, searchable loot, capacity checks and shared cooldowns.
- Materials that feed into workbench recipes and other item progression.
- Fishing rod use, cast/reel presentation, bait, catches and fish sales.
- Collection/processing benches and editable outputs using the same inventory authority.

### Health and recovery

- Native-health readback connected to RP health, needs and downed-state handling.
- Consumable/stress effects, armour integration and medical-role support.
- Paid on-site recovery after **two minutes**, or free hospital recovery after **five minutes**.
- A continuous **five-second hold** to confirm recovery.
- Native underwater oxygen/scuba presentation remains unfinished; it is not listed as a completed HUD feature.

### Staff tools and city building

- Command Center / City Builder with grouped interaction categories.
- Placement/editing for shops, supplies, collection points, processing benches, recipes, garages, dealerships and routes.
- Separate interaction, map-marker, pedestrian-arrival and vehicle-bay review.
- Player support, saved bug reports and public issue summaries that exclude private report details.
- Git-based releases with checks, pinned file manifests, pre-update backups and installation receipts.

## How the systems fit together

Activities use the existing Core inventory, cash/bank/dirty-money accounts and vehicle ownership records. A sale, purchase, crafting result or vehicle hand-in should settle against those same records rather than introducing a second economy.

FiveM/Qbox features and owned scripts are reviewed and adapted to LeonidaMP's actual APIs. This is not a claim that arbitrary FiveM scripts run unchanged. Original platform, resource and asset notices remain in place.

## Current status and ongoing work

Installed work includes the shared Vice interfaces, city update board, fishing UI, register skill checks and garage/native-health corrections. Players have confirmed individual food/money and fishing flows. Source/browser/startup checks and player acceptance are recorded separately.

Repeat joins and spawn travel, character appearance, garage variants, controller flows and real-world interaction coverage still need repeat checks. Completely unshared native-car unlocking, native oxygen/scuba UI, certain vehicle presets and closed workshop doors remain open. Shop, heist, job and transport points are being audited for actual access and safe placement.

## Visionary Role Play Network projects

| Project | Platform and focus |
|---|---|
| **Valhalla RP — LeonidaMP** | This GTA6 city, connected gameplay, Vice interfaces and staff tools |
| **Valhalla RP — FiveM/Qbox** | Our FiveM city and existing owned configurations/gameplay work |
| **Broken Spur** | RedM roleplay community and server development |
| **Broken Humanity** | FiveM zombie-survival MMO project built on BS19 |
| **Broken Spur cocaine system** | [Public RSG/RedM resource project](https://github.com/visionary-rp-network/bs-cocaine-rsg), credited to sovereign_rp / VRP and the original RSG authors |

## Screenshots, details and community

[Full UI gallery](GALLERY.md) · [Detailed project notes](PROJECT.md) · [Player setup](PLAYER-SETUP.md) · [Discord progress post](DISCORD-POST.md)

The gallery keeps individual UI screenshots together, including fishing, interactions, recovery, register skill checks and workshop menus. Captions identify sample browser states and historical captures.

## Project credit and licenses

> Platform attribution: LeonidaMP and LeonidaOS contributors. See the retained original-author notices.

**sovereign_rp / Visionary Role Play Network (VRP)** lead Valhalla RP's identity, direction, city configuration and project-specific integration work. The underlying multiplayer platform, LeonidaOS and original framework/resources are credited to **LeonidaMP** and their respective authors. Reviewed adaptations retain their original notices.

[People and upstream credits](CREDITS.md) · [Project attribution](NOTICE.md) · [License index](LICENSES.md)

This public repository publishes server information, documentation and showcase material. Private server source, credentials, player records and game files remain separate. This is an independent community project, not an official platform release or endorsement.
