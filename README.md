# Steel & Oil

**A work-in-progress World War II era total conversion for [0 A.D.](https://play0ad.com) 0.28 "Boiorix".**

No infantry: every unit is a vehicle, a warship or an aircraft. The economy runs on supply convoys and oil, and everything that moves burns fuel.

Steel & Oil is made by one person together with Claude (an AI assistant). Claude does most of the art and design work, so the visuals are still simple. The focus so far has been on gameplay. The game is already playable from start to finish against the AI.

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

- Ships and vehicles sometimes slide sideways or jostle each other.
- Aircraft at an Airfield sometimes wait or circle for a while before landing.
- The AI often cancels its amphibious landings, and AI-vs-AI games can drag on.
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
- Models, textures and code: made for this mod with Claude (Anthropic).
- Thanks to everyone on the Wildfire Games forum for feedback and support.
