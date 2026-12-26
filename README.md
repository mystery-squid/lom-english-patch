# Lord of Mysteries English Patch (community continuation)

> ☕ **Enjoying the patch?** Translating a whole MMO takes a lot of AI tokens, and these tokens won't pay for
> themselves! If you'd like to help keep updates coming, you can [support Squid on Ko-fi](https://ko-fi.com/beegfeesh).
> Thank you!

An unofficial English patch for the Chinese PC version of the *Lord of Mysteries* MMO. It puts the game's menus,
quests, dialogue, letters, items and skills into English, with names and terms matched to the official English
translation of the novel, and menus adjusted by hand so the English fits.

> **Current release:** 2.9.8 (crash fix for TextFit; Backlund testing in progress) · [Download](../../releases/latest) · [Changelog](CHANGELOG.md) · [Report a bug](../../issues)

**On this page:** [What the patch does](#what-the-patch-does) · [Send me screenshots](#send-me-screenshots) ·
[Install](#install) · [Use](#use) · [Troubleshooting](#troubleshooting) · [Known issues](#known-issues-and-work-in-progress) ·
[Credits](#history-and-credits)

---

## What the patch does

### Names and terms that match the novel

The older translation often had several English names for the same person, place or Sequence. I've been going through
them and settling on one name each, using the official English novel wherever it has one, then correcting the lines
that used something else.

- **Honorific names:** the prayers and titles of gods and angels now follow the official English wording.
- **Pathways and Sequences:** checked against the novel, so different Sequences no longer share a name or appear under
  the wrong Pathway.
- **People, places, organizations and Sealed Artifacts:** one spelling each, across quests, items and menus.

| | Before | Now |
| --- | --- | --- |
| Honorific name | Blessed be the Celestial Venerable of Heaven and Earth... | The Celestial Worthy of Heaven and Earth for Blessings... |
| Honorific name | The unique red moon... | The one and only Crimson Moon... |
| Honorific name | The Witch who wields chaos | The Demoness wielding Chaos |
| Pathway | Justiciar (for the Black Emperor) | Black Emperor |
| Pathway | Thief | Marauder |
| Sequence | Necromancy Mentor | Spirit Guide |
| Organization | Mechanical Heart | Machinery Hivemind |
| Country | Gofsiac / Futhark | Feysac |
| Person | Luo Yao | Royale |
| Sealed Artifact | Kindling / Fire Seed | Tinder |
| Currency | Soule / Sol | soli |

### Menus that look right in English

English takes up much more room than Chinese, so translated text spills out of buttons, overlaps or gets cut off. No
automatic setting fixes that well, so I adjust it **by hand, menu by menu**: I look at the screen in game, choose the
text size and line breaks, shorten the wording where a box is too small, and check it again.

- **Hundreds of labels tuned so far,** including the skill bar, Talents, Leaderboard, Ranked Ladder, dungeon screens,
  Trade War, Pathway Conversion, Fool's Gambit, Arcane Offering and the Castle.
- **Consistent sizes:** labels in the same menu share one size where possible, and text wraps before it shrinks.
- **Shorter, clearer wording:** for example "1-Click", "Timed" and "Rec. Rating".
- **English pictures:** many labels that the game draws as images show English artwork, including rarity badges, dice
  results and event titles.

The sizes and line breaks come from **TextFit**, which is **off by default**. Turn it on in the installer if you want
menus to look the way I've tuned them.

### Nearly the whole game in English, including Backlund

- **Backlund (Season 2.0):** about 26,000 new lines, covering the story, items, skills, NPCs and new modes. It's in good
  shape overall, and I keep checking and polishing it in game as more of the content unlocks.
- **Dialogue, letters and the review log** are in English again, after an earlier game update moved them to a new system.
- **Opening movie:** English subtitles when you make a new character.

### Optional extras

You can switch each of these on or off in the installer at any time.

- **TextFit** (off by default): the menu sizes and line breaks described above.
- **DPS meter** (on by default): Lani27's upgraded meter, with extra columns, crit rate, party share, a fight timer and a
  healing meter. Switch it off to use the game's normal meter.
- **Chat window with translation** (off by default, **at your own risk**): Lani27's chat box, which translates chat in
  both directions. Read [Chat window](#chat-window-at-your-own-risk) before you turn it on.

---

## Send me screenshots

**Player screenshots are the fastest way to get something translated or fixed.** I'm one person, and I can usually only
fix text that I can see:

- **A lot of text has to be found by playing.** Some lines, such as what NPCs say while you walk with them, only show up
  while that moment is happening in game. I can't always look them up beforehand.
- **I can't get to everything.** Most quests can't be replayed, events end, and I don't have the time or the means to
  play every Pathway, mode and dungeon myself.
- **Text that doesn't fit has to be seen.** I need to see the menu to choose the right size.

If you spot Chinese text, a wrong name, or words that overlap or get cut off, please
[open an issue](../../issues) with:

1. **A screenshot** of the whole game window, with the text easy to read. For story lines, take it before you click on,
   because you may not be able to see the line again.
2. **Where it is:** the menu, quest or dungeon, and how you got there (for example "Club > Arcane Offering").
3. **Your patch version** (shown in the installer), **your launcher** (TapTap, Bilibili or official) and whether
   **TextFit** is on.
4. For a wrong translation or name, **the English you'd expect**, if you know it.

You can put several problems in one issue. Cover your character name or chat if you don't want them public.

**For installer errors,** press **Copy bug report** in the installer (under Help, or on the error message) and paste it
into the issue. It lists your game version, launcher, the state of the game's startup file and the error, without your
Windows user name. It is also saved as `C7\Saved\LotmEnglishPatch\bug-report.txt`.

---

## Install

1. Download **LoTM-English-Patch-Installer.exe** and **lotm-english-patch-&lt;version&gt;.zip** from the
   [latest release](../../releases/latest) and put them in the same folder. (If only the .exe is there, it downloads
   the zip itself.)
2. Close the game. The launcher can stay open.
3. Run the installer. If Windows shows "Windows protected your PC", click **More info → Run anyway**. Fan tools
   aren't code-signed, so Windows shows this for them.
4. Check that the game folder at the top is right (or press **Find automatically** / **Browse…**), choose your switches
   (such as **TextFit**), and press **Install English patch**.

It works with TapTap, Bilibili and the official launcher. You don't need Lani27's 2.7.6 patch first. If you have it, this
installer takes over that install; don't run the old 2.7.6 patcher afterwards.

## Use

The installer window shows the installed version, your game version, whether the patch is hooked into the game, and
whether all files are OK.

- **Update:** when a new release is out, the installer offers **Update to &lt;version&gt;**. Close the game first. It only
  accepts updates signed by me.
- **After a game update:** if the game is back in Chinese, or the installer says so, press **Repair**.
- **Switches:** changes apply the next time you start the game.
- **Uninstall:** press **Uninstall**. It puts the original game files back.

### Chat window (at your own risk)

The switch **Lani's chat window + translation** in the installer replaces the game's small chat box with Lani27's, which
can translate chat in both directions. Before you turn it on, know that:

- **It switches off the game's chat word filter,** and swaps some English letters for look-alike letters in what you
  send, so that plain English gets through. The game's checks exist for a reason, and getting around them could get your
  account flagged.
- **Text you translate is sent to an online service** (the free MyMemory service, or Google Gemini if you add your own
  key). Don't translate anything private.

**To start translating:** in game, press the **☰** button at the end of the chat tabs and choose **MyMemory (Free)** next
to "Translate:" (or Gemini). The translate buttons only appear after you pick one.

It's off by default, and you can switch it off again at any time. Either change applies the next time you start the game.

---

## Troubleshooting

### After a big game update

New or changed text appears in Chinese until I've translated and released it. If the patch stops loading:

1. Let the launcher finish.
2. Start the game once and log in until the server list appears, so the in-game downloads finish. Then close the game.
3. Open the installer. If it says the hook needs repair (or the game shows Chinese), press **Repair**.
4. If it says your game is a newer version than the patch supports, nothing was changed and the game still works in
   Chinese. A launcher Repair won't help: wait for a patch update (the installer's Updates page shows it), and send a
   bug report if nobody has yet. You can speed this up with the [Hook Finder](#hook-finder-for-newer-game-versions).

Small in-game updates usually need nothing at all.

### The installer's Repair vs. the launcher's Repair

- **Repair in this installer** puts the English patch back: it re-copies patch files that are missing or changed and
  re-hooks the patch into the game's startup code. It never downloads or fixes game files.
- **Repair / Verify files in the launcher** (TapTap, Bilibili or official) checks the game's own files and
  re-downloads damaged ones. This usually removes the patch's hook, so press **Install** or **Repair** in the installer
  afterwards.

Use the launcher's Repair only when the installer tells you to, when the game won't start, or when the launcher can't
finish an update. A full re-download of the game is almost never needed.

### The game crashes while you play

Version 2.9.7 could crash after about 40 to 60 minutes with TextFit on, so update to the
[latest release](../../releases/latest) first. If it still crashes:

1. **Turn TextFit off:** close the game, open the installer, click the **TextFit** switch on the Home page so it's off, and wait
   for "Done". The game stays in English, but some text won't fit its boxes.
2. **Tell me about it:** [open an issue](../../issues) with
   - the text from **Copy bug report** (on the installer's Help page),
   - roughly how long you had been playing, what you were doing, and whether TextFit was on when it crashed,
   - the crash lines from the game's log. The logs are in `C7\Saved\Logs`: `C7.log` is the latest session, and older ones are named
     `C7-backup-<date>.log`. Open the one from the crash in Notepad, search for `Fatal error`, and copy that line and the few
     lines below it.

**Please don't post the whole log or the other files in that folder.** They can contain account details, other players' chat and a list of
the programs running on your PC.

### Black screen, or the game is still in Chinese

Update to the [latest release](../../releases/latest) with the latest installer, then press **Repair**. Versions before
2.9.0 cause a black screen on the Backlund version of the game. If it still happens, press **Uninstall** to get back to
the normal game and open an issue with the **Copy bug report** text. Please don't post your whole game log: it can contain
account details and other players' chat.

### "This patch can't hook into your copy of the game"

Nothing was changed and the game still runs in Chinese. The message shows your game version and says which case
applies:

- **"Your game version is supported, but its startup file has different contents"**: something changed
  `C7\Content\Paks\pakchunk0-Windows.pak` (an early full-file English patch, another mod, or a damaged download). Close
  the game, run the launcher's **Repair / Verify files**, then run the installer again.
- **"Your game is a newer version than this patch release supports"**: normal right after a big game update, and
  sometimes on a fresh download of the game. A launcher Repair won't help. Run the
  [Hook Finder](#hook-finder-for-newer-game-versions) and send me its files so I can add support, or wait for a patch
  update.
- **"Your game is an older version"**: let the launcher update the game first.
- **"The game's latest content update changed its startup code"**: a patch update is needed. Send a bug report.

### Other installer problems

- **"Access is denied":** this can happen if the game is installed under `C:\Program Files`. Close the game and launcher,
  right-click the installer and choose **Run as administrator**. Other installs don't need administrator rights.
- **Slow or stuck download:** download the zip from the [latest release](../../releases/latest) yourself and put it next to
  the installer.
- **The window won't open:** run `LoTM-English-Patch-Installer.exe --console` for a text menu.

### Hook Finder (for newer game versions)

**[Download the Hook Finder](../../releases/tag/hook-finder-v0.6)** · only needed if the installer says your game is
a newer version than the patch supports.

The patch starts by hooking into a small piece of the game's startup code. When your copy of the game has a version
of that code I haven't seen yet, the installer can't hook in. The Hook Finder copies that piece (about 5 KB) so I
can add support for your game version in the next release. It only reads your game files, never changes them, and
doesn't connect to the internet. The files it makes hold no personal information.

1. Close the game and the launcher.
2. Download **LoTM-Hook-Finder-0.6.zip** from the link above and unzip it.
3. Move the unzipped folder into your game folder, next to the `C7` folder (or keep it anywhere and paste your game
   folder path when it asks).
4. Double-click **Find-Startup-Code.bat**. When it says `RESULT: DONE`, open a
   [new issue](../../issues) titled "Hook files for game version NNNNNNN" and attach the **hook-files.zip** it made.

If Windows SmartScreen or your antivirus warns about it, the README inside the zip explains how to check the file and
allow it (no need to turn your antivirus off).

---

## Known issues and work in progress

- **Backlund:** in good shape overall, but parts of it unlock over time, so I can only check them as they open. You may
  still find some odd wording, a leftover Chinese line or text that doesn't fit.
- **Text that still doesn't fit:** I tune TextFit menu by menu, and new fixes arrive each release. Text can still run off
  the screen in windowed mode.
- **Some menus need to be opened twice for text to fit:** the first time you open certain menus in a session, such as the
  **Shop** on the bottom bar, the English text can spill out of its box. Close the menu and open it again; it then stays
  fixed until you restart the game.
- **Sentences you have to type:** when you switch Pathways, the game checks the sentence you type against the Chinese
  original, so it stays in Chinese. Press **Fill In All**, or copy it from the [2.9.6 release notes](../../releases/tag/v2.9.6).
- **Pictures with Chinese lettering:** some still have no English version, such as the critical-hit popup (drawn by the
  game engine). The PvP Victory/Defeat badges can switch back to Chinese after changing tabs.
- **Server announcements and in-game web event pages** aren't translated yet.
- **Performance:** the patch works live while you play, so expect a little slowdown when menus open or a lot of text
  appears. My tests showed no measurable DPS loss, but every PC is different.

---

## History and credits

This patch continues the work of **Lani27**, who built and maintained the
[original English patch](https://github.com/Lani27/lord-of-mysteries-english-patch) up to version 2.7.6. A large game
update in late 2026 broke much of it, and Lani27 stepped away and handed the project over so it could continue. I'm
Squid, and I've maintained it since 2.8.0.

Lani27's work is still the foundation:

- **Source code:** the original patcher, the mod loader that lets the game load English text at startup, the Lua
  runtime fixes (menus, settings, chat, server schedule, DLSS menu unlock), the Lord of Mysteries Combat Meter (DPS
  meter), the chat window, and the authoring and build tools.
- **Translations:** about 149,000 Chinese-to-English lines covering quests, items, skills, menus and dialogue, plus
  their glossary of terms.
- **Images:** English versions of pictures with Chinese lettering (rarity badges, dice and match results,
  achievements, HUD labels and more).

Thank you, Lani27, and thank you to every player who has sent a screenshot or a bug report.

---

## Disclaimer

This is an unofficial fan project, not affiliated with the game's developer or publisher. It changes game files in
the same way the 2.7.6 patch did, and it may slow the game down. Use it at your own risk.
