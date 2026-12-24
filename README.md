# CS 1.6 Advertisements – AMXX Plugin for HUD and Chat

**English** | [Български](README.bg.md)

Show rotating messages to the players on your Counter-Strike 1.6 server, on the screen (HUD) and in the chat: rules, Discord link, website or the current map. Everything is set in one INI file.

**Free, with the source code (`.sma`) included.**

<p align="center">
  <a href="https://codestrike.store/resource/amxx-advanced-advertisements-for-counter-strike-16"><img src="https://img.shields.io/badge/Download-Free%20on%20CodeStrike.STORE-2563EB?style=for-the-badge" alt="Download for free on CodeStrike.STORE"></a>
  <img src="https://img.shields.io/badge/AMX%20Mod%20X-ReAPI-22C55E?style=for-the-badge" alt="Needs AMX Mod X with ReAPI">
  <img src="https://img.shields.io/badge/Version-1.0.0-8B5CF6?style=for-the-badge" alt="Version 1.0.0">
</p>

<p align="center">
  <a href="https://codestrike.store/resource/amxx-advanced-advertisements-for-counter-strike-16"><img src="https://codestrike.store/uploads/resources/amxx-advanced-advertisements-for-counter-strike-16_1770984899.png" alt="Advanced Advertisements plugin for HUD and chat" width="640"></a>
</p>

> This repository holds the documentation only. The plugin files are on the [product page](https://codestrike.store/resource/amxx-advanced-advertisements-for-counter-strike-16); the download is free and needs a free account.

---

## ✨ Features

- **HUD messages** with random colours, effects and your own position on the screen
- **Coloured chat messages** with team, green and normal colour
- **Chat commands** – a player types `discord` and gets your link
- **In order or random**, with separate intervals for HUD and chat
- **Placeholders** – `%map%` and `%servername%`
- **More than one line** in a HUD message with `%newline%`
- **Reload without a restart** – `amx_reloadadverts`
- **The config file is created by itself** on the first start

![Coloured chat messages in the game](https://codestrike.store/uploads/resources/amxx-advanced-advertisements-for-counter-strike-16_gallery_1_1770984899.png)

## 📋 Requirements

- AMX Mod X
- **ReAPI**

## 🚀 Installation

1. [Download the plugin](https://codestrike.store/resource/amxx-advanced-advertisements-for-counter-strike-16)
2. Compile `AdvertsNEW.sma` and upload `AdvertsNEW.amxx` to `addons/amxmodx/plugins/`
3. Add `AdvertsNEW.amxx` to `addons/amxmodx/configs/plugins.ini`
4. Start the server once, so `configs/adverts.ini` is created, and write your messages there

## ⚙️ Example `adverts.ini`

```ini
[HUD]
Welcome to %servername%!
Current map: %map%
=== SERVER RULES ===%newline%1. No cheating%newline%2. No spam

[CHAT]
!g[Info] !nWelcome to !t%servername%
discord = !g[Discord] !nJoin our Discord: !thttps://discord.gg/yourserver
```

`!g` is green, `!t` is the team colour and `!n` is the normal colour. A chat line with `word = message` is shown when a player types that word.

## 🎛️ Main settings

| CVar | Default | What it does |
|---|---|---|
| `amx_adverts_enabled` | `1` | HUD messages on or off |
| `amx_adverts_interval` | `60.0` | Seconds between HUD messages |
| `amx_adverts_random` | `0` | `1` = random order |
| `amx_adverts_effect` | `2` | HUD effect, 0 to 3 |
| `amx_adverts_chat_enabled` | `1` | Chat messages on or off |
| `amx_adverts_chat_interval` | `60.0` | Seconds between chat messages |
| `amx_adverts_chatcmd_to_all` | `0` | `1` = everybody sees the answer to a chat command |

All settings are listed on the [product page](https://codestrike.store/resource/amxx-advanced-advertisements-for-counter-strike-16).

## 🔗 Links

- [Download and full documentation](https://codestrike.store/resource/amxx-advanced-advertisements-for-counter-strike-16)
- [Free HUD message generator](https://codestrike.store/tools/cs16-hud-generator) – pick the position and colour in your browser
- [More CS 1.6 plugins](https://codestrike.store/resources/cs16-amxx-plugins)

Made by **illusion @ [CodeStrike.STORE](https://codestrike.store)**
