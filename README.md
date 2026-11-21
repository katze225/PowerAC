<div align="center">

# PowerAC

**A neural-network anti-cheat for Minecraft that catches Aim / KillAura, and runs entirely inside your server.**

[![License: GPL v3](https://img.shields.io/badge/License-GPLv3-blue.svg)](LICENSE)
![Platform](https://img.shields.io/badge/platform-Bukkit%20%7C%20Paper%20%7C%20Folia-success)
![Java](https://img.shields.io/badge/Java-pure%2C%20no%20dependencies-orange)
[![bStats](https://img.shields.io/badge/bStats-PowerAC-informational)](https://bstats.org/plugin/bukkit/PowerAC/26396)

</div>

---

## Why PowerAC

Classic anti-cheats rely on hand-written rules and thresholds. Modern Aim / KillAura cheats are tuned to stay just under those thresholds, so they slip through.

PowerAC takes a different approach: a **small convolutional neural network** analyses how a player rotates their camera and decides whether the movement looks human or machine-assisted.

- **AI-based aim detection**: analyses rotation telemetry in 64-sample windows.
- **100% local**: pure Java inference inside the plugin. No external server, no API, no license key.
- **Pre-trained model included**: works out of the box.
- **Train it yourself**: fine-tune the model on your own players with one command, with hot-swap and no restart.
- **Server-friendly**: training runs asynchronously and never blocks the main thread.
- **Folia supported**, with optional ViaVersion integration.

## The story

PowerAC grew out of a real problem on a real server.

| When | What happened |
|------|---------------|
| **Summer 2025** | Cheaters were bypassing the anti-cheat on my Minecraft project. None of the solutions available at the time could reliably detect **Aim / KillAura** modules. I started experimenting by rewriting parts of [GrimAC](https://github.com/GrimAnticheat/Grim). |
| **Late 2025** | Rule-based checks hit a ceiling, so I built the **first AI anti-cheat prototype**: a model that learns what legitimate aim looks like. |
| **Feb 2026** | **powerac.net launched** (the domain is now closed) as a full anti-cheat product. Detection ran on a **Python backend** using the same model logic, with the plugin streaming telemetry to it. |
| **May – Jul 2026** | Peak usage while it was a paid service: about **36 servers** at the same time, with **200–300 concurrent players** on average ([bStats](https://bstats.org/plugin/bukkit/PowerAC/26396)). |
| **Today** | I couldn't fund the infrastructure to keep it running, so I shut the service down and **released PowerAC as free, open-source software**. The neural network now runs fully inside the plugin, so no backend is needed. |

## Usage statistics

At its peak, PowerAC was used on about **36 servers** with **200–300 players online** on average. Live numbers are on [bStats](https://bstats.org/plugin/bukkit/PowerAC/26396).

## Installation

1. Download or build the JAR (see [Building](#building)).
2. Put it into your server's `plugins/` folder.
3. Start the server. The bundled model is copied to `plugins/PowerAC/rotation.json`.
4. Use `/powerac alerts` to receive detection alerts.

## Commands & permissions

Alias: `/pac`. All permissions default to `op`.

| Command | Description | Permission |
|---------|-------------|------------|
| `/powerac player <name>` | Player info | `powerac.player` |
| `/powerac alerts` | Toggle alerts | `powerac.alerts` |
| `/powerac monitor [player]` | Live AI probabilities in the action bar | `powerac.monitor` |
| `/powerac status` | Local model status | `powerac.status` |
| `/powerac train ...` | Train the local model | `powerac.train` |
| `/powerac reload` | Reload config | `powerac.reload` |

`powerac.alerts-on-join` enables alerts automatically when a staff member joins.

## Training your own model

Fine-tune the model on your own players, with no external service:

```text
/powerac train <legit|cheater> [true|false]
/powerac train <player> <legit|cheater> [true|false]
/powerac train stop [player]
/powerac train clear
```

Collect a batch of legit data and a batch of cheater data. The plugin retrains and hot-swaps the model automatically.

Files in `plugins/PowerAC/`:

- `rotation.json`: the neural network (feature scaler, convolution/MLP weights, aggregation thresholds).
- `rotation_replay.json`: labelled training windows collected with `/powerac train`, created on demand.

## Building

```bash
./gradlew build
```

The JAR is written to `build/libs/`.

## Support & contact

- Discord: https://discord.gg/zewRxfEANC
- Telegram: [@core2k21](https://t.me/core2k21)
- Need Minecraft plugins or server setup? Write on Telegram.

## Author

Developed by **katze225** ([@core2k21](https://t.me/core2k21)).

## License

Released under the [GNU GPL v3](LICENSE).
