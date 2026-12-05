+++
title = "XDG_Games_Dir Proposal"
date = 2026-12-05
updated = 2026-12-05

path = "2026/12/05/xdg-games-dir-proposal"
aliases = ["2026/12/05/xdg-games-dir-proposal.html"]

description = "This blog is a proposal for standardisation of games directory on Linux."

[extra]
keywords = ["XDG_GAMES_DIR", "XDG Base Dir", "XDG Proposal"]
+++

So you guys probably know about the [XDG Base Directory Specification](https://specifications.freedesktop.org/basedir-spec/latest/), this proposal is merely an extension of it. 

On Linux, our game save files or other data files are scattered across various directories. Some are in $XDG_CONFIG_HOME/<game identifier>, $HOME/.local/share/<game identifier>, and let’s not forget about the various different Proton prefixes we have to dig through. 

This proposal is to standardise a directory for games to put their files in, like it might be either in $XDG_GAMES_DIR/<game identifier>, and for the windows games running through Proton, we all know how steam pre runs a launch script to set everything up, so during that setup it can link the game’s save directory in proton prefix to the one in $XDG_GAMES_DIR. 

This has always been a long standing frustration of mine, mostly because I have always dived deeper into modding games on Linux, and I always had to back up their save files so that I don’t corrupt them. And going through all these different places just to find them is always annoying. 

|Property|Proposed specification|
|---|---|
|Environment variable|`$XDG_GAMES_DIR`|
|Default location|`$XDG_DATA_HOME/games`|
|Fallback location|`~/.local/share/games`|
|Purpose|Persistent, user-specific game data|
|Customisable|Yes|


Why I think it could be useful for everyone:

- It makes backing up saves considerably a lot easier
- Simplifies modding on Linux
- Allows users to keep their save on a separate drive
- Reduces the risk of losing save files when deleting Proton prefixes
- Provides a common convention for Steam, Heroic Games Launcher, GOG Galaxy, Lutris, Epic Games Launcher
- Gives native Linux game developers a predictable standard to implement

![An example of the directory structure](/assets/static/imgs/xdg_proposal/directory_structure.jxl)

---

And of course, you may ask

**Why not just use `XDG_DATA_HOME`?**

- Discoverability and interoperability across launchers and compatibility layers.

**Why should games receive special treatment?**

- Games are frequently distributed through multiple storefronts, executed through compatibility layers, and installed inside independently managed environments. Their persistent data should remain discoverable regardless of those environments.

**What about existing games?**

- Gradual adoption through launcher-managed path mappings and migration.

**How would Proton identify save directories?**

- Per-game metadata rather than automatic detection.

**What happens if** `$XDG_GAMES_DIR` **is not defined?**

- Applications should default to `$XDG_DATA_HOME/games`, or `$HOME/.local/share/games` if `$XDG_DATA_HOME` is unset or empty. Relative paths should be treated as invalid.

**Will developers be required to follow the illustrated directory structure?**

- No. The illustrated directory structure is a recommendation. Developers retain control over the internal organisation of their game's directory, while using a stable, unique game identifier.

**What about Steam Cloud?**

- Existing cloud synchronisation must remain compatible with mapped directories.

**Why introduce another environment variable?**

- `$XDG_GAMES_DIR` is not primarly about providing another place to store data. It's about establishing a shared interface between launchers, games, compatibility layers, backup utilities, and users.

Also, this specification is not for everything as you may have thought. 

|Data|Location|
|---|---|
|Save files|`$XDG_GAMES_DIR`|
|User-installed mods|`$XDG_GAMES_DIR`|
|Custom maps and worlds|`$XDG_GAMES_DIR`|
|Configuration|`$XDG_CONFIG_HOME`|
|Shader caches|`$XDG_CACHE_HOME`|
|Game installation files|Launcher-managed|

---

Thank you for taking your time to read this proposal and I hope you all agree with this.
