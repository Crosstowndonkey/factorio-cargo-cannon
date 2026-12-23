# Cargo Cannon

A Factorio 2.1 / Space Age mod: fire capsules of cargo between surfaces.

- **Orbit shots:** from a planet to a space platform stopped above it, back down, or between two platforms at the
  same place. 1 capsule, 50 MJ, ~5 seconds in the air.
- **Interplanetary shots** (after the *Interplanetary cargo* research): from a planet to a receiver on another
  planet. 3 capsules, 1 GJ, ~90 seconds in the air.
- **One stack of one item per shot.** Slot 1 of the cannon takes capsules, slot 2 the cargo. By default it waits
  for a full stack.
- **Crashes:** a capsule that lands on a full receiver, or where there's no receiver, explodes like a grenade and
  its cargo is lost. A capsule aimed at a platform that has left orbit misses.
- **Circuits:** the game's own **Enable if** condition in the Circuit connection panel decides when it fires (it also
  stops robots loading it while false), and you can pick the target by signal (each receiver has a channel number).
  The cannon sends **Receiver space** (empty stacks in its target, minus capsules already on their way), **Cannon
  charge** (%) and its contents to its circuit network - fire only while Receiver space > 0 and nothing will crash.
  Its two signals go on the wire you connected, or red if both are. With several cannons on one wire, other machines
  see their signals added up, but a condition on either signal reads that cannon's own value. In the cannon's panel
  both signals are tiles showing their value: hover one and press **Q** to pick the signal up, then click a condition's
  signal slot to put it there (as with signals in the game's own panels).
- **Logistics:** inserters load and empty both buildings; the cannon is a requester chest and the receiver a
  passive provider for robots. (Space platforms have no robots - use inserters there.)

All numbers are mod settings. The art is Factorio's own (the artillery turret and cargo landing pad, tinted).

**Optional Space Exploration art:** if Earendel's graphics mods
[space-exploration-graphics](https://mods.factorio.com/mod/space-exploration-graphics) and
[space-exploration-graphics-5](https://mods.factorio.com/mod/space-exploration-graphics-5) are installed, the cannon,
receiver, capsules and icons use his delivery cannon art instead (with his kind permission). This mod only refers to
those files; none of them are copied into it. A startup setting turns it off. (Those two mods are graphics only and
work alongside Space Age; Space Exploration itself doesn't.)

Inspired by the delivery cannon in Earendel's [Space Exploration](https://mods.factorio.com/mod/space-exploration).
This is an independent mod for Space Age, written from scratch - not a port of Space Exploration and not affiliated
with it.

## Development

- `tools/run_tests.sh [suite ...]` runs the tests on a headless game in a throwaway folder (never ~/.factorio):
  - `main` (tests/dc-tests/main.lua, 25 checks): shots, crashes, robots, inserters, readouts, research;
  - `circuit` (57): every comparator, a second signal, red + green, item signals, Anything / Everything / Each, switching on and off,
    targets by signal, shared wires, what other machines see;
  - `situations` (44): platforms leaving or travelling, quality, spoilage, armour equipment, power, cannons and
    receivers destroyed mid-flight, a deleted planet, copy / paste, blueprints, the GUI (incl. the signal tiles and Q);
  - `edge` (26): rewiring, robot quality upgrades with a capsule in the air, destroyed and rebuilt buildings, no power,
    cargo and signals from removed mods, helpers destroyed behind the mod's back;
  - `qa` (25): the 0.2.2, 0.2.3 and 0.2.4 QA passes - quality capsules, a deleted platform whose surface index is reused, cloned
    buildings, channels, receivers in blueprints and copy / paste, buildings placed without an event, the panel's controls, a panel left open in a 0.2.2 save,
    cargo that spoils away in flight, a force merged mid-flight, blueprints pasted over standing buildings, broken tags;
  - `saveload` (tests/dc-saveload, 8): saved with capsules in the air on a headless server, loaded, and landed;
  - `upgrade` (8): the same, but saved by the last released version (from git) and loaded with this one.
- `tools/run_screens.sh` opens a real game window for about a minute (throwaway save) and saves screenshots of what
  headless tests can't see: the panels beside the game's windows, firing, a capsule falling, a crash. It also has the
  game translate every message and status line. Needs no input: the panel's controls are driven through the mod's own
  handlers (`remote.call("cargo-cannon", "test_gui_event", event, {player_index, element})`).
- `tools/run_live.sh` opens the live test bench, for testing by hand.
- `tools/package.sh` builds the zip for the mod portal into dist/.

MIT licence.

Questions, bug reports or ideas: come and chat on the [Donkeywork Games Discord](https://discord.gg/AabyFdsP5p) (#mod-bugs for bugs).
