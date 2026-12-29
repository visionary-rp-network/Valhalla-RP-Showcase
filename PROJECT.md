# Inside Valhalla RP

Valhalla RP is Visionary Role Play Network (VRP)'s LeonidaMP city: a GTA6 roleplay project connecting character identity, activities, owned vehicles, businesses and progression through one economy. It brings the team's experience with Valhalla's FiveM/Qbox city and Broken Spur's RedM community into a different multiplayer runtime.

The visual direction is Vice City: dark navy panels, pink and mint accents, readable controls and a consistent identity from joining through everyday play. The aim is a city where players can build a character, earn a living, trade, own vehicles and create stories together.

The current server is in active development and play testing. The latest inspected installation runs 83 resources. A resource being present does not establish that every configured shop, interior or activity is ready for players.

**Creator / project lead: sovereign_rp** · [VRP Discord](https://discord.gg/KgXWuEBrSg) · [Twitch](https://www.twitch.tv/sovereign_rp)

## The player experience

| Area | What is being connected |
|---|---|
| Characters and arrivals | Multiple characters, identity details, appearance/clothing controls, a character preview, saved positions and selectable arrival destinations |
| Inventory and equipment | Items, bags, pictures, consumables, equipment use and a mouse/controller weapon-and-item wheel |
| Money | Cash, bank balances and dirty money use the existing server ledger; wallet inventory actions, drops and purchases connect to that authority |
| HUD and communication | Health, needs, stamina, stress and voice presentation; configurable HUD placement, vehicle display, radio channel roster and push-to-talk controls |
| Everyday interaction | Third-eye targets, nearby key prompts, progress panels, notifications and shared menu navigation |
| City information | F4 city hub, update notes, planned work, known bugs and player bug reports with a public staff-review summary |
| Transport | Owned vehicle storage, keys, dealerships, rentals, work vehicles, fuel/charging and workshop integrations |
| Activities | Fishing and fish sales, world-bin scavenging, crafting, collection/processing chains, vehicle contracts and street sales |
| Services and businesses | Shops, job/society infrastructure, banking, bills, phone, residence and workshop resources; site setup and complete business loops remain under review |
| Downed gameplay | Paid on-site recovery after two minutes, free hospital recovery after five minutes, and a five-second hold to confirm |

## An economy with connected activities

Players should be able to take an activity through its complete loop. A catch needs a buyer; collected supplies need a recipe; a vehicle needs storage and running costs. The project uses the existing Core inventory, accounts and vehicle records rather than starting a competing economy for each imported feature.

Current development connects:

- **Fishing:** rod use, cast/reel presentation, bait, catch settlement and a fish buyer. Players have confirmed the fishing mechanics work; presentation and broader acceptance continue.
- **Scavenging:** native bin discovery, editable loot, capacity checks, shared cooldowns and crafting materials. Actual prop coverage and reward balance still need checks across the city.
- **Crafting and processing:** supplies, collection points, benches, recipes and finished products. Existing saved collection and processing locations are preserved during upgrades.
- **Street trade:** short NPC transactions, refusal/cancellation, street reputation and progression-based prices using the same item and dirty-money authority.
- **Cultivation:** reviewed XEL cultivation adaptations for plants and drying, connected to Valhalla product names and existing processing. Wider planting, growth and restart behavior need gameplay acceptance.
- **Vehicle work:** ownership, storage, workshop selections, vehicle contracts and chop/export workflows. Eligibility, safe delivery areas and repeat settlement remain part of testing.
- **Robberies:** native-register third-eye targeting now replaces the old generic register-menu payout. The installed flow uses two timing pins, a six-second drawer search and store/player cooldowns. Counter access and animation alignment need gameplay checks.
- **Jobs:** delivery, courier, freight, forestry/mining and other career templates are available for development. Unplaced objectives or inaccessible sites are drafts, not advertised working jobs.

## Vehicles and places

The city includes public garages and specialist dealership configurations for different vehicle types. Ownership, retrieval, delivery bays and workshop options must agree about the same vehicle. Saved appearance work includes paint, parts, livery, roofs and extras; differences between supported native presets remain an open runtime issue.

Location work separates the NPC, interaction target, map marker, pedestrian arrival and vehicle bay. A dot on the map is not proof of an accessible interior. Staff tooling supports review and editing while preserving saved overrides. Shop access, closed shutters, heist stages and safe arrival ground are still being audited.

## Tools for running the city

- **Command Center / City Builder:** grouped interaction categories, location editing, collections, supplies, benches, recipes, garages, dealerships and route configuration.
- **Staff tools:** player support, saved bug reports and a curated public issue board without publishing private player reports or logs.
- **Release process:** checked Git revisions, file-hash manifests, pre-update backups and installation receipts. Private server data and keys remain outside the public showcase.
- **Interface sources:** shared Vice-style menus, prompts and progress components, plus browser tests for input and layout. The [gallery](GALLERY.md) contains real browser renders using sample state.

## What is ready, and what is still being worked on?

| Status | Current position |
|---|---|
| Installed and startup verified | Shared Vice prompts; fishing UI; register skill checks; city update board; garage/native-health corrections; supporting inventory, economy and interaction resources |
| Player confirmation recorded | Food/money use and fishing mechanics; some character, vehicle-light and other individual checks. These confirmations are not blanket acceptance of every feature |
| Needs repeat gameplay tests | Fresh/repeated joins, character appearance, arrival destinations, garage colors/livery, shared native-car tools, needs/downed recovery, register targeting and controller flow |
| Runtime or location work remains | Completely unshared native-car unlocking, native underwater oxygen/scuba UI, certain vehicle preset variants, closed workshop doors and inaccessible/misaligned interactions |
| Later integrations | Deeper mechanic ecosystem work, LB Phone/tablets, racing/heist tablet experiences and expanded player-run businesses/housing |

There is no claim of complete FiveM/Qbox plug-and-play compatibility. Reviewed scripts and designs are adapted to LeonidaMP's actual resource, entity, input and UI APIs. GTA V maps, engine binaries and other servers' private resources are not part of this showcase.

## Visionary Role Play Network (VRP) projects

| Project | Platform and focus |
|---|---|
| **Valhalla RP — LeonidaMP** | This GTA6 city, interfaces, activities and administration tools |
| **Valhalla RP — FiveM/Qbox** | The team's FiveM city and an existing source of owned configurations and gameplay experience |
| **Broken Spur** | RedM roleplay project and existing server/community work |
| **Broken Humanity** | FiveM zombie-survival MMO project built on BS19 |
| **Broken Spur cocaine system for RSG/RedM** | [Public resource project](https://github.com/visionary-rp-network/bs-cocaine-rsg), with creator credit to sovereign_rp / VRP and original RSG attribution |

These are related projects, not a statement that their resources run unchanged across platforms. Their private repositories remain private.

[Server page and joining guide](README.md) · [UI gallery](GALLERY.md) · [Credits](CREDITS.md) · [Project and third-party notices](LICENSES.md)
