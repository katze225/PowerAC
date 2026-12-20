# PowerAC

A neural-network anti-cheat for Minecraft focused on detecting Aim / KillAura modules. Runs fully locally inside the plugin (no external backend or API keys required).

## Features
- Local CNN inference on 64-sample camera rotation windows
- Pre-trained model included (`plugins/PowerAC/rotation.json`)
- Async model fine-tuning in-game with hot-swap (no restart)
- Folia support and optional ViaVersion integration

## Installation
1. Download the JAR from Releases or build it yourself.
2. Put it into your server's `plugins/` folder and restart.
3. Run `/powerac alerts` to enable detection alerts.

## Commands & Permissions
Alias: `/pac`. All permissions default to `op`.

| Command | Description | Permission |
| :--- | :--- | :--- |
| `/powerac player <name>` | Player info | `powerac.player` |
| `/powerac alerts` | Toggle alerts | `powerac.alerts` |
| `/powerac monitor [player]` | Live AI probabilities in action bar | `powerac.monitor` |
| `/powerac status` | Local model status | `powerac.status` |
| `/powerac train ...` | Train the local model | `powerac.train` |
| `/powerac reload` | Reload config | `powerac.reload` |

`powerac.alerts-on-join` — automatically enable alerts on join.

## Training
Collect legit and cheater samples directly on your server:

```text
/powerac train <legit|cheater> [true|false]
/powerac train <player> <legit|cheater> [true|false]
/powerac train stop [player]
/powerac train clear
```

Training data is saved to `plugins/PowerAC/rotation_replay.json`.

## Building
```bash
./gradlew build
```

Output JAR is placed in `build/libs/`.

## Contact & License
- Telegram: [@core2k21](https://t.me/core2k21)
- Discord: [https://discord.gg/3p6kPjezd9](https://discord.gg/3p6kPjezd9)
- License: GPL-3.0
