# Lord of Mysteries English Patch (community continuation)

An unofficial English patch for the Chinese PC version of the *Lord of Mysteries* MMO.
It continues the English patch that **Lani27** built and maintained up to version 2.7.6.
Squid maintains it now.

> **Status:** 2.8.0 is in testing. Release files will appear under [Releases](../../releases).

---

## Credits

This patch stands on **Lani27's** work. Their
[original English patch](https://github.com/Lani27/lord-of-mysteries-english-patch)
(2.7.6 and earlier) built almost everything this release still relies on, and Lani27 kindly
handed over the full project so it could continue:

- **Source code:** the original patcher, the mod loader that lets the game load English text at
  startup, the Lua runtime fixes (menu, settings and chat tweaks, the server schedule fix, the DLSS
  menu unlock), the Lord of Mysteries Combat Meter (DPS meter), and the authoring and build tools.
  This release keeps Lani27's runtime code and builds on their design.
- **Translations:** about 149,000 Chinese-to-English translations covering quests, items, skills,
  menus and dialogue, plus their glossary of official terms.
- **Images:** the English versions of images with Chinese lettering. That covers rarity badges, dice
  results, fusion and match results, achievements, HUD labels and more, along with the recipes that
  map each image to its game texture. This release shows Lani27's artwork in game through a
  runtime picture swap instead of editing game archives.

Lani27 stepped away after the late-2026 game update undid much of the patch. This release
picks up from there with their translations included as they were. Thank you, Lani27.

---

## What's new since 2.7.6

### Translations that came back
- **Dialogue, letters and the review log are in English again.** The big game update moved
  dialogue to a new system that the old patch no longer reached. Almost all of those lines were
  still in the dictionary. They just weren't being applied anymore. The new **DialogueText** add-on
  hooks the new dialogue system and also translates:
  - the game's text tables directly, so names, skills, items and menus switch to English at the source;
  - paged letters and notes, line by line;
  - text the game builds from pieces, such as names joined from parts, rich text and labels in brackets;
  - lines where only a number changed, reusing the existing translation;
  - signs and boards in the 3D world.
- **A full check for untranslated text.** We extracted every Chinese line the current game uses,
  about 156,000 strings from text tables plus 207,000 from the game's dialogue and data tables, and
  checked each one against the dictionary. More than 99.8% already had English. The few hundred lines
  without it are being translated and reviewed.
- **Dialogue line breaks.** Long English dialogue lines now break at a space, not in the middle of a word.

### Names and terms match the novel
Character names, places, organizations and items now follow the official English translation of the
web novel wherever one exists, replacing the old patch's spellings. A few examples:

| Chinese | Old patch | Now |
| --- | --- | --- |
| 弗萨克 | Gofsiac / Futhark | Feysac |
| 机械之心 | Mechanical Heart | Machinery Hivemind |
| 盗火人 | Fire Stealer | Prometheus |
| 洛耀 | Luo Yao | Royale |
| 苏勒 (currency) | Soule / Sol | soli |
| 知识皇帝 | Sage | Knowledge Emperor |
| 斗邪恶 (card game) | Fight Evil | Fighting Evil |
| 封印物 | Relics (everywhere) | Sealed Artifacts (Relics only on the main menu button) |

Hundreds of existing lines were updated to use the chosen terms consistently.

### Text that fits
- The new **TextFit** add-on resizes and wraps English text automatically, so it stops spilling out of
  buttons, cards, tabs and panels. It keeps text as large as possible, wraps before it shrinks, keeps
  font sizes consistent within a menu and never squashes letters sideways.
- It also covers event banners, shop cards, books, Pathway Conversion, Fool's Gambit and boxes that look
  scrollable but aren't.
- NOTE: This feature does result in additional latency that may impact DPS. Installation of this is optional  

### Built to survive game updates
Every fix now lives in its own data file instead of being edited into the game by hand. After a game
update, the patch's tools:
- list which lines' Chinese changed, so translations are reviewed, not silently reused;
- carry over lines where only spacing or numbers changed;
- run a health check showing which screens or hooks stopped working;
- replay a set of example translations to catch regressions.

### A new installer
- **One program** installs, updates, repairs and uninstalls the patch.
- **Update check.** It checks this page for new releases and only accepts updates signed by the maintainer.
- **Repair** re-applies the patch after a game update or after the launcher's Repair/Verify.
- **Safety:** it refuses to run while the game is open, checks every byte before changing it, keeps backups
  and recovers if your PC loses power partway through.
- **Upgrades in place.** It takes over an existing 2.7.6 install, so you don't need to uninstall that first.

---

## Install

1. Download **LoTM-English-Patch-Installer.exe** from the latest release.
2. Close the game. The launcher can stay open.
3. Run the installer and choose **1) Install or update**.
   - If Windows shows "Windows protected your PC", click **More info → Run anyway**. Fan tools aren't
     code-signed, so Windows shows this for them.

**After a game update:** run the installer again and choose **2) Repair**. If it says the update changed
the game's startup code, wait for a new patch release.

**Uninstall:** run the installer and choose **4) Uninstall**. If you came from 2.7.6, it may ask you to
run the launcher's Repair/Verify once and then uninstall again.

---

## Known limitations

- Some text is drawn into images. Lani27's English artwork is being brought back through the runtime
  picture swap. Until then, and for images with no English version yet (such as the combat critical-hit
  popup), these images stay in Chinese.
- Server announcements aren't translated yet.
- After a big game update, new or changed text appears in Chinese until it's reviewed and released.
- Player names are left as players typed them.

## Disclaimer

This is an unofficial fan project, not affiliated with the game's developer or publisher. It changes
game files in the same way the 2.7.6 patch did. Use it at your own risk.
