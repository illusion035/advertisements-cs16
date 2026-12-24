# Реклами за CS 1.6 – AMXX плъгин за HUD и чат

[English](README.md) | **Български**

Показвай редуващи се съобщения на играчите в твоя Counter-Strike 1.6 сървър, на екрана (HUD) и в чата: правила, линк към Discord, сайт или текущата карта. Всичко се настройва в един INI файл.

**Безплатен, с включен сорс код (`.sma`).**

<p align="center">
  <a href="https://codestrike.store/bg/resource/amxx-advanced-advertisements-for-counter-strike-16"><img src="https://codestrike.store/uploads/resources/amxx-advanced-advertisements-for-counter-strike-16_1770984899.png" alt="Плъгин за реклами в HUD и чат" width="640"></a>
</p>

> Тук е само документацията. Файловете са на [страницата на продукта](https://codestrike.store/bg/resource/amxx-advanced-advertisements-for-counter-strike-16). Изтеглянето е безплатно и иска безплатен профил.

## ✨ Възможности

- **HUD съобщения** със случайни цветове, ефекти и място на екрана по твой избор
- **Цветни съобщения в чата** с отборен, зелен и нормален цвят
- **Команди в чата** – играч пише `discord` и получава линка ти
- **Подред или случайно**, с отделно време за HUD и чат
- **Заместители** – `%map%` и `%servername%`
- **Няколко реда** в едно HUD съобщение с `%newline%`
- **Презареждане без рестарт** – `amx_reloadadverts`
- **Файлът с настройки се създава сам** при първото пускане

## 📋 Изисквания

- AMX Mod X
- **ReAPI**

## 🚀 Инсталация

1. [Изтегли плъгина](https://codestrike.store/bg/resource/amxx-advanced-advertisements-for-counter-strike-16)
2. Компилирай `AdvertsNEW.sma` и качи `AdvertsNEW.amxx` в `addons/amxmodx/plugins/`
3. Добави `AdvertsNEW.amxx` в `addons/amxmodx/configs/plugins.ini`
4. Пусни сървъра веднъж, за да се създаде `configs/adverts.ini`, и напиши там съобщенията си

## ⚙️ Пример за `adverts.ini`

```ini
[HUD]
Welcome to %servername%!
Current map: %map%
=== SERVER RULES ===%newline%1. No cheating%newline%2. No spam

[CHAT]
!g[Info] !nWelcome to !t%servername%
discord = !g[Discord] !nJoin our Discord: !thttps://discord.gg/yourserver
```

`!g` е зелено, `!t` е цветът на отбора, а `!n` е нормалният цвят. Ред в чата от вида `дума = съобщение` се показва, когато играч напише тази дума.

## 🎛️ Основни настройки

| CVar | По подразбиране | Какво прави |
|---|---|---|
| `amx_adverts_enabled` | `1` | Включва или изключва HUD съобщенията |
| `amx_adverts_interval` | `60.0` | Секунди между HUD съобщенията |
| `amx_adverts_random` | `0` | `1` = случаен ред |
| `amx_adverts_effect` | `2` | HUD ефект, от 0 до 3 |
| `amx_adverts_chat_enabled` | `1` | Включва или изключва съобщенията в чата |
| `amx_adverts_chat_interval` | `60.0` | Секунди между съобщенията в чата |
| `amx_adverts_chatcmd_to_all` | `0` | `1` = всички виждат отговора на команда в чата |

Всички настройки са описани на [страницата на продукта](https://codestrike.store/bg/resource/amxx-advanced-advertisements-for-counter-strike-16).

## 🔗 Връзки

- [Изтегляне и пълна документация](https://codestrike.store/bg/resource/amxx-advanced-advertisements-for-counter-strike-16)
- [Безплатен генератор на HUD съобщения](https://codestrike.store/bg/tools/cs16-hud-generator) – избираш място и цвят в браузъра
- [Още плъгини за CS 1.6](https://codestrike.store/bg/resources/cs16-amxx-plugins)

Направено от **illusion @ [CodeStrike.STORE](https://codestrike.store/bg/)**
