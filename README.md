# Lord of Mysteries English Patch (community continuation)

An unofficial English patch for the Chinese PC version of the *Lord of Mysteries* MMO. It turns the game's menus,
quests, dialogue, letters, items and skills into English, using the official names from the English translation of
the novel.

> **Current release:** 2.8.4 · [Download](../../releases/latest) · [Changelog](CHANGELOG.md) · [Report a bug](../../issues)

---

## History and credits

This patch continues the work of **Lani27**, who built and maintained the
[original English patch](https://github.com/Lani27/lord-of-mysteries-english-patch) up to version 2.7.6. A large
game update in late 2026 broke much of it (dialogue, letters and many menus went back to Chinese). Lani27 stepped
away and handed the project over so it could continue. Squid maintains it from 2.8.0 on.

Almost everything here still rests on Lani27's work:
- **Source code:** the original patcher, the mod loader that lets the game load English text at startup, the Lua
  runtime fixes (menus, settings, chat, server schedule, DLSS menu unlock), the Lord of Mysteries Combat Meter (DPS
  meter), and the authoring and build tools.
- **Translations:** about 149,000 Chinese-to-English lines covering quests, items, skills, menus and dialogue, plus
  their glossary of terms.
- **Images:** English versions of pictures with Chinese lettering (rarity badges, dice and match results,
  achievements, HUD labels and more).

Thank you, Lani27.

---

## Key features

- **Dialogue, letters and the review log in English** again after the game moved them to a new system.
- **Novel terminology:** names, places, organizations, Pathways and Sequences follow the official English novel
  (for example Feysac, Machinery Hivemind, Royale, Sealed Artifacts).
- **English pictures:** many labels that the game draws as images show English artwork, swapped in while the game
  runs. No game archives are edited for this.
- **TextFit (optional):** resizes and wraps English text so it fits buttons, cards, tabs and panels, using hand-tuned
  sizes for known problem menus. Off by default; switch it on or off in the installer at any time.
- **Built to survive game updates:** fixes live in their own data files, so they can be re-applied and reviewed after
  each game update instead of being lost.
- **One installer** that installs, updates, repairs and uninstalls, checks for new releases, and only accepts updates
  signed by the maintainer.

See the [Changelog](CHANGELOG.md) for everything that changed in each release.

---

## Install

1. Download **LoTM-English-Patch-Installer.exe** and **lotm-english-patch-&lt;version&gt;.zip** from the
   [latest release](../../releases/latest) and put them in the same folder. (If only the .exe is there, it downloads
   the zip itself.)
2. Close the game. The launcher can stay open.
3. Run the installer. If Windows shows "Windows protected your PC", click **More info → Run anyway**. Fan tools
   aren't code-signed, so Windows shows this for them.
4. Check that the game folder at the top is right (or press **Find automatically** / **Browse…**), choose whether
   **TextFit** is on, and press **Install English patch**.

You don't need Lani27's 2.7.6 patch first. If you have it, this installer takes over that install; don't run the old
2.7.6 patcher afterwards. Works with TapTap, Bilibili and the official launcher.

## Use

The installer window shows the installed version, whether the patch is hooked into the game, and whether all files
are OK.

- **Update:** when a new release is out, the installer offers **Update to &lt;version&gt;**. Close the game first.
- **After a game update:** if the game is back in Chinese, open the installer and press **Repair**.
- **TextFit:** flip the switch on the Home screen; it applies the next time you start the game.
- **Uninstall:** press **Uninstall**. It puts the original game files back.
- **Troubleshooting menu:** `LoTM-English-Patch-Installer.exe --console` opens the text menu.

### Troubleshooting: "doesn't support your copy of the game's startup code"

Nothing was changed and the game still runs in Chinese. Your game's startup code is a version the patch doesn't know
yet, usually right after a big game update.

1. Let the launcher finish any download, close the game, and press Install again.
2. If that doesn't help, run the launcher's **Repair / Verify files**, then run the installer again.
3. Still failing? Report it (see below) with your launcher, the full error text, and the size in bytes of
   `C7\Content\Paks\pakchunk0-Windows.pak` (right-click it, Properties).

---

## Known issues and work in progress

- **Text that still doesn't fit:** TextFit is tuned menu by menu, and new fixes arrive each release. Text can still
  run off the screen in windowed mode.
- **Pictures with Chinese lettering:** some still have no English version, such as the critical-hit popup (drawn by
  the game engine).
- **PvP Victory/Defeat badges** can switch back to Chinese after changing tabs.
- **Server announcements** aren't translated yet.
- **After a big game update**, new or changed text appears in Chinese until it's reviewed and released.
- **Performance:** the patch works live while you play, so expect a little slowdown when menus open or a lot of text
  appears. Our tests showed no measurable DPS loss, but every PC is different.

---

## Report a bug

Reports are the fastest way to get things fixed. Open an issue on the [Issues](../../issues) tab and include:

1. **A screenshot** of the problem (untranslated text, text running out of a button, overlapping words, cut-off
   sentences, a wrong name).
2. **Where it is:** the menu or screen name and how you got there (for example "Club > Arcane Offering").
3. **Your patch version** (shown in the installer) and **your launcher** (TapTap, Bilibili or official).
4. For a wrong translation or name, the **English you'd expect**, if you know it.

Several problems in one report are fine, one screenshot each. For installer errors, also copy the text from the
installer's **Details** section.

---

## Disclaimer

This is an unofficial fan project, not affiliated with the game's developer or publisher. It changes game files in
the same way the 2.7.6 patch did, and it may slow the game down. Use it at your own risk.
