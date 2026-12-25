<p align="center">
  <img src="https://raw.githubusercontent.com/Antrakt92/DungeonPro/main/Media/Branding/Logo.png" alt="Dungeon Pro logo" width="112" height="112">
</p>

<h1 align="center">Dungeon Pro</h1>

<p align="center">
  Dungeon quest preparation and navigation for WoW Forever.
</p>

<p align="center">
  <a href="https://github.com/Antrakt92/DungeonPro/releases"><strong>Download the Forever beta</strong></a>
  · <a href="https://www.curseforge.com/wow/addons/dungeon-pro"><strong>CurseForge</strong></a>
  · <a href="https://github.com/Antrakt92/DungeonPro/issues"><strong>Report a problem</strong></a>
</p>

<p align="center">
  <a href="https://github.com/Antrakt92/DungeonPro/releases"><img src="https://img.shields.io/github/v/release/Antrakt92/DungeonPro?include_prereleases&amp;label=beta&amp;color=22c55e" alt="Latest beta release"></a>
  <img src="https://img.shields.io/badge/WoW-Forever%20beta-3b82f6" alt="WoW: Forever beta">
  <img src="https://img.shields.io/badge/TomTom-optional-64748b" alt="TomTom: optional">
</p>

Get your dungeon quests sorted before the run. Browse quests for your character,
follow their prerequisites and find the next pickup or turn-in.

**For WoW Forever. Early beta. TomTom is optional.**

<p align="center">
  <a href="#plan-your-next-dungeon">Features</a>
  · <a href="#installation">Install</a>
  · <a href="#commands">Commands</a>
  · <a href="#languages">Languages</a>
  · <a href="#still-in-beta">Beta status</a>
  · <a href="#help--links">Help</a>
</p>

*Screenshots below show an earlier beta.*

![Earlier dungeon browser with character quest filtering](https://raw.githubusercontent.com/Antrakt92/DungeonPro/main/screenshots/dungeon-browser.png)

## Plan your next dungeon

- **Browse by dungeon.** Filter by level and switch between **Mine** and
  **All quests** to see quests for your character or all listed quests.
- **Follow the chain.** Expand prerequisite quests and related story steps,
  check your progress and see what to do next.
- **Find the pickup.** Check quest givers, objects and starter items, with
  alternative locations where known.
- **Check objectives and rewards.** See quest goals, items you need or receive,
  carried counts and reward choices. Some details depend on what the game
  client can provide.
- **Get directions.** Open known quest locations on the map or follow the
  built-in arrow, with optional TomTom support. Dungeon entrances have their
  own button; missing entrance locations are marked.

Search by dungeon, quest name, known NPC or place. You can also enter a quest ID
to find dungeons that list it.

Search also finds NPCs and places in recorded prerequisite and story
steps, marked as **Related step**. Use **View quest** to inspect the matching step.
Recorded enemy objectives are also searchable and labelled **Quest objective**.
These matches identify the quest; directions remain tied to its known sources.

Select a quest in the chain to read its details in one place. Objectives, useful
items, rewards and known pickup or turn-in sources appear before available quest
text. Compact pickup (!) and turn-in (?) buttons sit at the right of the faction
information; their tooltips identify the contact and known location. Location
choices remain available where recorded. Starter-item acquisition sources appear
beside the item, before rewards. Missing information stays marked.

Use the small arrow beside the dungeon list to collapse it and give long quest
chains more room; use the arrow again to restore the list.

Selecting a dungeon shows its illustration on the right. Choose a quest or
chain step in the middle list to open its details; the right pane does not repeat
the quest list. Progress and preparation information remain with the middle list.
Unverified conditions stay marked.

Interior dungeon maps are not currently available. Quest-location and
dungeon-entrance directions remain separate navigation actions.

<details>
<summary>Quest chains, objectives and rewards in game</summary>

![Expanded Deadmines quest chain with quest-giver location, objectives and rewards](https://raw.githubusercontent.com/Antrakt92/DungeonPro/main/screenshots/quest-chain.png)

</details>

## Installation

Download the packaged beta ZIP from [GitHub Releases](https://github.com/Antrakt92/DungeonPro/releases)
or install through [CurseForge](https://www.curseforge.com/wow/addons/dungeon-pro).
Extract the `DungeonPro` folder into your Forever client's `Interface/AddOns`
folder. Use the addon archive under **Assets**, rather than the automatic
source-code ZIP.

1. Restart WoW or reload the interface and enable **Dungeon Pro**.
2. Click the minimap button or type `/DP`.
3. Pick a dungeon and select a quest to see its chain and known locations.

TomTom is optional; the addon includes its own direction arrow.

The CurseForge app installs [Antrakt Fonts](https://www.curseforge.com/wow/addons/antrakt-fonts)
with this version. For manual installs, add its **Forever** build separately if
you want the extra font choices. Dungeon Pro includes its own default font and
works without the collection.

## Commands

| Command | Action |
|---|---|
| `/DP` or `/DungeonPro` | Open or close the planner. |
| `/DP clear` | Stop the current guide and remove its waypoint. |
| `/DP minimap` | Hide or show the minimap button. |
| `/DP minimap reset` | Show the button at its default position. |
| `/rl` | Reload the interface, like `/reload`. |
| `/dprep` or `/dungeonprep` | Legacy aliases for opening or closing the planner. |

Drag the minimap button to reposition it. If the button is hidden, use
`/DP minimap` to show it again; use `/DP minimap reset` to restore its position.

## Languages

Hover the globe to open the language menu, move over a language to preview it,
then click to keep it. Leave the menu without clicking to return to your saved
choice. **Auto** follows your game language.

English, Russian, German, French, Spanish, Italian, Portuguese, Korean,
Simplified Chinese and Traditional Chinese are supported. British English and
Latin American Spanish use the English and Spanish translations.

Dungeon, quest, NPC and place names use reviewed translations where available.
Missing translations fall back to original names. Item names, map and floor
names, and quest text supplied by the game stay in your client's language.

Click **Aa** beside the language menu to choose a typeface. **Antrakt UI Sans** uses
the built-in Antrakt UI Sans, also used by StatsPro and Do You Need It?, with
combined Latin, Cyrillic, Chinese, Japanese and Korean character coverage.
The extra choices come from an enabled Antrakt Fonts installation, compatible
game fonts and available shared-media fonts. Only faces
whose declared coverage supports both your selected interface language and your
game language appear and successfully load in the client. Browse the three-column
list with its scrollbar or mouse wheel. Hover a face to preview it across the
planner; move away to restore your saved choice, or click to keep it. Escape,
clicking outside the list and closing the planner cancel a temporary preview.
The list labels keep the readable default face while you preview.
With a version of Antrakt Fonts that supports comparison, **Shift-click Aa**
to search shared fonts and compare samples. Apply a choice to use it in
Dungeon Pro, or close the comparison to keep your current font.
Font selection is available outside combat; the button explains the restriction
if you try to open it during combat.

Click a star to add or remove a favorite. Favorites appear first and are saved
separately from the selected font. The **i** or **!** control explains the
collection's state; click it to copy the official download link.

Your choice is saved for Dungeon Pro. If a language change or an unavailable
collection prevents its use, the addon keeps the preference and uses a readable
fallback. Select **Antrakt UI Sans** to clear the custom choice. Character coverage
varies by font; it does not guarantee every Unicode character.

## Still in beta

The browser lists classic dungeons and new Forever locations, with separate
entries for Scarlet Monastery's four wings. Quest coverage is incomplete: some pickup locations,
requirements and other details are still missing. The addon marks those gaps,
and a listed quest does not guarantee that your character can accept it.

Scarlet wing assignments marked **Classic** use the original Classic quest
layout as a starting point for Forever. Some quests span several wings; faction
and class filters still apply. Unassigned quests remain in the monastery quest
index. The four wing cards share the monastery illustration.

Profession labels describe recorded quest requirements. Skill ranks,
specializations and character eligibility may still be unverified.

I'm still adding and checking quest data, fixing bugs and refining the interface.
If a quest is missing, a location looks wrong or a control is confusing, please
let me know through [GitHub Issues](https://github.com/Antrakt92/DungeonPro/issues).

A few things to keep in mind:

- Dungeon level ranges are recommendations. Your level, class or faction may
  rule a quest out, but meeting those checks alone does not confirm availability.
- Related story steps are not always required prerequisites. Dungeon card counts
  cover the main listed quests, not every step in an expanded chain.
- Quest descriptions are saved when you open their offers. Full descriptions
  for unseen quests are not bundled. Unknown item quantities stay unknown.
- The arrow points towards a location; it does not plan a route around terrain.
  A recorded position may depend on movement or quest phase. Navigation does not
  accept quests for you.
- Some newer dungeons still lack artwork. Translations and layout are also
  being refined during the beta.

## Help & links

When reporting a problem, include the dungeon, quest name or ID, addon version
and interface language. A screenshot helps with display or location problems.
Please leave account details and character settings files out of reports.

[Report a problem](https://github.com/Antrakt92/DungeonPro/issues)
· [Changelog](CHANGELOG.md)
· [Development guide](DEVELOPMENT.md)

The development guide covers source data, local checks and development packages.
Players only need the release ZIP.

## License and credits

You may modify and share my original work under the [Antrakt Attribution and CurseForge Rewards License 1.4](https://github.com/Antrakt92/DungeonPro/blob/main/LICENSE) without asking first. Substantial reuse requires credit, a link to [Dungeon Pro](https://www.curseforge.com/wow/addons/dungeon-pro) and a positive share of the derivative project's CurseForge Reward Points if it earns them. You choose the percentage; there is no fixed minimum. See the full license for exceptions and third-party terms.

Antrakt UI Sans retains its SIL Open Font License, with the original Droid portions
retaining their Apache License 2.0 terms and notices. Unicode data retains its separate
notice. See [font credits](Media/Fonts/NOTICE.txt), [icon credits](Media/Icons/NOTICE.txt)
and [Unicode attribution](Database/SearchCaseFold.lua). Game assets belong to Blizzard.

## More by Antrakt

| Addon | What it does |
|---|---|
| [StatsPro](https://github.com/Antrakt92/StatsPro) | Character stats and gear HUD for Retail and Forever beta. |
| [ApplicantScout](https://github.com/Antrakt92/ApplicantScout-Addon) | Warcraft Logs and RaiderIO for applicants and groups; Windows companion required. |
| [Do You Need It?](https://github.com/Antrakt92/Do-You-Need-It-) | Group loot comparisons, history and optional whispers for Retail and Forever beta. |

[Optional support on Ko-fi](https://ko-fi.com/antrakt92)
· [Other mods on Nexus Mods](https://www.nexusmods.com/profile/Antrakt92)
