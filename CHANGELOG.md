# Changelog

## 0.4.14: the match highlights editor, and a themed tray menu

### New

- **Match Highlights Editor** (test): a window that plays a match's live stats over clips you recorded of its replay in the game. Open it from **Settings → Match viewer → Stream overlay**.
  - **A card for every player** with K/D/A, damage, score, health, armor, the gun in hand, loadout, skills, effects and their rank. Skills, grenades, melee weapons and rank emblems are 3D, health and armor count like the game's own damage numbers, and kills pop up one by one. Attackers are red and defenders blue.
  - **Several cameras:** add a recording for each perspective. They line up by themselves from the game's clock, or by their sound, and you switch between them while it plays.
  - **Auto-cut** switches the cameras for you, going by kills, clutches, site entries, plants and defuses.
  - **A full timeline:** cut, copy, paste, split, trim and undo, with a right-click menu on everything. Your edit is kept for the match.
  - **Save video** writes it all as one MP4 with the stats in it, made on your PC.
  - **Streaming mode** puts the stats on a green, magenta or black background, to key out in OBS or another editor.
  - **Overlay layout** lets you move and resize the cards and the kill feed.
- **The tray icon's menu** and its hover label follow your theme, with the game and Discord status at the top.

### Changed

- **Rounds start when the barrier drops,** read from the replay instead of estimated, so the round timer matches the game's.
- **After a round,** the Rounds tab and the theater play on until the next one starts, while the last damage, assists and score come in.

### Fixed

- **Losing points** shows a down arrow on the Profile's rank cards. It pointed up, also after dropping a division.
- **Shotgun reloads that stop a shell short,** as Bai Mo's sometimes do in the game, no longer look like they're still going on.
- **The Pixel theme's up and down arrows** can be told apart.

### Note

- The editor is a first test version. It takes Demolition matches only (casual, Challenge and Ranked), from the last 7 days, since the game doesn't play older replays. Matches with a saved edit stay available.
- Your matches are read again once the first time you open 0.4.14, for the exact round starts and the reloads. It can take a few minutes, or longer with a few hundred replays, and the app stays usable while it runs.

## 0.4.13: body maps, where everyone aims, and map marks in the theater

### New

- **Body maps:** in a match's Performance tab, point at a player's HS hit rate, hit accuracy or damage taken for a figure with their hits on it, and click for the whole picture. Head, body and legs unfold into 19 parts, each with its own icon, left and right apart, in four tabs: hits dealt, hits received, damage dealt and damage taken.
- **Where everyone aims** (theater): click the icons under a player's avatar for where their camera points, how far up or down they aim in a small 3D scene, and which of WASD they hold, played back with the round. The icons now also light up for flying and attacking.
- **Map marks** show as pins for five seconds, in the theater and on the Rounds tab's map. Point at one for what it's on, who put it there and when.
- **Pickups** (theater): a list of everything taken off the ground, like the bomb, grenades, dropped armor and what skills leave behind.
- **Disconnects:** anyone who lost the connection has a deep red tag on the scoreboard, with how often, for how long and whether they came back. In the theater, an icon beside their name shows it while it lasts.
- **Your skins and crosshairs:** the Profile header counts the different weapon skins and outfits you've brought to your matches, and draws your crosshair and up to four earlier ones, with their dates.
- **Intimacy:** the Encounters popup shows it for your in-game friends.

### Changed

- **Missed shots** (theater) run to where the bullet landed and end in a dot, with every pellet of a shotgun, where the replay records the bullets.
- **Parties** are a thin plate in their own colour with the name up its side, in the Rounds and Economy tabs too. The letter only shows when a match has several of a kind, so a lone trio is just Trio.
- **Four friends in Ranked** count as a squad with the fifth player, since Ranked doesn't take a party of four.
- **The scoreboard** slides its plates in and counts its numbers up the first time you open a match. After that it's all there at once.
- **The theater's layers** fit on one row in full screen.

### Fixed

- **A bomb going off before it was planted:** one planted after a round was already won could count in the next round, on the map, the clock and in NOVA Impact.
- **Kills with the wrong weapon:** about 4% of kills were credited to the hit before the one that made them.
- **Kills by lingering skills,** like Nora's second awakening and Mara's and Ming's passives, are named after the skill, with its icon, instead of melee.
- **Cielle's Mobile Shield** goes with her on the map instead of staying where it was deployed.
- **Magazine sizes** (theater) go by what the gun holds that round. A bigger magazine that was sold, swapped or refunded no longer counts in later rounds.
- **Planting** (theater) keeps the bomb's colour on the whole card. The planter's name was always green, and the card could flash green after going back from a defuse.

### Note

- Your matches are read again once the first time you open 0.4.13, for the body maps, marks and pickups. It can take a few minutes, or longer with a few hundred replays, and the app stays usable while it runs.
- The installer was replaced on December 31, 2026, with the magazine and planting fixes. The version is still 0.4.13, so the app won't offer it as an update: if you downloaded 0.4.13 before then or earlier that day, download it again and run it over yours.

## 0.4.12: player search, your in-game banner, and updates that show their progress

### New

- **Player search** (top bar, or Ctrl+K): find anyone in your replays by name or UID, with your record on their team and against it, and the last three matches you shared.
  - Picking a player also shows their current rank, points, ladder place and most played characters from [Statnova](https://statnova.net/), a fan-made stats site, with a link to the rest of their profile there.
  - Names nobody in your replays has are looked for in the top 50 of APAC, Europe and the Americas.
- **The top 50 of each region,** in tabs in the search popup: their place, points, rank and level, and how often you've met them.
- **Your in-game banner** (Profile tab) heads the left column in its frame, with your name and your level's badge. Your cards stay under it on every profile tab, and the two columns scroll separately.
- **Who queued together:** the scoreboard marks groups with a coloured bar in place of the team's, like Duo A, Trio B or Squad C. Replays don't record parties, so it goes by in-game friends on the same team and can miss someone.
- **Update progress:** **Update now** opens a popup that follows the download and the install, and the next start says whether it worked.

### Changed

- **The Encounters popup** is rebuilt. It opens beside the player's own banner, with both their ranks, your win rate with them, a row and a bar for each trait, and the same Statnova card behind a button.
- **Superstring and Singularity** have a starry rank bar, and Superstring's goes up to the 200 points Singularity starts at.
- **Your level** shows beside your name in the Profile header when you point at it.
- **The box under the traits chart** keeps one size whichever trait you point at.
- **Close buttons** turn red when pointed at, without the circle.

### Fixed

- **Updates that closed the app and changed nothing:** the installer gave up without a word when it found the tracker still open. It now waits for the tracker to close, shows its progress and opens the new version by itself. If it can't finish, it puts the old version back and opens that.
- **Ranked draws,** and other matches whose points couldn't be read off the screen, show the points they earned or cost, worked out from the points before and after.
- **A misread rank** is no longer shown as where a match left you.
- **Tooltips inside popups** are drawn over the popup, not blurred beneath it.
- **The season filter** (Profile tab) fits its label, and weapon names keep clear of the podium's medals.

### Note

- Your matches are read again once the first time you open 0.4.12, for the banner frames and for who queued together. It can take a few minutes, and the app stays usable while it runs.
- Looking a player up sends their UID to Statnova, one player at a time and only when you ask. Your matches and what you type aren't sent. Turn it off in **Settings → Data & storage**.

## 0.4.11: your level on the banner, hovering ranks, and both characters on every match

### New

- **Your level on the banner** (Profile tab): it's written along a glowing arc beside your name, in your theme's font and accent colour. Opening the app plays it in, and when you level up the digits roll over like an odometer, also for a level gained while the app was closed.
- **The Performance tab's header** has each player's name and level the same way, with both their ranks as emblems hovering over a ring of light. The ring is split into the rank's divisions and lit as far as they've climbed.
- **Both characters on every match:** a match row stacks the icons of everyone you played, with their names on the Matches page, and the character filter finds a match by either.
- **More filters** (Profile tab): characters by role, and weapons by type.
- **Headshot rate for every character,** also in matches where you played two.
- **Every match with a character** is listed on their page.
- **A map's page** has a bigger minimap, its modes as pills, and fights by area with your kill ranges, your weapons and the enemies you meet most.
- **A match's date and time:** point at how long ago it was played.
- **Importing replays** shows its progress in the top bar.

### Changed

- **The Profile banner** follows your theme and accent colour, has a bigger name, and drops the rank pills, the match count and your main.
- **The Pixel theme** draws the same icons as the other themes, in pixels.
- **Tooltips** come up a little sooner.
- **The Challenge rank's latest change** names the match it came from, or says a newer match isn't counted yet.
- **Rank point changes** have an up or down arrow.
- **The selection bar** (Matches page) shows the win rate on a ring and what each figure is made of.
- **The season menu** is wider, with each season's number as a pill, and the map menu has a picture of each map.
- **The all statistics drawer** slides closed.
- **The Discord status** shows the app's version on its logo until you reach the lobby, and shortens long damage numbers, like 5.7k.

### Fixed

- **Surrendered rounds** no longer show a bomb plant that never happened, and their kill feed says the match ended in a surrender.
- **The Discord status** no longer gets stuck on an old round after character select.
- **The final build's tooltip** stays inside the window.
- **The top bar's icons** keep their size in the Pixel theme, and after leaving it.

### Note

- Your matches are read again once the first time you open 0.4.11, for the surrendered rounds. It can take a few minutes, and the app stays usable while it runs.

## 0.4.10: every upgrade's numbers, a new NOVA Impact, and glass all over

### New

- **Upgrade numbers** (Economy tab): pointing at an upgrade shows every stat it changes, each with its own bar, from its base value to the upgraded one. Gun parts come from the game's data; skills, armor and stringified upgrades from the Chinese Strinova wiki.
  - Upgrades sold back show as a loss, from the upgraded value back to the base. The half-time reset is no longer called selling.
- **The final build** (Economy tab) has a row for each half, attack and defense, with the character it was bought for and the side. Pointing at an icon opens that character's build sheet for that half, with the slot you're pointing at lit.
- **A body map** on the Performance tab's header stats: where your headshots and hits land, with your misses, and a heatmap of where you take damage.
- **Outfits and weapon skins** in the Performance tab's loadout line, with the default weapon renders, and a card on hover for each in its rarity's colour.
- **New NOVA Impact emblems:** a turning yin and yang in each tier's colours, faster the higher the tier, with an orbit ring from Pulse and a corona from Radiant. Pointing at **MU** says what it stands for: Momentum Units.
- **More NOVA Impact penalties,** all rare, alongside the untraded first death: dying with a two-player lead in a round you then lose, dying in the P4 blast unless you were defusing, and being knocked out of your own plant or rescue.

### Changed

- **Tooltips** are glass, take a moment to pop in, fade in and out smoothly and glide to their new spot. They replace Windows' plain ones across the app. Graph tooltips and their hover marks glide from point to point.
- **Popups** are glass too: encounter details, head-to-head, the achievement tag and font guides, the theme picker, the profile drawer and the dropdown menus.
- **Icons across the app,** the navbar, the window buttons, achievements and the theater's statuses, are in one style, from the Game Icon Pack by Nieobie.
- **The Discord status** keeps your name, level and rank hidden while the game loads and shows the app's version, and its character icons are the current ones from the wiki.
- **Replays are read faster,** with as many at once as your PC's memory allows.
- **The top weapons podium** (Profile tab) has bigger weapon renders, with more room between them and their names.
- **The maps table** (Profile tab) centres every column but the map's name.
- **The Economy tables' headers** sit centred.
- **The theater** no longer shows hit accuracy for each round.

### Fixed

- **Spectating a friend** is no longer taken for your own match.
- **Character select** is read for as long as its names are on screen.
- **Windy Town's festival map** and **Pier Town's Halloween map** count as Windy Town and Pier Town instead of a second row of each.
- **The accuracy chart's tooltip** (Profile tab) flips to the left near the right edge, so it no longer runs off.
- **Build tooltips** close as soon as the cursor leaves the icon or the final build column, also after a click.

### Note

- Your matches are read again once the first time you open 0.4.10, for outfits and where you take damage. It can take a few minutes, and the app stays usable while it runs.

## 0.4.9: head-to-head fights, every shot in the theater, and a faster, smoother app

### New

- **Head-to-head** (Performance tab): click an opponent to see the damage each way in every round and every fight between the two, with its weapons, distance and outcome. Each fight plays on a zoomed-in piece of the map, with both players' positions, health and view cones.
- **Shots** (theater): a new map layer draws every gunshot, as a bright line to whoever it hit or a short one where the player was facing when it missed. Off by default, in the theater's layers.
- **Fire modes and scopes as icons** (theater): they sit on the gun in place of text, and pointing at them lists every mode and zoom level with the current one lit.
  - Whisperwind's explosive bolt counts up to ready on a ten-step bar.
- **Replay and spectating names:** live tracking names who you're watching. In a replay, one press of **TAB** is enough for it to learn all ten players with their K/D/A, and it follows whoever you switch to from then on.
- **Sortable Economy tables:** click any column to sort it, each team on its own, with the sorted column tinted.
- **A loading panel** in the middle of the window replaces the bar at the top, with emotes of the character you play most.
- **A welcome screen** greets new players until their first match is read. It has the steps to get a replay in, whether the game's folder was found, and a button to import the replays already there.

### Changed

- **The first seconds after opening** no longer freeze or stutter, as art, fonts and graphics are kept between launches. The first launch after updating still builds them once.
- **Scrolling** with the mouse wheel glides smoothly.
- **Live tracking** keeps reading while other windows cover the game (Windows 11), and says when it's paused because the game is minimized.
- **Characters** are recognised from the portrait at the bottom left too, so a sidearm or melee weapon in hand no longer hides who's being played.
- **Opening the tracker mid-match** works out the queue from the rounds to win, picks the same match back up after a restart, and takes nothing over from an older one.
- **Party size** on the Discord status shows 1 of 5 until your lobby has been read.
- **Ming's and Celestia's ultimates** (theater) say how much extra HP they gave in their tooltip on the map.
- **Clicking a player** on the Rounds or Replay tab's scoreboard opens their performance page.
- **Sort arrows** roll smoothly, turn over when the order flips, and sit right beside their label.
- **The weapon list** (Performance tab) shows as many rows as a team has players and scrolls for the rest.

### Fixed

- **"Ranked: Ranked"** on the Discord status now reads **Ranked: Demolition**, with the round and score that went missing with it.
- **Going back to the match list** lands on the match you opened, also after loading more.
- **Sorting a table** no longer moves the page.
- **Dragging the top bar** while the window is maximized or full screen no longer slides it off the screen's edges.
- **The round timer** is read during its last ten seconds, when it turns red.
- **Reiichi** is recognised by live tracking from the weapon in hand.
- **The NOVA Impact round popup's** labels fit in the Blueprint theme.

### Note

- Your matches are read again once the first time you open 0.4.9, for the new fire modes. It can take a few minutes, and the app stays usable while it runs.

## 0.4.8: achievement icons and rarer tiers, hit accuracy, and skill energy in the theater

### New

- **Achievement icons:** every achievement has its own icon. The match list and scoreboard show the first few as icons, and each slides open to its name when you point at it.
- **Rarer tiers:** earning an achievement again in the same match lifts it to a rarer tier, so one **3K** is common and four are mythical. **Perfect KAST** is now rare.
- **A new achievement guide:** one tab per mode, with every achievement's tiers and the estimated chance of reaching each one in a match.
- **TVP** (Team Deathmatch): the third-placed team's top player gets a tag of their own, beside MVP and SVP.
- **Hit accuracy:** the share of bullets fired that hit an enemy, for every player in the **Performance** tab, and round by round on the theater's player cards.
- **Skill energy bars** (theater): a third bar under health and armor for characters who run on energy, heat or charge, in their own colour: Audrey, Yugiri, Eika, Leona, Chiyo, Nora, Meredith, and Ming with his third awakening.
  - Leona's has a diamond for each of her five blocks, and Audrey's turns from green to yellow to red as she nears overheating.
- **Device status** (theater): a dot on the map and a line in the tooltip say whether a trap, turret or other device is idle, activated, scanned or disabled, and ones that can't be broken are marked **Indestructible**.
- **Duel lines from devices** (theater): a skill device hurting someone draws its own line to them, with the damage it has dealt.
- **Ultimate charges** (theater): Eika's and Audrey's ultimates show how many charges are left, and the kill feed counts the ones fired.

### Changed

- **The bomb panel** (theater) closes up smoothly when a plant or defuse finishes, and the defuser's avatar glides onto the bomb.
- **Ultimates that buff their caster** (theater), like Ming's and Bai Mo's, show their icon beside the avatar, and Bai Mo glitches out on the map while his is on.
- **Armor upgrades** (theater) use the game's own icon, glowing gold for heavy armor and purple for fast-regen light armor.
- **Highest values** in the Profile's stat details rank your best days for matches, wins, losses and win rate, and clicking a day opens its matches.
- **Sync and live tracking tooltips** are redrawn: replay downloads show their progress, steps and time left, and live tracking draws the screen it sees as a card over the map's art.
- **Selected achievements** stay at the top of the match list's achievement filter, so they're easy to clear.

### Fixed

- **Devices placed before a round starts** (theater) now show on the map.
- **Eika's third awakening** is no longer missed in some replays, and her **Purgatory** closes in and shows which way it was cast (theater).
- **Celestia's Astral Gate** and **Galatea's decoys** no longer count more than once in the kill feed for a single use.

### Note

- Your matches are read again once the first time you open 0.4.8, for the energy bars, device statuses and hit accuracy. It can take a few minutes, and the app stays usable while it runs.

## 0.4.7: manga and blueprint themes, the rank of every match, and a smoother app

### New

- **Manga and Blueprint themes:** Manga is a printed page, ink on paper with screentone dots, inked panels, speed lines and one red spot colour. Blueprint is a drafting grid in white ink and safety orange. Each draws its own record knot and last-20 marks. Pick one in **Settings → Appearance → Theme**.
- **Rank on every match:** the match list shows the tier each Ranked and Challenge match was played at, with a pill for the points it earned or cost.
  - The points come from the screen after the match, with live match tracking on. For Challenge, they're otherwise worked out from your next Challenge replay, and the pill is dashed.
- **More on each map:** every area under **Fights by area** shows your average kill range, your top weapon there and what killed you most.
- **A tile for each mode** on the Profile, in place of damage per round: Escort shows your push and block time one above the other, Conquest your hold time, and Team Arena and Team Deathmatch your bullets fired.
- **The last 14 days:** wins, losses, matches, win rate, round win rate, rounds and time played chart one point per day over the last 14 days in their stat details, instead of one per match.
- **Every font in one place:** the Credits page has one **Fonts** card that opens every theme's fonts, each shown in its own typeface.

### Changed

- **Updates** from the app install silently and reopen it, and the app starts faster.
- **Toasts** slide in from the right and can be swiped left or right to dismiss them.
- **The sync pill** only shows while there are replays to sync, sliding in from the right.
- **Encounters** list your top 20 teammates and opponents, up from 12.
- **Filters** on the match list have icons for season, map, character and achievements.
- **Score so far** (Rounds tab) holds the score from before the round until its replay reaches the end of the round, where the round is decided.
- **Removing an imported match** (Viewer): hover its win/loss line, which widens into the remove button.
- **Round arrows** (theater) only show when the rounds don't fit, and the rounds no longer show a scrollbar.
- **Settings** drops its status tiles, and shows the version beside **About**.
- **Maddelena's awakening** bursts fold into one kill feed row, **Reiichi's Dawn's Insight** stays where it was cast, and turning arrows turn more smoothly (theater).

### Fixed

- **Match list scrolling** is smooth again with many matches loaded.
- **Bullets fired** are now counted in Team Arena and Team Deathmatch, where they always read 0.
- **Theater stutter** in the detailed layout.
- **Theater's top bar** no longer jitters when switching layouts, and the round arrows show the same on every round.
- **The Rounds tab's scoreboard** no longer slides under the minimap on smaller windows.
- **Planted the bomb** in the kill feed no longer runs into the row's edge.

## 0.4.6: rank points after every match, half-time on your Discord status, and livelier loadouts

### New

- **Rank points after a match:** with live match tracking on, the screen after a ranked match is read for your rank, its Strinovium points and what the match earned, and the screen after a Challenge match for your division, stars and points. Both go straight to the rank badge on your Discord status.
  - The Challenge tier comes from its trophy, and the division from the numeral on it.
- **Points on the Profile:** the Ranked card fills your striped division with the Strinovium points read off the game's screen, with a chip for what your last match earned or cost, like **+21 Strinovium points last match**. The Challenge card shows the stars and points read off **Career → Challenge** or the screen after a Challenge match.
  - They're used when they're newer than your latest replay, and the card says when they were read.
  - They're kept while the game is closed.
- **Refresh button** on the Profile's rank cards: draws the card again with what the game's screen has shown since, and says what it shows now.
- **Guns Blazing** (theater): while Audrey's skill gun is in hand, it takes the primary weapon's row, with the skill's icon and the rounds left in its pool, instead of a bar of its own.
- **Reload animation** (theater): three rounds animate beside the ammo count while a gun reloads, in place of the **Reloading** text.

### Changed

- **Ammo counts** (theater): the magazine counts down shot by shot, and counts up through a reload.
- **Weapon switches** (theater): a new weapon in a row, from a switch, a buy or Guns Blazing, slides in.
- **Deployables** (theater): their health bars, and the skill gun's pool in the loadout tooltip, ease like the health bar.
- **Galatea's Wild Card** (theater) is drawn with no area, and its tooltip shows a **Global** range.

### Fixed

- **Character select** is no longer taken for the match: your Discord status says **Selecting Character** at the start and at half-time instead of a round and score, and the match carries on through half-time.
- **Awakenings** (theater): a player's awakenings now show in rounds they spawned nothing in, such as when they went down early or never used their skill.

## 0.4.5: the Range, spectating, replays and your rank points on your Discord status

### New

- **The Range** on your Discord status: **Training · Range** and **Practicing**, with your kills and damage on the character badge, like **Mara · 27K · 5726 dmg**.
- **Spectating a match:** **Spectating a Match** with the map, the round and the score, and the watched player's character and name on the badge.
  - Each player's character is remembered for the match, so it still shows when they're knocked down or not holding their primary weapon.
- **Watching a replay:** **Watching Replay** with the map, the round and the score, and the watched player's character on the badge. The line-up a replay opens with is recognised too.
- **Rank points:** open **Career → Ranked** or **Challenge** once and the rank badge shows your points, like **Neutron II (+70)** or **Bronze III (4 stars · +17)**.
  - Until then, or once a newer replay arrives, the Challenge stars and points come from your replays. Replays don't record ranked points.
- **Your name and level** come from your card in the lobby, so a level-up shows straight away instead of after your next replay.
  - Switching accounts follows the name on the card when the account is set to follow automatically. An account with no replays yet shows its own name and level.
- **Character from your weapon:** when character select doesn't read your character's name, the signature weapon in your hands names it, in the Range or a match's buy phase.
- **Picks up after a restart:** restarting the tracker while the game runs keeps your status, queue, party size, character and rank points, and the Discord timer keeps counting from when the game started.

### Changed

- **Rank badge:** shows the division and its points without the queue's name in front, like **Neutron II (+70)**.
- **Training** shows on its own, whichever queue tab you opened the Range from.
- **Party size** changes only once they hold for two frames, so the queue's start doesn't flash a full party.

### Fixed

- **Party size:** the friends panel and the chat box no longer count as players in your party.
- **Spectating someone's match** no longer shows as your own match, and no longer takes the watched player's character as yours.
- **Your own match** stays your match when you're knocked out and watching your team.
- **The Range** no longer shows **Loading**.
- **Replays** keep the map from their loading screen.
- **Your level and rank points** no longer fall back to an older value when the lobby misreads a letter of your name.

## 0.4.4: status icons, effect and loadout tooltips, and Withered HP

### New

- **Status icons** (theater): each player card shows a row of icon pills for every buff and debuff the player had that round, lined up from the right.
  - A pill opens to show its timer and closes again in the last second. It dims when the effect runs out and lights up if the player gets it again.
  - Green for buffs, the warning colour for debuffs, and the bomb colour while planting.
  - Always-on passives, such as Eika's healing, show **∞** instead of a timer.
- **Effects tooltip:** click a player's status icons for a list of their active effects, three at a time.
  - Each one shows its skill or awakening icon, its name, what it does, the character who applied it and its timer.
  - It slides out beside the card and closes by itself when the effects run out. **Esc** also closes it.
- **Loadout tooltip:** click the skill, ultimate and melee icons on a player card.
  - **Skill:** a short description and its cooldown.
  - **Ultimate:** points as diamonds, or a meter with totals like **4.32k** in full-match modes.
  - **Audrey:** her skill gun's rounds.
  - **Melee:** damage by body part, as four bars.
  - **Throwables:** your grenades, with the one in hand marked.
- **Cooldown sweep:** the skill and ultimate icons on player cards fill back in clockwise while they recharge.
- **Withered HP:** the health bar shows the HP Withered has taken in crimson, and fills back in as it recovers.
- **Armor icons:** a purple or gold armor icon beside each player's armor value.
- **Knock-downs** show who knocked the player down.
- **Stacked avatars:** on scoreboards, a player who swapped characters between halves shows both, one in front of the other. Character filters work as before.
- **Sync progress:** hover the sync pill while replays parse or wiki data downloads to see progress, time taken and time left.

### Changed

- **Player colours** in the theater's multi-colour view are more varied, so players are easier to tell apart.
- **Callouts** switch on from a button in the map's control panel, in the theater and on the Maps page.
- **Wider pages:** panels stretch further across large windows.
- **Aesthetic theme:** the theater's round result buttons and health bars use the team colours.
- **Futuristic theme:** the planted bomb is neon orange until its last 10 seconds turn it red.
- **Pixel theme:** the encounter traits chart and the theater's map controls have square, pixel-style edges.
- **Credits:** a new avatar, and links to the renamed GitHub account, **morimelon**.

### Fixed

- **Withered's timer** now runs until the HP is fully recovered.
- **Mara's skill cooldown** now shows.
- **Status timers** no longer make the icon row shift and wrap as they count down.
- **Sync** no longer stops on a replay it can't read. It skips that replay and carries on.

### Note

- Your matches are read again once the first time you open 0.4.4, for the status icons and Withered HP. It can take a few minutes, and the app stays usable while it runs.

## 0.4.3: a reworked Rounds tab, buffs and debuffs, and faster matches

### New

- **Rounds tab, reworked:** the scoreboard on the left, the map in the middle and the kill feed on the right.
  - A round strip with each round's result, and a gap where the teams swap sides.
  - Previous and next buttons, the round's result and how long was left on the clock.
  - A **This round / Match so far** switch: kills, knock-downs, deaths, assists, damage and combat score for the round alone, or added up from round 1, with the score so far.
- **Sortable scoreboard:** click any column on the Rounds or Replay tab. While the map plays, rows slide past each other as players overtake. **Match so far** starts sorted by damage.
- **Live combat score:** the CS column follows the map as the round plays, to one decimal.
- **Health and armor tanks:** each player's status pill fills with their health and armor like liquid in a glass tank, gold while knocked down and empty when dead.
- **Round clock:** click the score panel and a clock rises between the scores. It holds at 2:00 until the barrier drops, then counts down. When the bomb is planted it closes and reopens on the 50 second fuse. It turns red with hundredths for the round's last 15 seconds and the bomb's last 10.
- **Minimap:** grenades and skills with their areas, the bomb carrier's badge and the blast show on the Rounds and Replay map. Avatars are smaller, and **1x / 2x** buttons sit beside the callouts switch.
- **Buffs and debuffs** (theater): every character's skills now show on the player cards.
  - In green: **Armor Recovery**, **Fire Rate Up**, **Weapon Usability Up**, **Speed Up**, **DMG Up**, **DMG Reduction**, **Temp Armor**, **Max HP Up**, **Max Armor Up**, **Levitating** and **Rebirth**.
  - In the warning colour: **Withered**, **Vulnerable**, **Slipping**, **Stunned**, **Disoriented**, **Burning**, **Corroded**, **Armor Drain**, **Fire Rate Down**, **Weapon Usability Down**, **Inaccurate**, **Tracked**, **Hunted**, **Flashed** and **Perception Down**.
  - Hover a pill for the skill behind it, what it does and who applied it, such as *Withered · Sandstorm (5 HP/s drained, recovered afterwards) · from Sandy*.
- **Loading card:** opening a match, or a tab that takes a moment, shows what's loading.

### Changed

- **Replay tab** (Team Arena, Team Deathmatch, Escort, Conquest): the same layout as the Rounds tab, with the final score in the header and the live team score under the map.
- **Numbers count up** as the map plays, like the theater's.
- **Theater bomb panel:** in every theme it follows the bomb's colour while it ticks, and turns red for the last 10 seconds.
- **Discord status:** hovering the logo shows your name and level, and the character badge reads **6K/4D/2A** so it's clear which number is which.
- **Faster tab switching:** a match's data is kept while you switch tabs, and its replay data loads in the background, so Rounds and Replay open without waiting.

### Fixed

- **Statuses that were missed:** Mara's Grim Reaper silence, Maddelena's string-block, Kanami's Showtime stun and flashbangs now show. Cielle's charge shows as **Stunned** instead of String-blocked.
- **The end of a round** no longer clears the map: grenades and skills still placed when the round ends stay on the map and in the theater.

### Note

- Your matches are read again once the first time you open 0.4.3, for the buff and debuff pills and the live combat score. It can take a few minutes, and the app stays usable while it runs.

## 0.4.2: Conquest, the Pixel theme and replay tables that follow the map

### New

- **Conquest:**
  - Zones on the theater map: every zone's area, the open one coloured by the team holding it and the next one pulsing, each with a numbered marker and a hover card.
  - The theater header shows the zone in play, both teams' progress to 200 points and the no-score clock. A box in the map's corner counts down to the zone closing or the next one opening.
  - Hold time on player cards, in the scoreboard and in the profile's game stats.
  - A **Zone control** card on the scoreboard: each team's progress, and every zone with the points each team took there.
  - Achievement tags: **Anchor**, **Lockdown** and **Zone breaker**. Streaks and the other Team Deathmatch, Team Arena and Escort tags apply too.
- **Pixel theme:** an 80s arcade on VHS. Pixel fonts, 16x16 pixel icons, a pixel-art Season 26SP6 wallpaper, scanlines, a VHS tracking band, and a fire with rising embers at the end of each page.
- **Theme picker:** Settings > Appearance shows the theme you use. Click it to see every theme with a preview.
- **Replay and Rounds tables follow the map:** kills, deaths, assists, damage, score and player status (alive, knocked down, dead) update as the map plays or you scrub, and end on the recorded totals. This works in every mode, Demolition included.
- **Whole-match damage** (Team Arena, Team Deathmatch, Escort, Conquest): the Performance tab shows damage each way with every opponent, and by weapon or skill.
- **Sortable profile tables:** sort Characters, Weapons and Maps by any column.
- **Sync progress:** the sync pill fills up as replays are read, and the app's taskbar button shows the same progress.
- **Push, block and hold time:** totals for Escort and Conquest in the profile's game stats.

### Changed

- **Team colours per theme:** Aesthetic, Futuristic and Pixel each have their own team colours (dusty blue and ochre, violet and amber, cyan and orange), used for wins and losses, bars, duels and the economy chart too. Standard keeps green and red.
- **Demolition modes** share one filter chip that switches between Demolition, Challenge and Ranked, and remembers your pick.
- **Discord status:** in any mode other than Demolition, a match shows **In Game** instead of a round and score.
- **Profile:** shows your last 15 matches, and its mode and season filters carry over to the Matches page.
- **Map pool:** Port Euler and Cosmite no longer list Ranked, the Demolition tutorial is listed on Area 88, and Euler Night Harbor and Ghannak are listed as Outbreak maps. Matches you've already played keep their mode.
- **Performance tab:** KAST and headshot rate show one decimal, and first kills are gone from its header.
- **Top weapons and characters:** the podium shows total damage, and keeps all three places, dimming the empty ones.
- **Top weapons** highlights the body zone hit most, not always the head.
- **Replay tab:** opens without waiting for the whole match to load, and the callouts switch sits on the map.

### Fixed

- **Character cards** keep their stats on one line, so every name sits at the same height.
- **Uncommon tags** no longer wrap onto two lines in the Aesthetic and Futuristic themes.
- **Round counts** say "1 round" instead of "1 rounds".
- **The scoreboard's sorted column** stays highlighted through your own row and the row you hover.

### Note

- Your matches are read again once the first time you open 0.4.2, for Conquest and the tables that follow the map. It can take a few minutes, and the app stays usable while it runs.

## 0.4.1: Lawine's Stealth Master, character names and steadier panels

### New

- **Lawine's Stealth Master** (theater): its 50 m by 6 m strip shows on the map, running from where she cast it in the direction she faced. Her avatar fades while she's inside it.

### Changed

- **Character select** (Discord status): short Japanese names are read more reliably, including Mara's, Nora's, Ming's and Nobunaga's.

### Fixed

- **Startup:** an empty or damaged settings file no longer stops the app from opening. Settings are now saved in a way that can't leave one behind, and the last good copy is kept as a backup.
- **Panels:** cards that lift when hovered no longer jiggle with the pointer near their edges or corners.

### Note

- Your matches are read again once the first time you open 0.4.1, for Lawine's ultimate. It can take a few minutes, and the app stays usable while it runs.

## 0.4.0: themes, light mode, the replay viewer and Escort

### New

- **Light and dark modes:** switch with the sun and moon button in the top bar, or choose **System**, **Dark** or **Light** in Settings > Appearance. System follows Windows' app mode. The theater and maps stay dark either way.
- **Aesthetic and Futuristic themes:** two custom themes in Settings > Appearance, each with its own colours, accent, background and fonts, Japanese text included:
  - **Aesthetic:** warm cream with dusty rose and sage, serif titles and rounded text, over the Teatime Delight wallpaper.
  - **Futuristic:** near-black glass with neon cyan and magenta, Orbitron titles and a faint HUD grid, over the Galactic Express wallpaper.
- **Season 26SP6 · String Sea Starsong:** the new season is in the season filters, and its key art is a new background.
- **Season rank reset:** after a new season starts, your ranked rank shows 5 divisions lower and your challenge rank is cleared, as the game does. Your next replay from the new season shows your exact rank.
- **Replay viewer:** a new **Viewer** tab opens anyone's replays. Pick one or more .replay files, or .zip archives holding them:
  - They're kept in their own folder and database, apart from your matches and stats.
  - They get the same match pages, theater and filters as your own matches.
  - Your accounts are tagged **You**. A match none of your accounts played is seen from whoever recorded it, with the teams named by letter.
  - Renamed files get their real names back from the replay itself.
- **Escort:**
  - The vehicle and its route on the map, with a hover card.
  - Checkpoints in the theater header, and a box when the vehicle nears the next one.
  - Push and block clocks on player cards and in the scoreboard.
  - Replays start after the prep time.
- **Kill streaks** (Team Deathmatch, Team Arena and Escort): a burning flame before the name from 3 kills back-to-back. It's red at 3, orange at 4 and blue from 5, and turns into an iridescent **Wildfire** flame from 7.
- **Achievement tags for Team Deathmatch, Team Arena and Escort:** flame streaks, Survivor, Untouchable, Comeback, Engine, Gatekeeper, Rollback, Team wipe and more, under a new **Uncommon** tier in dark lime.
- **Theater:**
  - Every player card shows their ping.
  - Each gun shows its damage to head, torso and legs, climbing as the round plays. Click a gun to see the split.
  - Bomb plants show as they happen, with failed and interrupted attempts counted.
  - In modes where the dead come back, they show a respawn countdown.
  - Fuchsia's Second Wind gets a self-revive countdown, and her A2 shows like other awakenings.
  - Character swaps in Team Deathmatch, Team Arena and Escort switch avatars live, and list in the order played.
  - Skills get their own Multi or Team colour toggle.

### Changed

- **Encounter modal:** rebuilt over the player's avatar, with its panels in two columns.
- **Theater player cards:** an embed-style colour stripe instead of the dot, the **You** tag on the avatar, kill distances to one decimal, and smaller weapon names.
- **Faster:** replays are read about a fifth faster with the same results, and the profile and match list are cached.
- **Window:** opens larger so the tab icons show, sized to fit your screen.
- **Modes without knock-downs** (Team Deathmatch, Team Arena and Escort) no longer show KO columns.

### Fixed

- **Escort:** per-character stats no longer read zero, and the end-of-match reset no longer changes a player's character order.
- **Player names:** decorations no font can draw, which showed as boxes, are removed.
- **Top bar:** on narrower windows the close button no longer slips out of view.

### Note

- Your matches are read again once the first time you open 0.4.0, for Escort and the new theater details. It can take a few minutes, and the app stays usable while it runs.

## 0.3.2: a new look, richer map pages and Lilith

### New

- **Lilith:** the Crystalline joins the character list, marked as an **Outbreak character**. Her page has her skills, her Whip's damage, her health and armor by level, and her voice cast.
- **Map tools:** map pages get the theater's zoom, pan and rotate.
- **New map layers:** alongside kills and deaths, you can now show:
  - **Ability uses:** where you stood when you used your skills, ultimates included.
  - **Throwables:** where every kind landed, from bought grenades to each character's own tactical.
  - **Plants and defuses:** where you did them.
- **Map dot tooltips:** hover a dot to see the character, what happened, the kind of match (Demolition, Demolition Ranked, Team Deathmatch and so on), the date, the round and the time.
- **More on map pages:** a description of each map, your attack and defense records, and your fight ranges.
- **Weapon damage tables:** character pages show each weapon's damage at set ranges, beside its art.
- **Voice cast:** each actor has a flag for their language, a link to their page where one could be confirmed, and their name in Japanese or Chinese script.
- **Trades and Flanks** (theater): two new map layers.

### Changed

- **Profile banner:** redesigned as an operator file, with your stats on a string and your avatar fading into the banner.
- **Overview panel:** a win-loss tension line and its own set of icons.
- **Character list and pages:** reworked in the same style, with a shorter dossier, skills and awakenings in even rows, and skill values tagged with icons, units and a colour for each kind.
- **Portraits:** every character is framed to the same size with their head at the same height.
- **Map pages and Profile tabs:** map pages are reworked in the same style, and the Characters, Weapons and Maps tabs on your profile are restyled to match.
- **Settings:** reworked with a side menu and setting tiles.
- **Credits and loading screen:** both reworked. The loading screen has a turning logo and a string that shows real progress.
- **Taskbar:** clicking the app on the taskbar while it's open now minimizes it with the normal Windows animation.
- **Theater:**
  - HP and armor bars ease the way the damage numbers do.
  - The in-hand arrow only makes room on the held weapon, and slides between rows.
  - The map pill is darkened all the way to its edges.
  - The bomb popup stays up after the round ends.
  - The planted bomb flashes on the map with no circle behind it.
- **Rounds tab:** the kill feed scrolls.

### Fixed

- **Match list:** Team Arena and Team Deathmatch rows left an empty gap where NOVA Impact would be, which pushed the details onto extra lines. The map, details and score now use that space.
- **Weapons tab:** weapons with no hits no longer draw grey blocks.

### Note

- Character data and portraits refresh once the first time you open 0.3.2, which can take a few minutes. Your matches aren't read again.

## 0.3.1: Team Arena and Team Deathmatch get their own match pages

### New

- **Team Arena and Team Deathmatch pages:** these modes have no rounds or credits, so their match page now fits how they play. **Equipment** and **Replay** take the place of Economy and Rounds, and the columns, pages and panels that only make sense with rounds or a bomb are gone.
- **Equipment tab:** every player's final upgrades, then each change with its time: the build picked at spawn, swaps during the match, and changes made in the warmup.
- **Replay tab:** the whole match as one playback, with the final results, the full kill feed and the minimap. Open it in the theater for the full view:
  - **Live score:** the team scores tick up in the header as the replay plays.
  - **Live cards:** each player's kills, deaths, damage and upgrades update as the match goes on.
  - **Respawns:** death marks fade after 10 seconds and trails restart at each respawn, so the map stays readable for the whole match.
- **Teams A, B and C:** Team Deathmatch's three teams of five each get their own scoreboard section and score, with the second enemy team in its own colour. The match list, match header, theater, Performance and Duels tabs all follow them.
- **Bot detection:** players the replay flags as bots get a **Bot** tag, and the match list and match header count them. They're left out of *people you play with and against*. Rank averages use real players, and a team of only bots averages the bots' ranks.
- **Scope zoom** (theater): a tiny pill on the primary weapon's art shows its zoom while that player is scoped in. Weapons that switch zoom show their range with the current level lit, like Dawn at 1.5–2.5×, Champion and Calibrator at 1.25–2×, and Finale and Quasar at 2.5–4× with their High-zoom scope upgrade.
- **Fire modes** (theater): a pill beside it shows the current mode on weapons that have more than one, like Polaris (Auto or 3-burst), Judge and Maple Resonance (Auto or Semi), or Rainveil's 5-burst upgrade. Replays record each press of the switch key but not its result, so zoom and fire mode follow the presses since that player last spawned.

### Changed

- **Match list:** Team Arena and Team Deathmatch rows show your damage and headshot rate instead of ADR and KAST, how many players were bots, and no NOVA Impact. Team Deathmatch rows show all three team scores.
- **Scoreboard:** Team Arena and Team Deathmatch show the Combat stats that apply to them, without the Skill and Synergy pages.
- **Performance tab:** Team Deathmatch's player picker has a VS between each of the three teams.
- **Damage numbers** (theater): floating numbers, duel totals and the damage on team cards count up smoothly, and read exactly when paused.
- **Bomb panel** (theater): one bar fills over the fuse and a running defuse takes it over. Defused and Detonated now look the same, with the result beside the bomb icon and the defuser's avatar on it after a defuse.
- **Distance travelled** (theater): switches to kilometres past 1000 m.
- **Ultimates** (theater): Team Deathmatch has none, so player cards show only the active skill.
- **Theater footer:** the keyboard hints and map legend share one line, and the legend drops keys that don't apply to the mode.
- **Smoother theater:** playback only touches the feed rows, death marks and skill markers that changed, so a whole match plays as smoothly as a round.

### Fixed

- **Warmup kills:** Team Deathmatch's warmup was counted in kills, deaths and damage breakdowns. Totals now match the in-game scoreboard, and Team Arena and Team Deathmatch replays start when play goes live.
- **Day totals:** ADR and delta per round divided damage from Team Arena and Team Deathmatch by Demolition rounds only, which inflated them. They now use matches with rounds, and days without any show total damage and delta.
- **Discord status:** a Team Deathmatch result could show the wrong score. It now shows your team's score against the best other team.

### Note

- Your archived matches are read again after updating, so bots, teams, equipment and scope timings fill in for older matches too. This takes a few minutes the first time you open 0.3.1.

## 0.3.0: a scoreboard like the game's and a theater camera

### New

- **Scoreboard pages:** the scoreboard now has **Combat**, **Skill** and **Synergy** pages, like the game's own post-match screen.
  - **Combat:** the stats you know, with the score shown to two decimals as the game keeps it.
  - **Skill:** skill points, tactical and E uses, ultimates, damage dealt with character skills, and health and armor restored to teammates.
  - **Synergy:** synergy points, damage taken as the game counts it, plants, defuses and teammates rescued.
- **Halves:** buttons above the scoreboard switch between the **Full game**, the **1st half**, the **2nd half** and **Overtime**. Each shows your team's result in it and whether you were on attack or defense. Kills, damage, KAST, first kills, the game's scores and NOVA Impact all follow the half you pick, and so do the characters beside each name.
- **Open a player from the scoreboard:** click any row to jump to that player on the Performance tab.
- **Follow camera** (round theater): press **F** or the new button, and the map glides after the pinned player, or after you when no one is pinned. It snaps straight to them when you seek.
- **Map rotation** (round theater): turn the map a quarter at a time with **[** and **]**, and press **N** or click the compass to bring north back up. The map swings round smoothly instead of jumping.
- **Defuse progress:** the bomb panel shows the defuser, a progress bar and the seconds left. A defuse that stops part-way stays up with how far it got.
- **Fragrans' Aroma Surge:** fields now show their mode, **HP recovery** or **Speed boost**.
- **Backgrounds:** pick an app wallpaper in **Settings → Appearance**: the default, **Global Promotional** or **Season 26SP4**, both from the Strinova Wiki, under a dark wash so pages stay readable.

### Changed

- **Skill areas:** a skill's area now grows with the range upgrade its caster bought that round, like Fragrans' Aroma Surge. Hover the area to see the upgrade.
- **Copies of one skill:** several of the same object, like Mirage clones or Pawtectors, share one segmented health bar on the player card.
- **Zoom:** the theater's zoom slider moves evenly from 1× to 8×, and the map controls are grouped into zoom, rotation and camera.
- **Full screen:** the theater in full screen now covers always-on-top desktop widgets too, but only while it's the active window. Switching to another app drops it back behind.
- **Duels tab:** headline match-ups face off over a split bar, and the head-to-head grid uses tiles coloured by the net result, with totals for every player.
- **Economy tab:** each player's build shows as fixed upgrade slots (weapon, skills, defense), with this round's buys highlighted and A or B on each slot. Credits read as start → end with what was spent and earned, and the chart lines are smoother.
- **Performance tab:** *Versus opponents* shows kills and deaths as a tug bar, *Characters played* gets character art and ADR, and damage against each opponent is one dealt / received bar.
- **Spectators:** the spectator popup draws each person's watching sessions on a timeline of the replay.
- **NOVA Impact:** the card splits momentum into one bar by category, draws round impact as columns above and below zero, and has its own icon for every kind of play.
- **Icons:** the match tabs and the minimap legend have new icons that match the map's own markers.
- **Faster pages:** the profile page is kept between visits and only rebuilt when your matches, filters or game data change. Round theater playback redraws only the parts of a player card that changed, so it runs smoother.

### Fixed

- **Ammo glitches:** a replay glitch could briefly move rounds from the reserve into the magazine and back, which showed as a fake reload and could inflate the magazine size. These are now ignored.
- **Missing reloads:** a gun far from the player who recorded the replay could skip its reload entirely, so the magazine just jumped up. These reloads now show, timed like that gun's usual reload.
- **Kill causes:** a knocked player who bled out was listed as killed by *other*. The kill now goes to whatever knocked them down.

### Note

- Your archived matches are read again after updating, so the Skill and Synergy pages, halves and rescues fill in for older matches too. This takes a few minutes the first time you open 0.3.0.

## 0.2.3: round theater upgrades and in-app updates

### New

- **In-app updates:** the tracker checks for new versions when it starts and every few hours, and shows a reminder when one is out. Click **Update now** on the reminder, or go to **Settings → Updates**, to download it inside the app. The installer then opens by itself, with no trip to GitHub.
  - **Safe downloads:** each installer is checked against the SHA-256 checksum published on its release before it runs, and only comes from GitHub's own download servers.
  - **Settings → Updates:** shows your version, **Check now** and the release notes. Turn reminders off, or have new versions download in the background so installing takes one click. Installing always asks first.
- **Damage numbers** (round theater, off by default): numbers float up beside each player as it happens. Red is HP lost, blue is armor lost, green is healing and pink is a shield gained, like Celestia's temporary armor. Quick hits of one kind add up in one number that counts up.
- **Duels** (round theater, off by default): a line joins two enemies trading damage, in both players' colours, with each side's total for that fight in the middle. The side that just landed a hit flashes, and the line fades a few seconds after the shooting stops.
- **Player cards in the round theater:**
  - **Magazine size:** ammo reads like `30(30) / 220`, with the magazine size in small print. It goes up when a player buys a bigger magazine.
  - **Gun in hand:** a small arrow marks the gun the player is holding.
  - **Melee:** each player's melee weapon now has a pill next to their grenades and skills, up to five pills in all.
  - **In hand:** a grenade, skill or melee weapon lights up while the player holds it, aims it or has just used it, like aiming Celestia's Guardian Star.
  - **Elevation:** a new pill under the distance travelled shows how high a player is, from `0 lv` (the lowest floor anyone stood on that match) to `12 lv` (the highest point anyone reached).
  - **Knocked down:** a red pill counts down the 15 seconds a knocked player has before they're eliminated. It hides while a teammate revives them, since the game pauses the clock, and picks up where it left off if the revive fails.
  - **Name dot:** a glowing dot in the player's map colour sits before their name. Knocked and dead now show as icons.
- **View cones flash:** with view cones on, a player's cone flashes white whenever they fire or swing a melee weapon.
- **Audrey's Onslaught:** with her third awakening, Audrey's Champion never reloads, so her ammo shows as one number that counts down, like `450`.

### Changed

- **Player colours:** the gun arrow, the in-hand highlights, the movement icons and the name dot follow each player's map colour, so they match **Multi-colored** trajectories too.
- **Trajectory colours:** switching between Multi-colored and Team-colored in the theater now lasts for that session, without changing your saved setting or showing a notification.
- **Upgrades and loadout:** a player's upgrade counts and their grenades and skills now fit on one row, and the cooldown timer sits neatly under its skill icon.
- **Round result icons:** the elimination, defuse, time-expired and detonation icons share one badge design.
- **Hovering players:** hovering a player on the theater map now always shows their card. A skill that follows the player keeps its own tooltip on its small icon beside the player.
- **Kill feed weapons:** secondary weapons, melee weapons and grenades now point at the victim like primary weapons do.

### Fixed

- **Reload timers:** *Reloading* showed without its countdown after a game update. Every gun shows the time left again, and *Reloading* ends when the magazine is full instead of lasting until the next shot.
- **Missing reloads:** back-to-back reloads were read as one, so many mid-match reloads didn't show. Every magazine change now shows.
- **Shooting while reloading:** a player's shooting icon could stay lit while they reloaded.
- **Outdated round data:** opening a match while the tracker was still reading replays could keep showing older data until you restarted. The theater now refreshes when reading finishes.
- **Melee weapons:** only players who swung their melee weapon showed it. Every player's melee weapon now shows.
- **Distance travelled:** long distances were cut off in their pill.

### Note

- Your archived matches are read again after updating, so reload times, elevation and melee weapons fill in for older matches too. This takes a few minutes the first time you open 0.2.3.

## 0.2.2: player details and a new look

### New

- **Player details:** click anyone on the Encounters tab to open a popup with a spider chart of seven traits.
  - **Traits:** Synergy (or Rivalry for opponents), Firepower, Survival, Entry, Consistency, Assistance and Cooperation. Each is a percentile against the other players in your selection, so 50 is the middle. Hover a trait to see the number behind it.
  - **Stats:** their K/D, KDA, ADR, average score, KAST, headshot rate and more, your record with or against them, their most played characters and your recent shared matches.
- **Weapon links:** clicking a signature weapon on the Weapons tab opens its character's page.

### Changed

- **Encounters:** players are now cards with their full banner fading out at the bottom, like the character pages.
- **Mode names:** Challenge matches now read *Demolition*, since Challenge has several modes. Ranked matches read *Demolition* with a small *Ranked* tag beside it.
- **Top characters:** the top 3 portraits are bigger and zoomed in, with a glowing halo on hover.
- **Navigation:** the top bar has animated icons, with Settings moved to a gear on the right. The profile tabs now spread across the page with their own icons.

### Fixed

- **Encounters filters:** the mode and season buttons did nothing on this tab. They now filter the players shown.
- **Discord map names:** one misread zone name could hide the map for a whole match or show the wrong one, which affected maps like Lebrun City. Zones now take a vote, and a wrong guess can correct itself during the match.
- **Discord characters:** a character whose name couldn't be read before the match can now be learned from that match's replay, so it shows from then on. A new skin no longer clears your character at the start of a match.
- **Discord updates:** a one-character misread map name could make Discord reject the whole status update. Character icons are also scaled down before Discord loads them, since some were over 1 MB.
- **Challenge points:** *latest change* showed 0 after a Ranked match, and now shows your last real change. Replays save your score from when a match starts, so a Challenge match's result only appears with your next replay. The Challenge card now says when your last match hasn't been counted yet.
- **Match page header:** the *Ranked* tag ran under the map name. The mode now sits above the map.
- **Rank progress animation:** the glow on the star and division panels cut off partway and restarted. It now crosses the panel in one smooth sweep. The *At peak* badge's shimmer had a similar jump.

## 0.2.1: map names on Discord and round viewer icons

### Fixed

- **Discord map names:** live match tracking now reads the map on more loading, character select and results screens. Area 88 never showed on your status before, and other maps were missed now and then. Short titles like Area 88's are matched even when they're partly misread.
- **Dormitory status:** going back to the dormitory after a match no longer shows *Loading* with the map set to *DORMITORY*.
- **Round viewer icons:** skill and grenade markers showed only a letter if you opened a match before the game data finished downloading. They now get their icons as soon as the download finishes, with no restart.
- **Game data download:** images that fail to download (network errors, rate limits) are now listed in the finish message and fetched again the next time you start the tracker. Before, they were skipped silently and their icons stayed blank.

### Changed

- **First launch:** the tracker downloads character, map and item data from the Strinova Wiki by itself the first time you open it. You no longer have to start it by hand. Icons, map art and Discord map names all need this data.

## 0.2.0: Discord status and live match tracking

### New

- **Discord Rich Presence:** works out of the box, with no setup. Your status shows *Playing Strinova* with the Strinova Tracker logo and a **Get Strinova Tracker** button for your friends.
  - **Details:** queue, mode and map in English, e.g. *Ranked: Demolition · Ocarnus*.
  - **State:** *Launching...*, *In Lobby*, *In Queue*, *Selecting Character*, *Locked In*, *Loading*, then the round and score in a match (*Round 6 · 3–2*) or *Watching Replay*, plus your party size *(1 of 5)*.
  - **Badge:** your character's icon during a match or replay (hover for K/D/A and damage score), or your rank otherwise. Hover the map logo to see the map.
  - **Timer:** time in the lobby, in queue (taken from the game's queue timer) or in the match.
  - Hover the game status in the tracker's top bar to preview the card.
- **Live match tracking (experimental, off by default):** turn it on in **Settings → Tracking**. While the game is in front, the tracker takes a screenshot of the game window about every 1.5 seconds, the same capture PrintScreen makes, and reads the lobby, character select, versus, loading, match, results and replay screens. It works in every client language.
  - Your character comes from character select or the versus screen. After that, the tracker learns your scoreboard icon, so it still knows a character swap at half-time.
  - The map comes from character select or the loading screen. If you missed both, it uses the zone names above the minimap.
  - The game has to run in borderless or windowed mode at a 16:9 resolution. Exclusive full screen can't be captured.
- **Close to tray:** closing the window keeps the tracker and your Discord status running in the system tray. Quit from the tray icon or **Settings → About**, or turn this off in **Settings → General**. Starting with Windows now starts in the tray.
- **Encounters avatars:** each player on the Encounters tab shows their latest in-game avatar.

### Fixed

- **Portrait alignment:** Eika's portrait now lines up with the other characters' heads, where before her flame horns pushed it down. Your existing character crops are remade the first time you start 0.2.0.
- **Performance tab:** overtime rounds are counted apart from regulation in the per-character portraits, since characters swap every overtime round.
- **Discord map:** the map stays on your status through half-time.

## 0.1.0: first public release

The first public build of Strinova Tracker.

- **Profile:** current and peak Ranked and Challenge ranks on whole-ladder strips, career stats, accuracy, top characters, maps and weapons, and the people you play with and against.
- **Rank progress:** Challenge star progress with points to the next division. Ranked shows your exact place on the division ladder.
- **Match history:** grouped by day, with filters for mode, map, character and achievements.
- **Match page:** scoreboard, performance, economy, rounds and duels, with match achievements.
- **Round theater:** 2D minimap playback with positions, vitals, weapons, utility areas, bomb state and the kill feed.
- **Maps and characters:** minimaps with callouts, kill and death heatmaps, and wiki data.
- **NOVA Impact (experimental, off by default):** per-round impact scores with animated tier emblems.
- **Replay archive:** keeps every replay before the game deletes it, and downloads your listed replays.
