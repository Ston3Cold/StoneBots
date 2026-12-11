# StoneBots: AvP Classic 2000 Edition

Bots and dedicated servers for **Aliens versus Predator Classic 2000** on Steam.

- Play against up to **7 bots**, as marines, predators, aliens or all three, in every multiplayer mode.
- The bots **learn** which tactics work, and get better the more they play.
- **Host a game** with bots in one click, or run a **dedicated server** that hosts and rotates maps on its own.
- A **launcher** sets it all up and shows every AvP Classic 2000 game open on Steam.

Part of [StoneBots](https://github.com/Ston3Cold/StoneBots), bots for games that never had them.

**[Download the latest release](https://github.com/Ston3Cold/StoneBots/releases?q=avp&expanded=true)** · [Report a problem or suggest something](https://github.com/Ston3Cold/StoneBots/issues) · [AvP Discord](https://discord.gg/VdYakXuXJv)

---

## Contents

1. [Before you start](#before-you-start)
2. [Installing](#installing)
3. [The golden rule: starting the game](#the-golden-rule-starting-the-game)
4. [The launcher, tab by tab](#the-launcher-tab-by-tab)
5. [How the bots learn, and when to reset them](#how-the-bots-learn-and-when-to-reset-them)
6. [Balance](#balance)
7. [In-game keys](#in-game-keys)
8. [Running a dedicated server](#running-a-dedicated-server)
9. [Playing with people who don't have StoneBots](#playing-with-people-who-dont-have-stonebots)
10. [Limitations](#limitations)
11. [Troubleshooting](#troubleshooting)
12. [Updating and uninstalling](#updating-and-uninstalling)
13. [Feedback and community](#feedback-and-community)

---

## Before you start

You need:

- **Aliens versus Predator Classic 2000 on Steam.** The GOG version isn't supported, and there's no crossplay between Steam and GOG.
- **Windows 10 or 11.**
- **A profile in the game.** Start the game once on its own (without StoneBots), make a profile, and quit. StoneBots picks your existing profile when it starts a game, so it can't run without one.

## Installing

1. **Download** `StoneBots-AvP-Classic-2000-<version>.zip` from the [releases page](https://github.com/Ston3Cold/StoneBots/releases?q=avp&expanded=true).
2. **Extract** the zip to any folder you like (for example `Documents\StoneBots`). Keep everything in that folder together.
3. **Run `StoneBots.exe`.** It finds the game in your Steam library. If it can't, it asks you where the game is.
4. At the bottom of the window, click **Install the mod**. This copies one file, `XINPUT1_3.dll`, into the game's `bin` folder. The game's own files aren't changed.
5. On the **Deploy** tab, pick how you want to play, and click the big button.

**Without the launcher:** copy `mod\XINPUT1_3.dll` from the zip into the game's `bin` folder yourself, usually
`C:\Program Files (x86)\Steam\steamapps\common\Aliens versus Predator Classic\bin`.
Start the game as usual. StoneBots writes `StoneBots.ini` in that folder, with every setting explained. You can then add bots in any game you host with **F6**.

## The golden rule: starting the game

When you **host** a game or **join** one from the launcher:

1. The game's own little launcher appears: choose **Steam**.
2. **Skip the intro** (press a key or click once).
3. **Then don't press anything** until you're in the game.

StoneBots works through the menus for you: it picks your profile, sets up the game, and hosts or joins it. Clicking or pressing keys while it does this can send the menus somewhere it doesn't expect. If that happens, close the game and start again from the launcher.

## The launcher, tab by tab

Changes are saved straight away, and apply the next time a game starts. The **status bar** at the bottom shows where the game is, whether the mod is installed (and which version), and whether the game is running.

The **motion tracker** at the top right shows how many people are playing AvP Classic 2000 on Steam right now. Under it, and as blips on the tracker, is the number of games open in the server list. Click the tracker to check again.

### Deploy

Choose how to start the game. The **Briefing** sums up what will happen.

- **Listen server.** Host a game with StoneBots, for you and others with the mod to play together, with and against bots. The game starts, hosts by itself, and the bots join a few seconds into the level. When a map ends, the next one in your rotation starts by itself.
- **Dedicated server.** A headless server: it draws nothing, plays no sound, hosts by itself and rotates maps, with a console window for commands. Everyone, with or without StoneBots, sees it under **Server list** and can join. It needs **a Steam account of its own** (one Steam account can only be in a game once), so run it on another PC, or under a second account. Players without the mod can't see bots, so if they'll be joining, set the bots to 0 under **Bots**. See [Running a dedicated server](#running-a-dedicated-server).
- **Just play.** Starts the game as usual: nothing is hosted and no bots are added. Join or host from the game's own menus. Your game still shows under **Server list**, and in the AvP Classic 2000 Discord's **avp-lobby-list**. StoneBots stays installed in the background, so you still see the bots in other people's games.

**Launch options** (at the bottom of the Briefing): **Start it through Steam**, if the game won't start on its own, and **Extra command-line options** for the game.

### Server list

Every AvP Classic 2000 game open on Steam right now, with its mode, map, players and latency.

- Under each game's name you can see whether it's a **listen** or **dedicated** server, whether it has **bots**, and whether it runs **StoneBots**.
- Games running StoneBots show their map, the people and the bots apart, and an estimated latency. For other games, the latency column shows roughly how far away Steam thinks they are.
- **Only servers running the mod** hides the rest.
- **Join** starts the game and joins that server once it's up. Follow the [golden rule](#the-golden-rule-starting-the-game).
- If a game has bots and you don't have StoneBots installed, it warns you first: you'd be shot by players you can't see.
- While a search runs (a few seconds), Steam shows you as playing AvP.

### Server

How your hosted games run.

- **In the server list:** the **Lobby name** other players see (up to 31 characters), and your name on the scoreboard when you run a dedicated server.
- **Hosting:**
  - **Play the maps in a random order.**
  - **Keep the level loaded around every bot.** The game only keeps the parts of a level near players fully loaded. This keeps them loaded around bots too, so bots see walls and floors everywhere. Leave it on.
  - **When I've joined a server running the mod, follow it to its next map.** When a StoneBots server changes map, you go with it automatically. Players without the mod have to rejoin.
- **Dedicated server:** **Headless** (draw nothing, play no sound), **Hide the game's window**, a **console window** with the log for typing commands, and the number of **game frames a second**.
- **Limits:** **minutes per map**, **score to win** (0 = no limit), **rounds per map** and **seconds between rounds**.
- **Game mode:** **Deathmatch**, **Species deathmatch** (three teams), **Last man standing** (marines against aliens; a marine killed by an alien comes back as one), **Predator tag**, **Alien tag**, and **Cooperative** (everyone together against the level's own aliens, on the co-op maps).

### Bots

- **Squad:**
  - **Bots when a level starts** (0 to 7), and **seconds before a bot respawns**.
  - **Make room for people:** a bot leaves when someone joins. The game has 8 player slots. With up to 6 bots, one slot is always kept free. With 7, every slot is used until someone comes.
- **Skill:** **Easy, Fair, Tough, Hard or Deadly.** This sets their aim, how fast they react, and how fast they turn.
- **Names:** in the order bots are added, up to 12 characters each.
- **Species:**
  - **Marine:** pulse rifle, grenades, flares, and whatever they find.
  - **Predator:** cloak, wristblades, plasmacaster, speargun, pistol and disc.
  - **Alien:** climbs walls, stalks, pounces, and fights with claws, tail and inner jaw.
  - **Mixed:** a different species now and then.

  Some game modes decide species themselves (cooperative, last man standing, the tag modes). The tab tells you when.
- **Behaviour:**
  - **Shoot at people** (F8 switches this in the game) and **fight each other**.
  - **Choose tactics, and learn which ones work** (see [How the bots learn](#how-the-bots-learn-and-when-to-reset-them)).
  - **Marines pick up** weapons, ammo, medikits and armour.
  - **Grenades, flares, rockets, plasma bolts and discs fly** as real projectiles.
  - **Predators cloak while they roam.**
  - **Aliens climb walls and ceilings:** Never, Sometimes or **Always** (the default, and where aliens are strongest).
- **Navigation** (leave these as they are unless you're testing):
  - **Find the way on a grid built from the level itself.**
  - **Steer around walls ahead.**
  - **Let the game's physics move them** (experimental, off).

### Balance

Tune the three species against each other, and see what the bots have learned. See [Balance](#balance) and [How the bots learn](#how-the-bots-learn-and-when-to-reset-them).

### Maps

The **map rotation** for the game mode you've chosen. Tick the maps to play, and drag them (or use the arrows) to set the order. **Use all** and **Use none** do what they say. The co-op maps appear when the game mode is **Cooperative**.

### Keys

The **in-game keys** (F1 to F12). See [In-game keys](#in-game-keys).

### Log

What StoneBots is doing, live: bots joining, tactics, kills, map changes, and any problems.

- Filter it by **Everything**, **Bots**, **Game and mode** or **Problems**, or search it.
- **Open the log file**, **Open the settings file** (`StoneBots.ini`) and **Open the game folder** take you straight there.

### About

The version you have, and a note when a newer one is out. There are also links to the **AvP Discord** and to **this page**.

## How the bots learn, and when to reset them

Each bot decides **how to fight** every time it meets an enemy. Each species has its own choices:

| Species | Tactics | When hurt |
|---|---|---|
| Marine | Hold ground, keep away, push | Fight to the end, or back off under 25%, 40% or 55% health |
| Predator | Charge, flank, hold ground | Fight to the end, or back off under 25%, 40% or 55% health |
| Alien | Charge, flank, ambush (wait on a ceiling and drop down), stalk (hide and wait) | Fight to the end, or back off under 25% |

After every fight, the bot scores the choice it made. The score counts damage dealt and taken, plus a bonus for a kill and a penalty for dying, and comes out somewhere between about −2 and +2.5. Each choice keeps an **average score**:

- At first, every choice is tried a few times.
- After that, bots mostly pick the best-scoring one, and now and then try another, in case things have changed.

Learning is shared by all the bots of a species, on your PC, and builds up across games and maps. It's saved as it goes in `StoneBots_tactics.txt` in the game's `bin` folder.

The **Balance** tab shows what they've learned. Each choice has a bar, green if it's working and red if it isn't, and the number of fights it's been used in. Because bots fight each other, one bot's win is another's loss. So on a well-balanced setup each species sits **near the middle**, with a mix of green and red, not everything green.

**When to reset it (Forget it all):**

- **After you change anything on the Balance tab.** What they learned under the old balance no longer applies, and it'll skew the numbers.
- After changing **Skill**, the **species** mix, or **Aliens climb**, if you want to compare fairly.
- If the bots seem stuck on a choice that no longer works.

To reset: **close the game first** (the bots save as they play, and would write it straight back), then press **Forget it all** on the Balance tab. This deletes `StoneBots_tactics.txt`, and the bots start learning again from scratch in the next game. You can check it worked: the log shouldn't say `tactics: loaded what the bots learned before` when the next game starts.

## Balance

The defaults come from many full 14-map cycles of bots against bots. They aim to make each species roughly as likely to win as the others.

| Setting | Default | What it does |
|---|---|---|
| Predator health | 60% | A predator bot's health, compared with the game's own |
| Predator aim and blades | 65% | How often its gun hits, blade strikes and disc throws land |
| Alien health | 120% | An alien bot's health |
| Marine aim | 110% | How often a marine bot's guns hit |
| Medicomp heals | 20% | How much of its health a predator bot's medicomp gives back (once a fight) |
| First shots go wide, then settle in | On | A bot's first shots at a new target miss more, and settle onto it over about a second, so you get a moment to react, as you would against a person |

100% is the game's own value. These only affect **bots**, not human players. After a change, press **Forget it all** (see above), play a few hundred fights, and look at each species' bars.

The bots also have a few habits so they feel less like machines:
- They **spread out** instead of all going for the same player.
- They **stop and look around** now and then while roaming.
- Now and then they make a **bad choice**: a marine going for a gun mid-fight, or a bot taunting over a kill with another enemy watching.

## In-game keys

These only work for **the host** (or when you play alone), and can be changed on the **Keys** tab.

| Key | What it does |
|---|---|
| **F5** | Writes a report on every bot to the log (where it is, what it's doing, what it's learned) |
| **F6** | Adds a bot |
| **F7** | Removes all bots |
| **F8** | Bots shoot at people, or not |

## Running a dedicated server

1. Use **a Steam account of its own**: a second PC, or another Windows user signed in to a second Steam account that owns the game. That account needs a game profile too (see [Before you start](#before-you-start)).
2. In the launcher, set up the **Server**, **Bots** and **Maps** tabs. Then choose **Dedicated server** on **Deploy** and click **Start the server**.
3. The game starts, hosts by itself, and keeps going on its own. When a map's time is up, it moves on to the next one in the rotation. Headless, it draws nothing and plays no sound, so it needs very little from the PC.
4. The **console window** shows the log and takes commands. Type `help` to list them:
   `status`, `maps`, `map <name>`, `next`, `restart`, `bots <0-7>`, `say <text>`, `timelimit`, `scorelimit`, `show`, `hide` and `quit`.
5. People join it from the game's multiplayer menu, or the launcher's **Server list**.

Avoid clicking inside the console window to select text: Windows pauses the server while text is selected. To copy text, use the window menu's **Edit > Mark**, and press **Esc** afterwards.

## Playing with people who don't have StoneBots

- **Bots are only visible to players who have StoneBots installed.** Without it, a player can still join your game, but the bots are invisible to them, and they can be shot by enemies they can't see. StoneBots tells them so in the game's chat, with a link to this page.
- The launcher's **Server list** marks games with bots, and warns before you join one without the mod.
- If people without the mod will join your **dedicated server**, set the bots to **0**.
- When a StoneBots server changes map, players with StoneBots follow it automatically. Players without it have to rejoin.

## Limitations

- **Steam only.** The GOG version isn't supported, and there's no crossplay with GOG.
- **The game's 14 multiplayer maps** (and its co-op maps) are supported. **Custom maps haven't been tested.** Feedback is welcome on the [Issues](https://github.com/Ston3Cold/StoneBots/issues) tab.
- **Up to 7 bots.** The game has 8 player slots.
- Bots can't reach a few spots players can, such as the high shafts on Leadworks.
- Some antivirus programs flag game mods that work this way (a DLL the game loads), even though there's nothing harmful in them. If yours does, you may need to allow the file. You can also check it on VirusTotal before installing.

## Troubleshooting

- **The game doesn't start, or the launcher says the mod isn't installed:** click **Install the mod** at the bottom of the launcher. Check that it found the right game folder (shown bottom left).
- **It stops in the menus:** close the game, and start again from the launcher. Don't press anything until you're in the game. Make sure you have a game profile.
- **Your friends can't see the bots:** they need StoneBots installed too.
- **Minimizing the game while hosting full screen pauses it.** That's how the game itself works, and it pauses for everyone. Start it windowed (add `-w` under **Launch options**) if you want to alt-tab.
- **Something went wrong:** the **Log** tab, or `StoneBots.log` in the game's `bin` folder, says what happened. If the game crashed, the log has a crash report too.

When you report a problem, attach **`StoneBots.log`**, and if it's about bot behaviour or balance, **`StoneBots_tactics.txt`**. Both are in the game's `bin` folder.

## Updating and uninstalling

**Updating:** the **About** tab tells you when there's a new version. Download it, extract it, run its `StoneBots.exe`, and click **Install version …** at the bottom. Your settings (`StoneBots.ini`) and what the bots learned (`StoneBots_tactics.txt`) are kept.

**Uninstalling:** delete `XINPUT1_3.dll` from the game's `bin` folder. The game then runs exactly as before. `StoneBots.ini`, `StoneBots.log` and `StoneBots_tactics.txt` in that folder can go too. Then delete the launcher's folder.

## Feedback and community

- **Problems and suggestions:** the [Issues](https://github.com/Ston3Cold/StoneBots/issues) tab. Please include your `StoneBots.log`.
- **Find people to play with:** the **AvP Discord**, <https://discord.gg/VdYakXuXJv> (also linked on the launcher's **About** tab).

---

StoneBots was created by **Ston3Cold**. It's free to use, and you're welcome to share the release zip unchanged, as long as you credit Ston3Cold as its creator and link to https://github.com/Ston3Cold/StoneBots. All rights reserved: see `LICENSE.txt` in the zip.

StoneBots is a fan-made mod. It isn't made, approved or supported by Rebellion, Disney or Valve. Aliens versus Predator is a trademark of its owners. You need your own copy of Aliens versus Predator Classic 2000 on Steam.
