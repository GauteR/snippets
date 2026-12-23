# Snippets

Ready-made macros for your class in **World of Warcraft: Forever**. Open the browser, pick a macro, and click **Create Macro** to add it to your macro list.

## What it does

- Shows a list of macro templates for the class you are playing. Other classes' macros stay hidden.
- Lets you switch between **PvE** and **PvP** macros. General macros show up in both.
- Fills in race-specific lines for you. A Dwarf gets Stoneform, a Gnome gets Escape Artist, and so on.
- Shows a preview you can edit before you create the macro. Hover a row in the list to read a short description.
- Leaves out off-GCD spells you have not learned yet, and adds `#showtooltip` so the action button shows the right icon.
- Can keep a macro up to date for you (**Maintain**): when you log in or learn a new spell, the macro is rebuilt from its template.

## Install

1. Copy the `snippets` folder into `World of Warcraft\_forever_\Interface\AddOns\`.
2. Restart the game, or log out and back in. Use `/reload` if you are only updating.
3. Turn on **Snippets** in the AddOns list on the character screen if it is off.

There are no other addons to install.

## Using it

| Command | What it does |
| --- | --- |
| `/snippets` | Opens or closes the Snippets window. |

You can also open it from **Options → AddOns → Snippets**. That page shows the addon version, a short help text and an **Open Snippets** button.

In the window:

1. Pick **PvE** or **PvP**.
2. Click a macro in the list. The **Preview** shows the macro as it will be created for your race.
3. Change the preview text if you like.
4. Tick **Maintain** if you want the addon to keep this macro in sync with its template. This only works while the preview is unchanged. A maintained macro is rewritten on login and when your spells change, so do not edit it by hand.
5. Click **Create Macro**. The Blizzard macro window opens with your new macro selected.

Good to know:

- You cannot create macros in combat. Maintained macros that need an update wait until combat ends.
- If a macro with the same name already exists, the new one gets a number (`Charge`, `Charge 2`, ...).
- Macro names can be 16 characters long; longer names are cut. Macro text can be 255 characters (line breaks count); a longer macro is not created.
- Close the window with the X button or Escape.

## Settings

Change these in `snippets/Config.lua`, then `/reload`.

| Setting | Default | What it does |
| --- | --- | --- |
| `ENABLED` | `true` | Set to `false` to turn off the window and the slash command. |
| `MAINTAIN_ENABLED` | `true` | Set to `false` to grey out **Maintain** and stop re-syncing macros. |
| `PER_CHARACTER` | `true` | `true` creates character macros; `false` creates general (account) macros. |
| `DEFAULT_FILTER` | `"pve"` | The filter the window starts with: `"pve"` or `"pvp"`. |
| `SLASH_COMMAND` | `"/snippets"` | The chat command that opens the window. |
| `MAX_BODY_LENGTH` | `255` | Longest macro text the game allows. |
| `MAX_NAME_LENGTH` | `16` | Longest macro name the game allows. |
| `VERSION` | `"1.2.0"` | Version shown on the Options page before the addon is packaged. |

The list of maintained macros is saved per character (`SnippetsDB`). If a maintained macro is deleted, it drops off the list.

## Adding your own macros

Templates live in one Lua file per class under `snippets/Data/`. A template looks like this:

```lua
Snippets.DB:Register("MAGE", {
  id = "mage_frostbolt",
  name = "Frostbolt",
  icon = "Spell_Frost_FrostBolt02",
  body = "/cast Frostbolt",
  note = "Example template",
})
```

| Field | Required | What it is |
| --- | --- | --- |
| `id` | yes | Unique name within the class file. |
| `name` | recommended | The macro name in the list and in your macro window. |
| `icon` | no | Icon name, kept with the template. Created macros always get the question-mark icon so the button follows `#showtooltip`. |
| `body` | yes | The macro text. Use `[[ ... ]]` or `\n` for several lines. |
| `category` | no | `general` (default, shown in both lists), `pve` or `pvp`. |
| `note` | no | Description shown when you hover the row. |

To add a line only for some races, use `{IF:...}`:

```lua
body = [[
/cast Charge
{IF:DWARF=/cast Stoneform|GNOME=/cast Escape Artist|ORC=/cast Blood Fury}
]]
```

On a Dwarf this becomes `/cast Charge` plus `/cast Stoneform`. If your race is not listed, the whole `{IF:...}` block is removed. Race names follow the game's internal names (`Scourge` is Undead). See [`docs/GLOSSARY.md`](docs/GLOSSARY.md) for the terms and [`docs/MACROS.md`](docs/MACROS.md) for the macros that ship.

## Development

Run the tests from the repo root (needs `lua` on your PATH):

```bash
for f in tests/test_*.lua; do lua "$f"; done
```

That runs `tests/test_snippet_db.lua`, `tests/test_release_meta.lua` and `tests/test_changelog_meta.lua`.

Copy the addon into your local Forever install, then `/reload` in game:

```powershell
.\scripts\publish-local.ps1
```

```bash
./scripts/publish-local.sh
```

The script finds common Forever paths. Override it with `-Destination` / `--destination`, the `SNIPPETS_FOREVER_ADDONS` environment variable, or `scripts/forever-addons.path`.

The version comes from `@project-version@` in the TOC when packaged, and from `Config.VERSION` before that. Releases: see [`docs/RELEASE.md`](docs/RELEASE.md).

| Doc | Contents |
| --- | --- |
| [`docs/INSTALL.md`](docs/INSTALL.md) | Short install guide |
| [`docs/DEVELOPMENT.md`](docs/DEVELOPMENT.md) | Project layout, editor setup, QA checklist |
| [`docs/RELEASE.md`](docs/RELEASE.md) | Packaging and releasing |
| [`docs/MACROS.md`](docs/MACROS.md) | The Forever macros that ship, by class |
| [`docs/forever-offgcd-research.md`](docs/forever-offgcd-research.md) | Off-GCD research for Forever |
| [`docs/GLOSSARY.md`](docs/GLOSSARY.md) | Terms used in this addon |
| [`docs/CURSEFORGE.md`](docs/CURSEFORGE.md) | CurseForge / Wago description |
| [`CHANGELOG.md`](CHANGELOG.md) | Changes per version |

## License

[MIT](LICENSE) © 2026 GauteR
