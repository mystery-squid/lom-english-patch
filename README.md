# Lord of Mysteries English Patch (community continuation)

An unofficial English patch for the Chinese PC version of the *Lord of Mysteries* MMO.
It continues the English patch that **Lani27** built and maintained up to version 2.7.6.
Squid maintains it now.

> **Status:** 2.8.3 is the current release (in testing). Get it from [Releases](../../releases).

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

## What's new in 2.8.3

A fixes-only release. You can update from the installer you already have (0.3.1).

### More of the game in English
- **PvP:** Match Data column headers (Result, Score, Kills, Damage, Taken, Healing, Time) and Season Data labels
  (Current, Highest, Matches, Wins, K/D, Streak and more) are in English.
- **Leaderboard:** Rank, All Servers and Friends.
- **Event title pictures:** Historical Hourglass, Savings Rebate and the Covenant screen now show English titles.
- **Fighting Evil** lobby title, and names fixed after player reports: Sauron (not Solomon), Marker Filter, Groselle's Travels.
- **Castle:** the Upgrade Requirements popup says "Met" / "Not met".
- **Shorter, clearer labels:** Go, Solo, Multi and Swap (were Head to, Single Player, Multiplayer, Change one);
  Connections buttons Exchange, Card Pool and History; the Legendary rarity label.
- **Consistent terms:** 躺赢 is always "Easy Win(s)" and 秘偶 is always "Marionettes". Timers read "3m 57s" or
  "7d 23h" instead of "3Minute57Second". More Pathway and Sequence lines match the novel.
- Corrections now also reach labels the old dictionary had already put on screen in English.

### Text that fits (TextFit)
- Hand-tuned sizes for the Castle menus and Information card, Railway Tycoon (menus, Trading Zone, route picker),
  Fun Combat Rank Quest cards, the Fashion Gallery progress line, Savings Rebate, Historical Hourglass, PvP match
  history, the Skills screen, My Builds, One-Click Assist plans, the shop bottom bar and General Store sidebar, the Family
  screen, the in-battle skill bar ("One-Click" / "Assist") and the Exploration header ("World of Order" / "Dark Side City").
- Event pages, Art School, Easy Wins and Ranked Ladder fit themselves automatically.
- The Tingen Chamber of Commerce NPC line wraps instead of running off the screen.

### Performance
- The translation and TextFit add-ons do less work while you play. In a test on a training dummy, damage with the
  patch on was within normal crit variation of the game without it.

---

## What's new in 2.8.2

- **New installer window.** Status at a glance (installed version, whether the game hook works, whether all
  files are OK), a short list of what's new next to the update button, a TextFit on/off switch, and one button to
  install or update. Repair, Uninstall and a Help page (with a link to report bugs) are one click away. It also
  finds the game automatically in the usual TapTap and official-launcher folders. The old text menu is still
  there for troubleshooting (`LoTM-English-Patch-Installer.exe --console`).
- **TextFit now uses fixed rules only**, so it no longer measures and resizes text live, which caused lag.
  New hand-tuned sizes for the Skills, Cult, Exploration, Mysterious World and in-battle skill bar screens,
  and the bottom-right HUD buttons no longer touch. More menus are added each release.
- **Safer updates.** A release can now require a minimum installer version. Older installers stop and point
  you to the new one instead of installing with outdated startup rules. If you're on 2.8.1, download the new
  installer once.

---

## What's new in 2.8.1

### Installer fixes
- **Works with the official launcher and other launcher builds.** Some players got "the game update replaced
  the startup file the patch hooks into" and their game stayed in Chinese. Their launcher keeps a downloaded
  copy of the game's startup code, and the game uses that copy instead of the main game file. The installer
  now finds whichever copy your game actually uses and hooks that one.
- **Clearer error.** If your game's startup code is still a version the patch doesn't know, the installer
  explains what to do (see [below](#if-the-installer-says-it-doesnt-support-your-copy-of-the-games-startup-code)).
- **Full uninstall** now puts the original game files back, including for installs that started with 2.7.6.
- Harmless "skipping" messages are worded calmly, and you don't need Lani's 2.7.6 installed first.

### Translation fixes
- **Pathways and Sequences** checked against the novel: Creeping Hunger is "Hanged Man pathway", Black Emperor
  Pathway (was Justiciar), Demoness pathway (Sequence 7 stays Witch), Marauder Pathway (was Thief), Secrets
  Suppliant, and Sequence names Trickmaster, Psychiatrist, Spirit Guide, Light Suppliant, Secrets Sorcerer,
  Scribe and Telepathist.
- **Names and places:** Seeka (was Xiga), Royale (was Luo Yao), Kenley, Mrs. Smyrin, Klarman, Shaman King,
  Hayley, Siatas, Khoy University and Khoy River.
- **Sealed Artifacts:** Tinder (was Kindling / "the Spark" / Fire Seed), Corpse Cathedral, Mental Terror Candle,
  Murloc Cufflink, Quill of Alzuhod, Angel of Concealment, Staff of the Stars, Die of Probability, Unshadowed
  Crucifix, Antigonus Family Notebook and Mutated Sun Sacred Emblem.
- These names are also fixed in English text the old dictionary already put on screen, and in speaker lines
  such as "Name: text".
- **Split decorative titles** (a big first character plus the rest) are translated now, e.g. the dungeon loot
  heading "Auction & Distribution".
- **Picture titles** drawn as effects (such as the dungeon "Challenge Complete" logo) can be swapped for English art.

### TextFit rebuilt for performance
- TextFit no longer measures and resizes every piece of text while you play. It now applies **fixed sizes and
  line breaks** to a list of known problem labels (431 so far), which is much lighter on the game.
- Only a few screens where the text length really varies still fit automatically: books, login event banners,
  Pathway Conversion and the Sealed Artifact Archive.
- New fixes: the Explore and Sustain War Skills HUD buttons no longer touch, Fool's Gambit portraits aren't
  squashed, and the Relics and Shop screens have hand-tuned sizes.
- **Still in progress:** hand-tuned rules for more problem areas are being added release by release. If text
  still spills out somewhere, please report it with a screenshot (see "Help improve the patch").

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

### Text that fits (optional)
- The new optional **TextFit** add-on resizes and wraps English text automatically, so it stops spilling out of
  buttons, cards, tabs and panels. It keeps text as large as possible, wraps before it shrinks, keeps
  font sizes consistent within a menu and never squashes letters sideways.
- It also covers event banners, shop cards, books, Pathway Conversion, Fool's Gambit and boxes that look
  scrollable but aren't.
- Since 2.8.1, TextFit mostly applies fixed sizes to known problem labels instead of resizing everything live
  (see "What's new in 2.8.1").
- TextFit is **off by default**. It can still slow the game down a little.
  You can switch it on or off at any time with the TextFit switch in the installer window.

### English images
- Many picture labels with Chinese lettering now show Lani27's English artwork, including rarity badges,
  dice results, fusion and match results, achievements and HUD labels. The swap happens in game, so no game
  files are edited for it.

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
- **No need for Lani's 2.7.6.** This installer contains everything. If you already have 2.7.6, it takes over that
  install, so you don't need to uninstall it first. Don't run the old 2.7.6 patcher afterwards.
- **Other launchers.** Some launchers (such as the official one) keep a downloaded copy of the game's startup
  code. Since 2.8.1 the installer finds whichever copy your game actually uses.

---

## Install

1. Download **LoTM-English-Patch-Installer.exe** and **lotm-english-patch-<version>.zip** from the latest
   release and put them in the same folder. (If only the .exe is there, it downloads the zip itself.)
2. Close the game. The launcher can stay open.
3. Run the installer.
   - If Windows shows "Windows protected your PC", click **More info → Run anyway**. Fan tools aren't
     code-signed, so Windows shows this for them.
4. Check that the game folder at the top is right (or press **Find automatically** / **Browse…**), choose whether
   **TextFit** is on, and press **Install English patch**.

**After a game update:** open the installer and press **Repair**.

**Uninstall:** open the installer and press **Uninstall**. It puts the original game files back.
(Installs made by the old 2.7.6 patcher are fully restored once you've run Install with 2.8.1 or later.)

### If the installer says it "doesn't support your copy of the game's startup code"

Nothing was changed and the game still runs in Chinese. This means your game's startup code is a version the
patch doesn't know yet, usually right after a big game update.

1. Let the launcher finish any download, close the game, and press Install again.
2. If that doesn't help, run the launcher's **Repair / Verify files**, then run the installer again.
3. Still failing? Open an issue on the [Issues](../../issues) tab with your launcher (TapTap, Bilibili or
   official), the full error text, and the size in bytes of `C7\Content\Paks\pakchunk0-Windows.pak`
   (right-click it, Properties). A patch update can then add support.

---

## Known limitations

- Some images with Chinese lettering have no English version yet, such as the combat critical-hit popup.
  Those stay in Chinese.
- Server announcements aren't translated yet.
- After a big game update, new or changed text appears in Chinese until it's reviewed and released.
- **Performance.** The patch translates text (and, with TextFit on, resizes it) live while you play, so expect some
  slowdown when menus open or a lot of text appears at once. Our tests showed no measurable DPS loss, but every PC
  is different. Use it at your own risk.

## Help improve the patch

If you find text that's still in Chinese, or text or layout problems that get in the way of playing or
understanding the game, please take screenshots and post them in the [Issues](../../issues) tab of this page. Examples include text overflowing a
button, overlapping words or cut-off sentences. Note which screen or menu each one is from. Collecting
several in one report helps the most, and it's the best way for issues to get found and fixed in future
releases.

## Disclaimer

This is an unofficial fan project, not affiliated with the game's developer or publisher. It changes
game files in the same way the 2.7.6 patch did, and it may slow the game down. Use it at your own risk.
