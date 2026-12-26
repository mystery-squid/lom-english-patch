# Changelog

> ☕ **Enjoying the patch?** Translating a whole MMO takes a lot of AI tokens, and these tokens won't pay for
> themselves! If you'd like to help keep updates coming, you can [support Squid on Ko-fi](https://ko-fi.com/beegfeesh).
> Thank you!

All notable changes to the Lord of Mysteries English Patch, newest first. Downloads and short notes for each release
are on the [Releases](../../releases) page. Versions up to 2.7.6 were made by Lani27; see their
[original project](https://github.com/Lani27/lord-of-mysteries-english-patch).

## 2.9.8 (2026-12-26) — crash fix

- **Crash after about 40 to 60 minutes of play with TextFit on:** 2.9.7 kept closed menus in memory until the game hit its
  limit. TextFit now lets go of them. If you use 2.9.7 with TextFit on, please update.
- **New Year Delivery:** the English title picture, which was missing from the 2.9.7 download by mistake, is now included.
- **If the game still crashes:** turn TextFit off in the installer and send me the crash lines. The steps are in the
  [README](README.md#the-game-crashes-while-you-play).

---

## 2.9.7 (2026-12-25) — opening movie subtitles, text fit

- **Opening movie:** English subtitles in the bottom black bar of the movie that plays when you make a new character.
- **New Year Delivery:** the title picture, place names, Challenge Rewards and Event Shop are in English.
- **Make Connections:** the banner titles "The Hour of Stolen Fate" and "Mystic History" are in English.
- **Friend Chat Settings:** the options are translated and fit their rows.
- **Codex of Redemption, Photography and Secret Bond:** text fits and no longer overlaps (sizes need TextFit on).
- **Arcane Offering:** the last two Chinese labels are in English, and the tabs and buttons fit (sizes need TextFit on).
- **Fool's Gambit:** the text on the equipment cards fits, all at one size (needs TextFit on).
- **Team Dungeon, Cathedral Commission skill details, Spirit World Summon, Hidden Space and Sinful Backlund:** text fits and
  no longer overlaps (needs TextFit on).
- **Skill bar:** long skill names are on two lines (needs TextFit on).
- **Leaderboard, Beyonder Rating, Talent and the "Timed" item tag:** text fits at even sizes (needs TextFit on).
- **Dungeon screens:** the buttons on the left fit at one size, and each dungeon has one name (sizes need TextFit on).
- **Flickering text:** labels no longer switch between an old and a new size or wording (needs TextFit on).
- **Extra Reward window and Ranked Ladder:** tabs, rank names and badges fit (sizes need TextFit on).
- **Bag tabs:** "Mystical Item" and "Beyonder Material" are capitalized.
- **Leaderboard lists:** "Big Spenders" and "Top Tippers" are the new names for "Spend Like Water" and "Tips".
- **Dismantling gear and character stats:** shorter wording that fits, at even sizes (sizes need TextFit on).
- **Pathway Conversion:** the yellow buttons have the right size as soon as the menu opens (needs TextFit on).
- **Gear blessings:** the descriptions are in English (already in 2.9.6).
- **Pathway Conversion:** shorter tab names and smaller button text, so nothing overlaps, and sentences no longer break in
  the middle (already in 2.9.6; sizes need TextFit on).
- **Trade Wars:** the "Double" reward tag now says "2x", so it fits in its box (already in 2.9.6).
- **Wording:** "1-Click" is now used in the Skills menu too (already in 2.9.6).

---

## 2.9.6 (2026-12-23) — pathway switch fix

- **Switching pathways:** the sentence you type to confirm is in Chinese again, for every pathway combination. The
  English version was too long for the text box, so it was cut off and could never match. Press Fill In All to put in
  the whole sentence.
  - **Sentence to type** (swap in the two pathway names, no quotation marks or period at the end):
    ```text
    我已知悉途径转换将带有一定失控的风险，自愿舍弃[current]途径的晋升之路，踏上[new]的神之途径，并承担这一选择带来的所有后果
    ```
    Meaning: "I understand that pathway conversion carries some risk of losing control. I voluntarily give up advancing
    on the [current] pathway, step onto the divine pathway of [new], and accept all the consequences of this choice."
  - **Shorter sentence,** if the switch also changes your character's gender (right now only with the Assassin pathway):
    ```text
    我已知晓途径转换风险，自愿舍弃[current]途径，确认转为[new]途径
    ```
    Meaning: "I understand the risks of pathway conversion. I voluntarily give up the [current] pathway and confirm
    converting to the [new] pathway."
  - **Pathway names:** Seer 占卜家, Apprentice 学徒, Spectator 观众, Bard 歌颂者, Warrior 战士, Mystery Pryer 窥秘人, Assassin 刺客.
  - Every combination is ready to copy in the [2.9.6 release notes](../../releases/tag/v2.9.6).
- **Installer 0.3.7:** if older patch zips are in the same folder as the installer, it now always installs the newest
  one. Before, it could reinstall the older version and keep showing the old version number.
- **Trade War:** the main menu, Loen Commercial News and "Accept Commission" fit (TextFit on).
- **Aggregation:** shorter wording in the Batch aggregation window; "Mutation Aggregation" and "Aggregation
  proficiency" are the same size, and the 1-Click Aggregation window fits (TextFit on). The Batch aggregation window
  counts "affixes" instead of "strips".
- **Fool's Gambit and Utopia Theater:** buttons, the round income popup and the small lines under the buttons fit
  (TextFit on).
- **Matchmaking messages** show the mode name in English.
- **Advancement Changes:** every line is one size and none is cut off (TextFit on).
- **Clubs, dungeons and menus:** club battle titles, Club Joint Crusade, dungeon names, the Style menu, Mentorship tags,
  Ranked Ladder and "Roaming" in Travel Tracks are sized to fit (TextFit on).
- **Wording:** "One-Click" is "1-Click" in most menus, "Not Enabled" is "Inactive", and the top Ranked Ladder rank is "Conqueror
  Emperor" everywhere. The Final Hunt and Battle for the Throne of God modes are in English.
- **One-character club tags** are no longer translated.

---

## 2.9.5 (2026-12-22) — chat translation is back

- **Lani's chat window works again (optional, off by default):** click [Translate] on Chinese messages, turn your
  English into Chinese with To CN or by starting a message with !, and see the cross-server and Common chat in General.
  Pick MyMemory (Free) in the chat box's ☰ menu first; the translate buttons are off until you do.
  **Use it at your own risk:** it switches off the game's chat word filter and swaps some English letters for look-alike
  letters in what you send, which could get your account flagged. The installer shows this next to the switch.
- **Trade War:** the screens fit their boxes (TextFit on), and the message after you sell goods is in English.
- **Potion Formula:** ingredient rows, description and Get Guidance rows fit (TextFit on).
- **Gear ratings:** "PvE Rating" / "PvP Rating" everywhere.
- **Jumbled Fairy Tales:** the new dungeon's description is translated, and its stage name fits (TextFit on).

---

## 2.9.4 (2026-12-18) — 2423112 loading fix

- **Fixes the patch not loading on some game version 2423112 installs** (game stayed in Chinese, e.g. Bilibili).
  Installer 0.3.6 hooks both copies of the game's startup code; uninstall restores both.
- **Installer 0.3.6:** progress bar while downloading; a stuck download stops after 90 seconds with advice to download
  the zip yourself. This release needs installer 0.3.6.

---

## 2.9.3 (2026-12-18) — game version 2423112

- **Works on game version 2423112** (the newer full download some Bilibili and other installs have). Its startup
  code is identical to the version I test on.
- **Installer 0.3.4:** the version check no longer blocks updates where the patch is already installed and running
  on that game version. It still stops fresh installs on game versions I haven't checked.

---

## 2.9.2 (2026-12-17) — Backlund, wave 3

- **Almost all of Backlund in English (first drafts):** the remaining ~18,000 lines, including item, buff and skill
  descriptions, NPC names and chatter, Fool's Gambit pieces and gear, Utopia Theater Hell/Abyss modes and memory
  fragments, Guide Assistant answers, Road to Growth, map streets and letters. Story lines that the update reworded
  now have matching English.
- **Installer 0.3.3:** refuses game versions the patch hasn't been tested on (instead of a black screen) and tells
  you so. This release needs installer 0.3.3.
- **Testing in progress:** expect odd wording and some text that doesn't fit yet.

---

## 2.9.1 (2026-12-17) — Backlund, wave 2

- **About 8,000 more Backlund lines in English (first drafts):** main story, Klein's story and the new Backlund
  story dialogue (including the Poorhouse Director's lines in Story Review), the new Mentorship system and its NPC
  Azik, Resource Shop and Mentor Shop, new gear and affixes, Sinful Backlund and Dark City names, event and mode
  rules, quest names and steps, reminders, pop-up messages, minigame lines and the first NPC chatter.
- **Testing in progress:** about 18,000 lines (mostly item, buff and skill descriptions, NPC names and background
  chatter) are still in Chinese and come in later updates.

---

## 2.9.0 (2026-12-17) — Backlund

- **Works on the Backlund update** (game version 2378509). The updated game needs the startup file in compiled form;
  without it the game shows a black screen. Use 2.9.0 (not the 2.8.6 files) to install or Repair.
- **More in English:** new Connections Amon and Bernadette (chats, stories, skills), Amon's invitation, Backlund
  exploration (Travel Together / World Tour, Shadow-Stealing Camera, Gunfire Time Trial, photo spots, talents), Dark
  City menus, new achievements, Worm of Star: Yin, and all fixes collected since 2.8.6.
- **Early release:** in-game testing is still in progress. About 21,000 new Backlund lines are still in Chinese and
  come in later updates; text that doesn't fit in the new menus is still being fixed.

---

## 2.8.6 (2026-12-11)

- **New installer switch, DPS meter (enhanced):** on by default. Turn it off to use the game's normal DPS meter
  instead of Lani27's upgraded one.
- **More in English:** bag "New" and "TR" badges, rarity badges stay English while scrolling, "Bound Soli" everywhere.
- **Text that fits:** Collection menu titles, Connections relationship card titles and "Original Work" ribbon,
  Marionette skill names on one line and One-Click Cultivation button, Connections attribute rows, Utopia Theater
  refresh button, Aggregation Mutation Entry Preview and possible-traits line, shop "Holding" count.

---

## 2.8.5 (2026-12-08)

- **Installer 0.3.2:** shows your game version, clearer messages when the patch can't hook into the game (launcher
  Repair, wait for a patch update, or update the game), a **Copy bug report** button, and help for "Access is denied".
- **More in English:** Four-Way League (Schedule, Match History, Detailed Data, 1st-4th Place), Wealth on the
  Character screen, the God-Favored outfit return vote mail, Channel Help channel names, Season S2 items (Season
  Embark Coin, Season Voyage Gift), bag filter "Gold" (was "Kim"), Decomposition buttons, "Bound Soli x10000",
  "831 soli", Club Brawl ordinals (32nd), sidebar "Unstuck" (was "Unequip").
- **Text that fits:** Marionettes One-Click Cultivation and Travel dispatch panel, the "Weekly direct drops left:"
  tooltip line, Utopia Theater memory fragment names, Combat Statistics (DPS, Total Damage, Damage Dealt, no flicker), Brass Book Challenges
  (cards, "Perfectly Achieved"), shop renamed "General" with its menu fitting, Sequence Quest  acting-principle lines, Consignment, Club Brawl home buttons, bag quality filters.

---

## 2.8.4 (2026-12-04)

A small fixes release. You can update from the installer you already have (0.3.1).

### Names and translations
- **Ray Bieber** (was Riel Bieber), including the Tingen Dragon Hunter lines; "Dear Riel" stays Riel.
- **Qilangos** (was Xilings), server name **Beacon of Destiny** (was "Bacon of Destiny"), "Above the Gray Fog".
- Status badges read **Ongoing** instead of "In Progress".

### More menus in English
- Club home, member list and Building Upgrade; Lend a Hand tabs; item tooltips; Strategy Server help text.
- Fashion Gallery collection buttons show their English pictures, and some other English pictures that were missing
  appear again (picture swaps now also match the game's "_Sprite" names).

### Text that fits (TextFit)
- Skills screen badges for every pathway (short forms such as "Soft CC", "Fixed DMG").
- Quest tabs and titles; dungeon screens (Rec. Rating, 1st Clear Details, rewards, boss names).
- Club Arcane Offering source names and Event Preview lines (dates read "12/5", times "12:00").
- Castle Railway Tycoon and Information tabs, Assign Employee hint.
- Top Secret Files pages, Easy Wins cards, Plot Overview, Fashion collection cards, Seven-Day Covenant My Information,
  Sanity Status, Medicine Settings ("Auto-Use Potions"), Relics, Strategy Server help tabs, Hunting Loot, Requiem dice
  checks, Advancement.

---

## 2.8.3 (2026-12-03)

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

## 2.8.2 (2026-12-01)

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

## 2.8.1 (2026-12-01)

### Installer fixes
- **Works with the official launcher and other launcher builds.** Some players got "the game update replaced
  the startup file the patch hooks into" and their game stayed in Chinese. Their launcher keeps a downloaded
  copy of the game's startup code, and the game uses that copy instead of the main game file. The installer
  now finds whichever copy your game actually uses and hooks that one.
- **Clearer error.** If your game's startup code is still a version the patch doesn't know, the installer
  explains what to do (see "Troubleshooting" in the README).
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

## 2.8.0 (2026-11-30): what changed since Lani27's 2.7.6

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
- **A full check for untranslated text.** I extracted every Chinese line the current game uses,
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
  (see 2.8.1).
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
