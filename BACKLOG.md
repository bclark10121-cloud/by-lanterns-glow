# By Lantern's Glow: backlog

Updated 2026-12-11 with v0.21.1. BC decides the order.

## Done

- v0.21.1 (2026-12-11), two fixes (asked for by BC), found by Pixel Hollow's v0.20.0 review: a pin on a treasure from the new areas stays after a restart, and hints for treasures behind the bridge name the bridge in the Moonlit Orchard and Chapel Cove too (`pastBridge()`, from Pixel Hollow).
  - Judgment calls: Lantern Fen and Stargazer Ridge finds now show two hint lines before the bridge is built (the Lantern line, then the bridge line). The new pin check covers quit and Continue. Picking a slot and deleting a slot use the same check but have no test of their own yet. `t35_standards` now expects the version from the game and Full screen On (kit 1.17 and later).

- v0.21.0 (2026-12-08), Bigger peaks and canyon (asked for by BC, "Grow snow and canyon", kit 1.29.0):
  - Snowy Peaks grows into its new space. Frostlight Pass climbs switchbacks to a lamp-lit mountain lodge, behind a deep snowdrift the Shovel digs away. Aurora Lake is a frozen lake with ice-fishing huts and a lantern cairn on an island. Soft aurora bands fill the sky there at night.
  - Sunny Canyon grows too. The Red Mesas sit up a high ledge that Bram's Rope Ladder climbs, with an old watchtower on the highest mesa. Starfall Oasis has palms around a spring, an adobe ruin and a ring of standing stones.
  - Four new signposts (20 in all), benches and lamp posts in each new area.
  - Four new sets of 6 finds: Lodge Mementos, Aurora Keepsakes, Mesa Relics and Starfall Finds. 204 finds in 37 sets. Four new museum cases on the hall's back wall.
  - Two new Journal pages: Pass and Lake, Mesas and Oasis.

### Judgment calls in v0.21.0 (BC to confirm or change)

1. The two new Journal pages sit after "Orchard and Cove", before Wildlife, not at the very end. Older suites count the last pages from the end.
2. The four new museum cases stand against the hall's back wall. The hall did not grow.
3. The watchtower's mesa is 5 x 5 so the whole tower fits on a phone held sideways.
4. With the Shovel, walking up to the drift shows a short note. A digs it. The drift stays dug.
5. The Rope Ladder ledge reuses the Deep Cave ladder art.
6. Aurora Lake and Starfall Oasis are open on foot. Only Frostlight Pass and the Red Mesas sit behind an upgrade.
7. Key to the Hollow now needs all 37 sets, counted live as in v0.20.0. A player with 33 sees it as not earned until the four new sets are in.
8. Tester tools gained "Snowdrift dug" and "Rope Ladder (Bram)" switches and four teleports.
9. No Christmas decorations in the new areas yet.

- v0.20.0 (2026-12-08), A world four times the size (asked for by BC, Release B of the improvement plan, kit 1.29.0):
  - The grid grows from 120 x 140 to 240 x 240. The overworld is 240 x 120, four times the old 120 x 60. Every old region keeps its content tile for tile. Old saves and `WV1:` codes move with it.
  - Four new areas: Lantern Fen (needs the Lantern), Stargazer Ridge with its lookout tower, Moonlit Orchard over a sandy causeway and Chapel Cove with its ruined chapel. A second boat sails from the East Dock to Chapel Cove.
  - Five new signposts (16 in all), 10 benches that face a view, lamp posts at path crossings, drifting wisps in the Fen.
  - Four new sets of 6 finds: Fen Keepsakes, Star Charts, Orchard Keepsakes and Chapel Relics. 180 finds in 33 sets.
  - Housekeeping: version codes in step (8), `tools/build.sh` refuses a mismatch, full screen on the first press from the kit.

### Judgment calls in v0.20.0 (BC to confirm or change)

1. Four small find sets came with the new land, so it has something to find. The plan had new finds in Release C.
2. Snowy Peaks and Sunny Canyon had room to grow, but the new space was plain cliff and mesa until v0.21.0.
3. The East Dock sits on Amber Beach's east sand spit, about 19 tiles from Captain Wren's dock.
4. Key to the Hollow now needs all 33 sets. The museum counts it live, so a player who had all 29 old sets sees it as not earned again until the four new sets are in.
5. The Wanderer stamp still means the four old lands.
6. The Deep Cave suite `t21_deep` fails at Bram's step on both v0.19.1 and v0.20.0. It is an old suite problem, not new.
7. Found by the fresh review and fixed before release: the causeway first started on the west Shore, so the Orchard, Cove and East Dock boat got round the bridge. It now starts on Amber Beach, behind the bridge.
8. A backup code made in v0.20.0 lands in the wrong place in Pixel Hollow until Pixel Hollow gets the same world growth. Codes from Pixel Hollow work here.
9. `t35_standards` crashes in its controller part on BC's PC on v0.19.1 and v0.20.0 alike. Every check before that part passes. A suite or PC problem, to look at later.

- v0.19.1 (2026-11-18): start screen title (G5.21 Title, asked for by BC). The name sits in the dead center, above the buttons, in Marcellus (SIL Open Font License 1.1), on the start screen, the game page and the Game Shelf card. Kit 1.15.0.

- v0.19.0 (2026-11-18), Release 8 and the title track (kit 1.14.0): Back at the top left of every full-screen card through the kit `BC.header` (asked for by BC, G5.30). The fit check passes at 12 sizes upright and sideways (G6.18). The start screen plays "Morning" (asked for by BC, G5.21).

### Judgment calls in v0.19.0 (confirmed by BC 2026-11-19)

1. Your character keeps Done (not Back) at the top left: it confirms the look.
2. The Journal's "< Back" page button became "< Prev", so it is not mistaken for the panel's Back.
3. The title track is inlined in the page as base64, so the page and the APK stay one file. The page grew from about 0.45 MB to about 2.8 MB.
4. A browser that cannot decode Ogg Vorbis keeps the game's own tune on the start screen.
5. Photo mode's Done bar stays at the bottom: it is a bar over the picture, not a panel.

- v0.18.0 (Release 7, kit 1.13.0): Records with the 18 stamps and 7 stats, Change controls for keys and buttons, Run with Hold or Toggle, old-save checks, the error log in Copy bug report and sound through the kit mixer.
- v0.1 to v0.14.8 as Helena Hollow, the 2D game with a pixel view and an angled view: six regions, 148 finds in 28 sets, museum, cabin, garden, fishing, bugs, neighbors, festivals, cooking, the merchant, photo mode, the Christmas theme.
- v0.15.0 (2026-11-15): split out as By Lantern's Glow, its own public repo and game page. The angled view only. Its own Android package and save. View opens the Menu like the Menu button.
- v0.16.0 (2026-11-15): the standards catch-up, with no new content. Its own app icon. Five save slots with Delete. One Menu button that opens a row at the top. The shared Settings menu: Music and Sound in five levels, Frame rate, Rumble, Text size, Reduce motion, Reset settings. A title card with Continue, Play, the controls and the version. How to play. Pause on focus loss and a lost controller. Hints follow the device in use. Tester tools behind the code in test builds. The source moved to the private repo `game-studio`. The page repo holds only the page and builds.
- v0.17.1 (2026-11-17): BC found the three lantern start screens too alike. By Lantern's Glow gets Dawn Peaks: mountains at dawn above a sea of clouds, a wildflower meadow and a lantern on a trail signpost. Pixel Hollow keeps Lantern Hill.
- v0.17.0 (2026-11-17): the lantern release. Lantern Lights, 8 night finds that show only inside the lantern light (156 treasures, 29 sets). The storybook talk box: parchment, the speaker on a red ribbon, text that writes itself out, pages and voice blips with a Settings switch. The Lantern Hill title card, a painted night scene drawn in code.
- After v0.16.0 (2026-11-15, no new build): every older test suite updated to the new title card, Menu row, Settings rows, slot save keys and second press. `tests/gate.sh` keeps each suite's full output.

## Now

1. Playtest sweep results (BC, 2026-11-19, 8:59 PM):
   - Good: plays on his phone with sound, Xbox controller in every menu, lantern finds after dark, upright fits. The real device check is done.
   - All judgment calls from v0.19.0 confirmed.
2. Open items in `STANDARDS_OVERRIDES.md`: Patch.gg music (G8.1).

## Asked for by BC, not built yet

1. Suno music, optional (BC, 2026-11-16, waits on G8.7). Music is made in code on purpose. A Suno set is one way to close the G8.1 open item, only if BC wants a fuller sound.

## Ideas to choose from (BC picks by number)

1. A short what's-new card the first time a player opens a new version.
2. A seventh region with new find sets, toward the goal of 300 finds and 10 regions.
3. Music per region from Suno or Patch.gg (closes G8.1).
4. Xbox controller rumble in the Android app (closes G5.11).

## Improvement plan (proposed 2026-12-08, BC picks)

Written after a look at all three Hollow games. By Lantern's Glow and Pixel Hollow share almost the same game file (same 120 x 140 map, same 156 or 148 finds, only the view and names differ). Keeper of the Hollow grew from this game and added a lot since. Items marked **Shared** get built here first and then ported to Pixel Hollow, because the two files are so close. Nothing here is approved yet.

### The feel to keep

- Night and lantern light are the heart of this game. Pixel Hollow is the bright daytime one. Keeper is the 3D one.
- The angled view, the Dawn Peaks start screen, the storybook talk box and the music made in code.
- The five pillars: no combat, no limits, no way to lose, finding things is the reward, upgrades open doors.

### Release A: housekeeping (small, do first, items 1 to 3 done in v0.20.0)

1. Pull kit 1.17.0: full screen by default and G6.20 (already staged).
2. Fix the version code mismatch: `VERSION_CODE=5` in `game/index.html` but `versionCode 7` in `android/app/build.gradle`. Add the missing check to `tools/build.sh`, which CLAUDE.md says refuses a mismatch but does not.
3. Bring `HANDOFF.md` up to date (it still says v0.19.0, kit 1.9.0 and the Lantern Hill card). Take the done Release 8 open item off this list.
4. The what's-new card (idea 1). **Shared.**

### Release B: a world four times the size (Shared)

The overworld is 120 x 60 tiles today. The caves, rooms, Snowy Peaks and Sunny Canyon sit below it in the same 120 x 140 grid, so the overworld cannot grow in place.

1. Grow the grid and move every region but the overworld into new rows. Home Meadows becomes 240 x 120 tiles (4 times the area). Snowy Peaks and Sunny Canyon each grow to 120 x 76 (4 times).
2. The seeded meadow loop (x under 60, y under 60) stays untouched at the same spot. New land goes east and north of it, after the loop, with new seeds.
3. One save step: a `wv` field (world version, safe default 1). Old saves move the player, pins and placed things in moved regions by their region's offset. Treasure and set ids never change. Backup codes (`WV1:`) keep working.
4. Walk speed stays the same. A bigger world needs more ways around it: more named signposts for fast travel (11 today, about 24 after), more hollow-log tunnels and a second boat.
5. Draw only what is on screen (check `renderIso()` culls by tile). Test on the phone and the Retroid before release. Keeper's lesson: grow once, in one step, after moving the regions first. Keeper grew three times in eight days and each step cost save moves and broken tests.
6. `t27_reach` must pass on the new map: every find reachable.

### Release C: fill the new land (Shared core, own sets)

1. New areas in the new ground. Ideas that fit this game: Lantern Fen (marsh with will-o-wisp lights), the Moonlit Orchard, Stargazer Ridge with a lookout tower, the Sunken Chapel by the sea.
2. New find sets toward the old goal of 300 finds and 10 regions (156 today). About 8 new sets of 6 to 8 finds.
3. Two new neighbors with a want and a gift each.
4. One lit landmark per area, lamps at path crossings and benches that face a view (Keeper's design rules). Keep clutter clear of finds so finds do not sit in bare patches.

### Release D: help finding things (Shared)

1. A one-line hint for every find in the Journal and a pinned hint on the Map (Keeper v0.26.0).
2. The Map zooms and pans, with pins and area names. A 4x world will not fit on one screen.
3. Own feel: the lantern glows warmer near an unfound find (Keeper v0.26.0).

### Release E: nights worth waiting for (own feel)

1. Night kinds on a cycle: clear moon, mist, light rain, fireflies (Keeper v0.25.0). A short note at nightfall says which night it is.
2. Night Wonders: a find set that shows only on its own kind of night.
3. A night wanderer who moves each night and gives one lead, then pins it on the Map (Keeper's Tansy, with an original character for this game).
4. More life after dark: fireflies, moths, frogs and rings on ponds, all made in code.

### Release F: a gentle thread to follow (Shared idea, own story)

1. A light story with a goal, told in the talk box: lantern shards scattered over the Hollow, one per region, each given by a keeper character for a favor or a riddle (Keeper's Waylight, much smaller).
2. Each shard gives a boon you can feel: the lantern reaches further, finds glint nearby, the pet sniffs further, the boots run faster (Keeper v0.34.0). Each shard lights something you can see, such as a lamp on a hilltop.
3. A short opening story on a new game, skippable (Keeper v0.22.0 in a small form).

### Release G: more to do on the way (Shared)

1. Swimming with no breath meter, so the sea and lakes become places to explore (Keeper v0.7).
2. Message bottles on the shore, treasure maps with riddles and secret chests (Keeper v0.7 to v0.17).
3. Neighbors walk a daily route instead of standing still (Keeper v0.9).
4. A song per area (closes part of G8.1 if made from tracks, or stays in code).

### Release H: own feel extras

1. Height in the angled view: cliffs and ledges with ladders, so the angled view earns its place (Keeper v0.4 and v0.17, made flat-friendly).
2. More Lantern Lights sets in the new areas.
3. Rumble on the Xbox controller in the Android app (idea 4, G5.11).

## Unfinished standards items (2026-11-15)

From the Open items in `STANDARDS_OVERRIDES.md`, plus what has not been tried on a real device. Each line comes off when it is done. BC picks when.

- G8.1: music and sounds are made in code, not tracks from Patch.gg.
- G5.11: Rumble on an Xbox controller in the Android app. The browser uses the browser's gamepad rumble. The Android app vibrates the phone only.
- Real device check: the Retroid and an Xbox controller. BC played v0.16.0 on a phone and in a browser with sound on 2026-11-17 and found it looks and plays great.

## Later

1. Nothing yet.

## Not planned (they break the pillars)

1. Swords, shields, enemies and bosses.
2. Hearts, damage, healing items and a hard mode.
3. Timed challenges that hold back a reward.
4. Leaderboards and opponents.
5. Copying characters, names, art, music or maps from any other game.
6. Google Play (BC, 2026-11-15, 10:07 PM: there is no Google Play store).

## Decisions from BC

- 2026-11-17: the next release is Lantern finds after dark, the Storybook talk box and the Lantern Hill title card. The studio feature pause is lifted for this game only. Release 5 goes on for the others.
- 2026-11-17: start screens should match across all games. Discuss after v0.17.0 ships.

- 2026-11-15: the pixel game becomes Pixel Hollow and the angled game becomes By Lantern's Glow, each in one public repo under the shared standards. Both start fresh with new Android packages. Old Helena Hollow installs stay as they are.
- 2026-11-15: both start at v0.15.0, after Helena Hollow v0.14.8.
- 2026-11-15: three test levels: a quick check every build, a release check every release, the full gate every 5th release and before production.
- 2026-11-15 (later): the every 5th release full gate is withdrawn. The full gate runs only before an Android production release or when BC asks (G7.9).
- 2026-11-15: override row 1 agreed: the game plays upright and sideways (G6.1, `DECISIONS.md` item 12).
- 2026-11-15, 10:07 PM: no Google Play store and no end-to-end testing in this project. Update the older test suites to the new title card (done the same night).
- 2026-11-15, 9:14 PM: BC said yes to the Release 4 order. By Lantern's Glow goes first and its HTML pieces join the shared kit (1.9.0), so Pixel Hollow can reuse them.

## Judgment calls in v0.17.0 (confirmed by BC 2026-11-19)

1. Lantern Lights follow the old night rule: after 6 museum donations they show by day too, still only inside the lantern light. With Day and night off they show at any time inside the light.
2. The talk box stays where messages already sit, growing up from 40 percent down the screen so it never covers the keeper. Keeper of the Hollow puts its box low on the screen.
3. The title card drops the app icon. The painted lantern on the hill takes its place. The icon stays on the phone, the tab and the game page.
4. A tap on the world while the talk box is open turns the page and does not start walking.
5. Speakers on the ribbon: every neighbor, Ada and the Merchant. Signs, mail and tips show without a ribbon.

## Judgment calls in v0.18.0 (confirmed by BC 2026-11-19)

1. Records shows the game's own 18 stamps as its achievements, the same as Keeper of the Hollow. Ten Sets and Curator take longer than two hours. They were in the game before G4.10.
2. Change controls replaces the old controller rows in Settings, so keys and buttons live on one page. Old button choices carried over.
3. Menu, View and B cannot be picked, so the Menu and Back always work. Walking stays on the stick and D-pad.
4. Run has a keyboard key now (Shift), so Hold or Toggle works on keys too.
5. Sound is made in code, so there are no files for `loudness.py`. The sound runs through the kit mixer.
6. Backup codes stay the game's own `WV1:` codes (they already meet G5.19).

## Open items from v0.18.0

1. Release 8: Back at the top of every panel and both orientations (G5.30, G6.18). The web kit needs the header first.

