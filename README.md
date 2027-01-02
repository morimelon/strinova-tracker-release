<p align="center">
  <img src="assets/banner.webp" alt="Strinova Tracker: stats, scoreboards and full round playback from the replays on your PC" width="100%">
</p>

<p align="center">
  <a href="https://github.com/morimelon/strinova-tracker-release/releases/latest"><img src="https://img.shields.io/github/v/release/morimelon/strinova-tracker-release?style=flat-square&color=ff6a2b&labelColor=0b111b&label=release&cacheSeconds=3600" alt="Latest release"></a>
  <a href="https://github.com/morimelon/strinova-tracker-release/releases"><img src="https://img.shields.io/github/downloads/morimelon/strinova-tracker-release/total?style=flat-square&color=4d8dff&labelColor=0b111b" alt="Downloads"></a>
  <img src="https://img.shields.io/badge/windows-10%20%7C%2011-8ab4ff?style=flat-square&labelColor=0b111b&logo=windows&logoColor=white" alt="Windows 10 or 11">
  <img src="https://img.shields.io/badge/your%20matches-100%25%20local-22c99a?style=flat-square&labelColor=0b111b" alt="Your matches stay 100% local">
  <img src="https://img.shields.io/badge/price-free-ffb36b?style=flat-square&labelColor=0b111b" alt="Free">
</p>

<p align="center">
  <b>Your Strinova matches, decoded.</b><br>
  Strinova Tracker reads the replays the game already saves on your PC and turns them into a profile,<br>
  full scoreboards and a round-by-round 2D theater.<br>
  Your matches are never uploaded, and the game is never touched.
</p>

<p align="center">
  <a href="https://github.com/morimelon/strinova-tracker-release/releases/latest"><b>⬇ Download the latest installer</b></a>
</p>

<p align="center">
  <a href="#-features">Features</a> ·
  <a href="#-a-quick-tour">Tour</a> ·
  <a href="#-themes">Themes</a> ·
  <a href="#-install">Install</a> ·
  <a href="#%EF%B8%8F-anti-cheat-safety">Anti-cheat safety</a> ·
  <a href="#-privacy">Privacy</a> ·
  <a href="#-faq">FAQ</a> ·
  <a href="CHANGELOG.md">Changelog</a>
</p>

---

## 🆕 What's new in 0.4.14

- **Match Highlights Editor** (test): plays a match's live stats over clips you recorded of its replay, with a card for every player.
- **Several cameras:** recordings line up by themselves from the game's clock, and the auto-cut can switch between them for you.
- **Save video:** one MP4 with the stats in it, or a plain background to key out in OBS.
- **The tray icon's menu** follows your theme.
- **Round times:** rounds start when the barrier drops, as the replay records it, and play on until the next one starts.
- **Fixes:** losing rank points shows a down arrow, and short shotgun reloads end when they should.

See the [changelog](CHANGELOG.md) for everything in this update.

## ✨ Features

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📊 Profile</h3>
      Current and peak <b>Ranked</b> and <b>Challenge</b> ranks, win rate, K/D, ADR, KAST, first kills and multi-kills. Your top characters, maps and weapons, where your hits land, and the people you play with and against. Click any stat for its history.
    </td>
    <td width="50%" valign="top">
      <h3>🗂️ Match history</h3>
      Every match grouped by day, with result, score, character, K/D/A and the rank it was played at. Filter by mode, season, map, character, achievement or date.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>🏆 Full scoreboards</h3>
      All ten players' score, kills, knock-downs, ADR, damage, headshots, first kills and KAST, for the full game or either half, with ranks and achievements like clutches and aces.
    </td>
    <td valign="top">
      <h3>🎯 Performance and duels</h3>
      One player's match in depth: every fight against each opponent on the map, weapons and skills used, body maps of hits and damage, an Attack / Defense split and the team-vs-team kill matrix.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>🎬 Round theater</h3>
      Replay any round on the minimap with positions, health, weapons, ammo, grenades, skills, awakenings, map marks, the bomb and a timed kill feed. See where each player aims. Scrub, zoom, rotate, follow a player or go full screen.
    </td>
    <td valign="top">
      <h3>💰 Economy</h3>
      Each team's bank, loadout value and spending per round in sortable tables, plus every player's credits and the upgrades they bought.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>🗺️ Maps and characters</h3>
      A heatmap of where you get kills and where you die, how your fights go in each area, and character pages with art, skills and awakenings beside your own stats.
    </td>
    <td valign="top">
      <h3>📦 Replay archive</h3>
      The game only keeps its 50 newest replays. The tracker archives every new one and can download older replays the game still lists, so your history keeps growing.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>💬 Discord status</h3>
      <i>Playing Strinova</i> on your profile with no setup: queue, mode, map, round and score, your character with your K/D/A, your rank and its points, and your party size.
    </td>
    <td valign="top">
      <h3>📡 Live match tracking <sup>experimental</sup></h3>
      Reads the game's screen, from the lobby to the results, to fill in your Discord status and your rank points. Off by default: <b>Settings → Tracking</b>.
    </td>
  </tr>
  <tr>
    <td valign="top">
      <h3>🔎 Player search</h3>
      Find anyone you've met by name or UID, with your record on their team and against it. Their current rank, ladder place and most played characters come from <a href="https://statnova.net/">Statnova</a>, along with the top 50 of each region.
    </td>
    <td valign="top">
      <h3>🎞️ Match Highlights Editor <sup>test</sup></h3>
      Plays a match's live stats over your own recordings of its replay. Put several cameras together, let the auto-cut switch between them and save it all as one video. It draws on your recordings, never on the game.
    </td>
  </tr>
</table>

<p align="center">
  <img src="assets/theater-hero.webp" alt="The round theater replaying a round on the minimap with both teams' cards and the kill feed" width="100%">
</p>

## 🧭 A quick tour

<p align="center">
  <img src="assets/screens/profile.webp" alt="The Profile page with rank cards, overview stats and recent matches" width="100%">
</p>

<details open>
<summary><b>Match history</b>: every match by day, with filters and the rank each was played at</summary>
<br>
<img src="assets/screens/matches.webp" alt="The match history page" width="100%">
</details>

<details>
<summary><b>Scoreboard</b>: all ten players, the round timeline and each half</summary>
<br>
<img src="assets/screens/scoreboard.webp" alt="A match scoreboard" width="100%">
</details>

<details>
<summary><b>Performance</b>: one player's match, round by round</summary>
<br>
<img src="assets/screens/performance.webp" alt="The Performance tab" width="100%">
</details>

<details>
<summary><b>Rounds</b>: each round playing beside its scoreboard and kill feed</summary>
<br>
<img src="assets/screens/rounds.webp" alt="The Rounds tab" width="100%">
</details>

<details>
<summary><b>Theater</b>: the full-screen round player</summary>
<br>
<img src="assets/screens/theater.webp" alt="The round theater" width="100%">
</details>

<details>
<summary><b>Maps</b>: where you fight, and how it goes in each area</summary>
<br>
<img src="assets/screens/map.webp" alt="A map page with its heatmap" width="100%">
</details>

<details>
<summary><b>Characters</b>: art, skills and awakenings beside your stats</summary>
<br>
<img src="assets/screens/character.webp" alt="A character page" width="100%">
</details>

<sub>Every player, match and number in the screenshots is made up.</sub>

## 🎨 Themes

Six looks, each with its own colours, background and fonts. Pick one in **Settings → Appearance → Theme**.

<p align="center">
  <img src="assets/themes.webp" alt="The Standard, Aesthetic, Futuristic, Pixel, Manga and Blueprint themes" width="100%">
</p>

## ⚡ NOVA Impact <sup>experimental</sup>

An optional per-round impact score in Momentum Units (MU), built from kills, trades, objectives, utility and round outcomes. Each match earns an animated tier emblem. Off by default: **Settings → Appearance → Show NOVA Impact**.

<p align="center">
  <img src="assets/nova-emblems.svg" alt="NOVA Impact tiers: Eclipse, Spark, Pulse, Surge, Radiant and Supernova" width="100%">
</p>

---

## 📥 Install

1. Download **`StrinovaTracker-Setup-<version>.exe`** from the [latest release](https://github.com/morimelon/strinova-tracker-release/releases/latest).
2. Run it. It installs for your Windows user only, so no administrator rights are needed.
3. If Windows SmartScreen warns about an unrecognized app, click **More info → Run anyway**. The installer isn't code-signed; you can check it against the SHA-256 checksum in the release notes.

The app tells you when a new version is out and can update itself: click the reminder, or use **Settings → Updates**. It shows its progress and opens the new version when it's done.

**Requirements:** Windows 10 or 11 (64-bit), the [Microsoft Edge WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) (already part of Windows 11), and Strinova on the same PC.

### Getting started

1. **Open Strinova Tracker.** It finds the game's `Saved` folder on its own. If you moved it, set it in **Settings → Data & storage**. The first launch also downloads character, map and item data from the Strinova Wiki, which takes a few minutes.
2. **Play.** To get a replay for a match, download it from the match history in-game. New replays show up within a minute or so.
3. **Switch accounts** in **Settings → Accounts**. They're detected from the replay file names.

> [!NOTE]
> Stats only cover matches with a replay on your PC. The game doesn't keep a replay for every match.

## 🛡️ Anti-cheat safety

Strinova Tracker **never** opens, reads, writes or injects into the game process, and never touches game memory or network traffic. It only:

- 📁 reads replay files and the game's settings save (for its list of replay download links)
- 🗒️ checks the Windows process list, like Task Manager, to see whether the game is running
- 🔌 reads the Windows UDP connection table, like `netstat`, for the optional "in a match" indicator
- 🖼️ with live match tracking on, screenshots the game window: from the desktop, the same capture PrintScreen makes, or with Windows' own window capture, as streaming apps use, while other windows cover it. No hooks, overlays or injected code
- 💬 talks to the Discord app through Discord's standard local Rich Presence connection
- 🌐 downloads your own replays, public game data and icons, and its own updates
- 🔎 reads public pages on Statnova when you look a player up, search for a name or open a region's top 50

> [!IMPORTANT]
> This is a fan-made tool, provided as is. No third-party tool can promise how a game's anti-cheat will behave, so use it at your own risk. See the [terms](TERMS.md).

## 🔒 Privacy

Everything the app stores stays on your PC in `%LOCALAPPDATA%\StrinovaTracker`, and none of it is uploaded. No accounts, no telemetry, no analytics. The only internet use:

| Where | Why |
| --- | --- |
| `replay-download.strinova.com` | your own replays the game lists |
| [strinova.org](https://strinova.org/wiki/) | character, map, weapon and rank data and art |
| [lihaohong6/Strinova-data](https://github.com/lihaohong6/Strinova-data) | map, rank and upgrade tables |
| [stringify.gg](https://stringify.gg) | Challenge tier icons, downloaded once |
| [statnova.net](https://statnova.net/) | another player's rank when you look them up, which sends that player's UID, and its ladder pages when you search for a name or open a region's top 50 (you can turn this off) |
| [images.weserv.nl](https://images.weserv.nl) | Discord loads the character badge on your status through this image proxy |
| [github.com](https://github.com/morimelon/strinova-tracker-release/releases) | checks for new versions (you can turn this off) and downloads the ones you install |

Live match tracking reads its screenshots in memory and never uploads them. It keeps a small icon of each character you play, so it can recognise them later, and what it last read (your queue, party size, name, level and rank points, and the players in a match you spectate), so a restart picks up where it left off. Recordings you open in the Match Highlights Editor are read and saved on your PC only. Your Discord status only goes to the Discord app on your PC.

## 🗑️ Uninstall

Remove it in **Windows Settings → Apps**. Your archive and settings stay in `%LOCALAPPDATA%\StrinovaTracker`; delete that folder to remove them too.

---

## ❓ FAQ

<details>
<summary><b>Some of my matches are missing</b></summary>
<br>

The tracker can only read matches that have a replay. Download the replay from the in-game match history and it appears shortly. Strinova deletes replays from its servers after about 30 days.
</details>

<details>
<summary><b>Why can't I see my Strinovium points?</b></summary>
<br>

Replays record your Ranked division but not the points inside it, so the Profile shows your exact division on the ladder instead of guessing. With live match tracking on, the points are read off the game's screen, from **Career → Ranked** or the screen after a ranked match.
</details>

<details>
<summary><b>Is the source code available?</b></summary>
<br>

No. This repository hosts the official releases, the changelog and issue reports.
</details>

<details>
<summary><b>I found a bug or have an idea</b></summary>
<br>

Please [open an issue](https://github.com/morimelon/strinova-tracker-release/issues/new/choose). The app's log, `%LOCALAPPDATA%\StrinovaTracker\tracker.log`, helps a lot with bugs.
</details>

## 🙏 Credits

- [Strinova Wiki](https://strinova.org/wiki/): character, map, weapon and item data and art. Wiki text is CC BY-SA 4.0.
- [lihaohong6/Strinova-data](https://github.com/lihaohong6/Strinova-data): the game tables the wiki is built from.
- [stringify.gg](https://stringify.gg): Challenge tier icons.
- [Game Icon Pack](https://nieobie.itch.io/free-icons) by Nieobie: most of the app's icons, and the style of the few drawn to match it. CC0 1.0.
- [Statnova](https://statnova.net/): other players' current ranks, and the top 50 of each region.
- [Strinova BWIKI](https://wiki.biligame.com/klbq/): the numbers for skill, armor and stringified upgrades, and the frames around profile banners.
- [Mediabunny](https://mediabunny.dev/): reads and writes the videos in the Match Highlights Editor. MPL 2.0.
- [StrinovaHUB](https://strinovahub.com/): inspiration for the round theater.
- Fonts, all under the SIL Open Font License: [Chakra Petch](https://fonts.google.com/specimen/Chakra+Petch) and [Inter](https://rsms.me/inter/), [Saira](https://fonts.google.com/specimen/Saira) and [DSEG7](https://github.com/keshikan/DSEG) in the Match Highlights Editor, and for the themes [Playfair Display](https://fonts.google.com/specimen/Playfair+Display), [Nunito](https://fonts.google.com/specimen/Nunito), [Zen Maru Gothic](https://fonts.google.com/specimen/Zen+Maru+Gothic), [Orbitron](https://fonts.google.com/specimen/Orbitron), [Exo 2](https://fonts.google.com/specimen/Exo+2), [Press Start 2P](https://fonts.google.com/specimen/Press+Start+2P), [Pixelify Sans](https://fonts.google.com/specimen/Pixelify+Sans), [Dela Gothic One](https://fonts.google.com/specimen/Dela+Gothic+One), [M PLUS 1](https://fonts.google.com/specimen/M+PLUS+1), [Major Mono Display](https://fonts.google.com/specimen/Major+Mono+Display) and [Martian Mono](https://fonts.google.com/specimen/Martian+Mono).

<br>

<p align="center">
  Made by <b>Fujimori</b> · <a href="https://fujiverse.dev">fujiverse.dev</a>
</p>

<p align="center"><sub>
  Strinova Tracker is unofficial and isn't made, endorsed or supported by iDreamSky, the Strinova developers or the Strinova Wiki.<br>
  Strinova and all related names, characters, art and logos belong to their owners.
</sub></p>
