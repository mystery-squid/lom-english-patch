# Lord of Mysteries English Patch (community continuation)

> ☕ **Enjoying the patch?** Translating a whole MMO takes a lot of AI tokens, and these tokens won't pay for
> themselves! If you'd like to help keep updates coming, you can [support Squid on Ko-fi](https://ko-fi.com/beegfeesh).
> Thank you!

An unofficial English patch for the Chinese PC version of the *Lord of Mysteries* MMO. It turns the game's menus,
quests, dialogue, letters, items and skills into English, using the official names from the English translation of
the novel.

> **Current release:** 2.9.7 (Backlund, opening movie subtitles, text fit; testing in progress) · [Download](../../releases/latest) · [Changelog](CHANGELOG.md) · [Report a bug](../../issues)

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
- **DPS meter (optional):** Lani27's upgraded DPS meter (extra columns, crit rate, party share, fight timer, healing
  meter, move and resize). On by default; switch it off in the installer to use the game's normal meter.
- **Chat window with translation (optional, at your own risk):** Lani27's chat box. Click [Translate] on Chinese
  messages, or send your English in Chinese with the To CN button or by starting a message with `!`. Off by default,
  because it switches off the game's chat word filter; see [Chat window](#chat-window-at-your-own-risk).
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

The installer window shows the installed version, **your game version** (for example "game version 2018737,
content update 2356988"), whether the patch is hooked into the game, and whether all files are OK.

- **Update:** when a new release is out, the installer offers **Update to &lt;version&gt;**. Close the game first.
- **After a game update:** if the game is back in Chinese, or the installer says so, open the installer and press
  **Repair**.
- **TextFit:** flip the switch on the Home screen; it applies the next time you start the game.
- **Uninstall:** press **Uninstall**. It puts the original game files back.
- **Troubleshooting menu:** `LoTM-English-Patch-Installer.exe --console` opens the text menu.
- **Administrator rights:** not needed for a normal install (TapTap, Bilibili or official launcher folders). If the
  game is installed under `C:\Program Files` and the installer says Windows didn't let it change files ("Access is
  denied"), close the game and launcher, right-click the installer and choose **Run as administrator**.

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

### The installer's Repair vs. the launcher's Repair

- **Repair in this installer** puts the English patch back: it re-copies patch files that are missing or changed and
  re-hooks the patch into the game's startup code. It never downloads or fixes game files.
- **Repair / Verify files in the launcher** (TapTap, Bilibili or official) checks the game's own files and
  re-downloads damaged ones. This usually removes the patch's hook, so press **Install** or **Repair** in the installer
  afterwards.

Use the launcher's Repair only when the installer tells you to, when the game won't start, or when the launcher can't
finish an update. A full re-download of the game is almost never needed; try the launcher's Repair first.

**Lani27's old routine is mostly not needed any more.** Early versions of the original patch rebuilt a whole game
archive, so every game update meant: launcher Repair, log in once so the extra downloads finish, close the game, then
patch. This patch changes only one small block of that archive (same size, in place) and keeps everything else in its
own folder, so small in-game updates usually need nothing at all.

**After a big game update** (a new season, a large launcher download):

1. Let the launcher finish.
2. Start the game once and log in until the server list appears, so the in-game downloads finish. Then close the game.
3. Open the installer. If it says the hook needs repair (or the game shows Chinese), press **Repair**.
4. If it says your game is a newer version than the patch supports, nothing was changed and the game still works in
   Chinese. A launcher Repair won't help: wait for a patch update (the installer's Updates page shows it), and send a
   bug report if nobody has yet. You can speed this up with the [Hook Finder](#hook-finder-for-newer-game-versions).

### Troubleshooting: "This patch can't hook into your copy of the game"

Nothing was changed and the game still runs in Chinese. The message shows your game version and says which case
applies:

- **"Your game version is supported, but its startup file has different contents"**: something changed
  `C7\Content\Paks\pakchunk0-Windows.pak` (an early full-file English patch, another mod, or a damaged download). Close
  the game, run the launcher's **Repair / Verify files**, then run the installer again.
- **"Your game is a newer version than this patch release supports"**: normal right after a big game update, and also
  on recent fresh downloads of the game (e.g. game version 2306710), which come with a newer startup file. A launcher
  Repair won't help. Run the [Hook Finder](#hook-finder-for-newer-game-versions) and send me its files so support can
  be added, or wait for a patch update.
- **"Your game is an older version"**: let the launcher update the game first.
- **"The game's latest content update changed its startup code"**: a patch update is needed. Send a bug report.

Still stuck? Press **Copy bug report** (on the error or under Help) and paste it into a new issue.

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

- **Text that still doesn't fit:** TextFit is tuned menu by menu, and new fixes arrive each release. Text can still
  run off the screen in windowed mode.
- **Some menus need to be opened twice for text to fit:** the first time you open certain menus in a session, the
  English text may not be resized yet and can spill out of its box. Close the menu and open it again and the text will
  fit. You only need to do this once per game session: after that, the menu stays fixed until you restart the game.
  One example is the **Shop** menu on the bottom bar.
- **Pictures with Chinese lettering:** some still have no English version, such as the critical-hit popup (drawn by
  the game engine).
- **PvP Victory/Defeat badges** can switch back to Chinese after changing tabs.
- **Server announcements** aren't translated yet.
- **Backlund (2.9.2):** nearly all new lines are in English now, as first drafts; some new menus don't fit yet.
  Newer full downloads (game version 2423112) are supported from 2.9.3 on. If the game shows a **black screen** after the Backlund update, install or Repair with 2.9.0 or later (the
  2.8.6 files bring the black screen back).
- **After a big game update**, new or changed text appears in Chinese until it's reviewed and released. If the
  update changes the game's startup code, the patch can't load at all until a patch update adds support; the
  installer says so instead of changing anything.
- **Performance:** the patch works live while you play, so expect a little slowdown when menus open or a lot of text
  appears. My tests showed no measurable DPS loss, but every PC is different.

---

## Report a bug

Reports are the fastest way to get things fixed. Open an issue on the [Issues](../../issues) tab and include:

1. **A screenshot** of the problem (untranslated text, text running out of a button, overlapping words, cut-off
   sentences, a wrong name).
2. **Where it is:** the menu or screen name and how you got there (for example "Club > Arcane Offering").
3. **Your patch version** (shown in the installer) and **your launcher** (TapTap, Bilibili or official).
4. For a wrong translation or name, the **English you'd expect**, if you know it.

Several problems in one report are fine, one screenshot each. For installer errors, press **Copy bug report** in
the installer (under Help, or on the error message) and paste it into the issue. It lists your game version, launcher,
the state of the game's startup file and the error, without your Windows user name. It is also saved as
`C7\Saved\LotmEnglishPatch\bug-report.txt`.

---

## Disclaimer

This is an unofficial fan project, not affiliated with the game's developer or publisher. It changes game files in
the same way the 2.7.6 patch did, and it may slow the game down. Use it at your own risk.
