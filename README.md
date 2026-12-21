# Steel & Oil

**A work-in-progress World War II era total conversion for [0 A.D.](https://play0ad.com) 0.28 "Boiorix".**

No infantry: every unit is a vehicle, a warship or an aircraft. The economy runs on supply convoys and oil, and everything that moves burns fuel.

Steel & Oil is made by one person together with Claude (an AI assistant). Since v0.0.6 most units and buildings use the "WW2 RTS & SLG" asset packs by Winyunq (CC BY 4.0, see Credits); the gameplay systems, AI and adaptations are made for this mod. The focus so far has been on gameplay. The game is already playable from start to finish against the AI.

> **Status:** early, playable WIP. Expect bugs and balance changes.

---

## Download

Get the latest version from the **[Releases](../../releases)** page.

You need **0 A.D. 0.28.0**.

## Installation

1. Download `steel-and-oil-<version>.zip` from Releases.
2. Install it in either of these ways:
   - **Easy:** rename the file to `steel-and-oil-<version>.pyromod`, then double-click it (or drag it onto `pyrogenesis.exe`). The game installs it for you.
   - **Manual:** extract the zip into `Documents\My Games\0ad\mods\steel-and-oil\`, so that `mod.json` sits directly inside that folder.
     - Linux: `~/.local/share/0ad/mods/steel-and-oil/`
     - macOS: `~/Library/Application Support/0ad/mods/steel-and-oil/`
3. Start the game, open **Settings → Mod Selection**, enable **Steel & Oil** (keep `public` enabled), then click **Start Mods**.

To update, remove the old `steel-and-oil` folder first, then install the new version.

---

## What is different from 0 A.D.

- **No infantry.** Tanks, artillery, support vehicles, warships and aircraft only.
- **Fuel.** Every vehicle, ship and aircraft burns Oil while moving. Supply lines matter: an empty tank stops a unit, and an aircraft that runs dry crashes.
- **Real airfields.** Aircraft taxi, take off, fly a landing pattern and land on runways. Aircraft Carriers work as floating airfields.
- **Air warning.** A Radar warns you of incoming enemy aircraft, and parked fighters scramble on their own.
- **Amphibious landings.** Transport Ships carry tanks across the water while warships cover the beach.
- **Custom AI.** It plays a full game: economy, army, navy, air force and landings.

## How to play (quick overview)

- **Factions:** Alize, Axiom, Soyuz and Yotama. They share one roster and differ by faction bonuses.
- **Building:** only the Bulldozer can build.
- **Research:** done at the Headquarters. It unlocks new units step by step, for example Artillery → Light → Medium → Heavy Tank.
- **Gold:** Cargo Trucks haul Gold from mines to the Steel Mill or the Headquarters.
- **Oil:** Oil Tankers pump Oil from Offshore Rigs and bring it back to the Oil Refinery.
- **Refuelling:** at the Oil Refinery, or in the field with a Fuel Truck.
- **Repairs:** Repair Vehicles fix damaged units and buildings. Factories, Shipyards and Airfields repair your units nearby.
- **Counters:**
  - Heavy Tank beats Medium, Medium beats Light, Light beats Self-propelled Artillery, and artillery beats Heavy.
  - Submarines and torpedoes hunt big ships; Destroyers hunt submarines.
  - Fighters and Flak defend against bombers.

## Known issues

- AI amphibious landings are still clumsy.
- Ships and vehicles sometimes jostle each other.
- Some leftover 0 A.D. interface text and buttons remain.

Please report bugs in the forum thread or in [Issues](../../issues). It helps a lot if you include:
- what happened and what you expected;
- your `mainlog.html` / `interestinglog.html` if there was an error (Windows: `%LOCALAPPDATA%\0ad\logs\`; Linux: `~/.config/0ad/logs/`; macOS: `~/Library/Application Support/0ad/logs/`).

---

## Source code

The source code is **not public yet**. If the community response is positive, I plan to publish the full source here so others can contribute.

## Feedback

All feedback is welcome: gameplay, balance, bugs, and anything that feels off.

- Forum thread: *https://wildfiregames.com/forum/topic/170405-mod-steel-oil-%E2%80%94-wwii-era-total-conversion-no-infantry-armour-warships-aircraft-%E2%80%94-v005-for-0-ad-028/*

## Credits

- [0 A.D.](https://play0ad.com) and the Pyrogenesis engine by Wildfire Games.
- Models, textures and code: made for this mod with Claude (Anthropic), except:
  - Tank, self-propelled artillery, half-track and support vehicle models: "WW2 RTS & SLG Generic Tank Pack" and "Battlefield Vehicle Pack" by Winyunq ([Fab](https://www.fab.com/listings/302a3eca-9297-4cc1-9602-782b70cd6443), [Fab](https://www.fab.com/listings/505ee7d9-19fd-4d1f-b8e7-e5a25f857186)), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — modified (split, rescaled, team colour; flak / bunker guns from the towed anti-tank gun). See `CREDITS.txt`.
  - Ship models (destroyer, battle cruiser, battleship, aircraft carrier, submarine, transport, oil tanker, repair vessel): "WW2 RTS & SLG Naval Fleet Pack" by Winyunq ([Fab](https://www.fab.com/listings/e5c0cbd6-06a5-4b36-b2c8-1e9263c97e15)), [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — modified (turrets split, rescaled, wreck halves, team colour)
  - Aircraft models (all 8 aircraft) and the torpedo / bomb projectiles: "WW2 RTS & SLG Aircraft Pack" by Winyunq, CC BY 4.0 — rescaled, propellers separated, carrier wing fold, crash halves.
  - Headquarters models (3 random variants), factory, steel mill, house, oil refinery, shipyard and airport hangar / tower, and the texture used for the oil rig, gold mine, radar, coastal battery and airport surfaces: "WW2 RTS & SLG Production Buildings Pack" by Winyunq, CC BY 4.0 — rescaled, faction emblem, team colour.
- Thanks to everyone on the Wildfire Games forum for feedback and support.
