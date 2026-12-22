# RayLink

Discord account verification, bi-directional chat bridge, role and nickname sync, LinkGuard protection, in-game menus, and optional moderation tools for Minecraft servers.

> This repository hosts **public documentation, issue tracking, and community support** for RayLink. It does not contain the plugin's private source code.

## Links

- **Issues / Bug Reports**: [github.com/RayAstra/RayLink/issues](https://github.com/RayAstra/RayLink/issues)
- **Discussions / Suggestions**: [github.com/RayAstra/RayLink/discussions](https://github.com/RayAstra/RayLink/discussions)
- **Releases**: [github.com/RayAstra/RayLink/releases](https://github.com/RayAstra/RayLink/releases)
- **Documentation Site**: [rayastra.github.io/RayLink](https://rayastra.github.io/RayLink/)
- **Changelog**: [CHANGELOG.md](./CHANGELOG.md)
- **Support Guide**: [SUPPORT.md](./SUPPORT.md)
- **Security Policy**: [SECURITY.md](./SECURITY.md)

## Features

- **Account Linking & Verification**: Click-to-copy verification codes generated with `/link`. Players verify via `/link <code>` in Discord or by sending the code in a direct message to the bot. Configurable length, alphanumeric mode, expiry, cooldowns, and brute-force lockout protection.
- **LinkGuard Protection**:
  - `restrict` mode freezes/blocks unlinked players until verified (camera rotation and safe landing allowed).
  - `grace` mode grants a timed window before restrictions apply.
  - `kick` mode rejects unlinked logins (optionally showing their verification code on the kick screen).
  - Blocks chat, unallowed commands, block breaking/placing, interactions, item drops/pickups, inventory/hand swaps, and damage.
- **Bi-Directional Chat Bridge**: Relays messages between Minecraft and Discord with mention protection, rate limiting, message length caps, and optional embed mode with player avatars.
- **Server Event Relay**: Sends server start, stop, join, first-join, quit, death, and advancement notifications to Discord.
- **Role & Nickname Sync**: Assigns a verified Discord role on link, removes it on unlink, syncs Minecraft usernames as nicknames, and optionally maps LuckPerms primary groups to Discord roles.
- **In-Game Menus**:
  - Player dashboard (`/link gui`) with verification status, code generation, and unlink confirmation.
  - Admin control panel (`/raylink gui`) with bot health, TPS/MSPT, reload, and a paginated linked-accounts browser.
- **Remote Console & Logs (Opt-In)**: Disabled by default. When enabled and locked to your Discord guild and admin roles, allows running allowlisted console commands and viewing sanitized recent server logs.
- **One-Time Link Rewards (Opt-In)**: Disabled by default. Supports optional Vault economy deposits and console commands on a player's first link. Unlinking and relinking cannot re-claim rewards.
- **Admin Audit Logs & Data Exports**: Discord audit embeds, database audit logs, `/raylink stats`, account lookups, and CSV/JSON exports.
- **Multi-Language Support**: Editable language files with built-in English (`en_US`) and Spanish (`es_ES`).
- **Flexible Storage**: SQLite (default with automatic pre-migration backups), MySQL/MariaDB with connection pooling, or YAML fallback.
- **Developer Events**: Public events for third-party plugin integrations (`RayLinkAccountLinkEvent`, `RayLinkAccountUnlinkEvent`, `RayLinkVerifyFailEvent`).

## Supported Versions

Single universal JAR (`RayLink-1.1+mc1.21-26.4.1.jar`) verified on **Paper** and **Folia**:

| Minecraft Version | Java Required | Verified Software |
|---|---|---|
| `1.21`, `1.21.1`, `1.21.3`, `1.21.4`, `1.21.5`, `1.21.6`, `1.21.7`, `1.21.8`, `1.21.9`, `1.21.10` | Java 21 | Paper |
| `1.21.11` | Java 21 | Paper, Folia |
| `26.1.1`, `26.1.2`, `26.2`, `26.4`, `26.4.1` | Java 25 | Paper |
| `26.3` | Java 25 | Paper, Folia |

*Note: `1.21.2` and `26.1` have no Paper builds and are excluded. Support paths for Purpur, Spigot, and Bukkit are included but not yet verified on real servers.*

## Installation

1. Download the latest `RayLink-*.jar` and place it in your server's `plugins/` folder.
2. Start the server once to generate `plugins/RayLink/config.yml` and `plugins/RayLink/lang/`.
3. Create a bot in the Discord Developer Portal and enable the **Server Members** and **Message Content** intents.
4. Set `discord.bot-token`, `discord.guild-id`, and channel/role IDs in `plugins/RayLink/config.yml`.
5. Run `/raylink reload` or restart the server.

Without a bot token, RayLink starts safely in limited mode so you can configure settings before connecting Discord.

## Commands & Permissions

| Command | Aliases | Permission | Default | Description |
|---|---|---|---|---|
| `/link [gui\|cancel]` | `/verify` | `raylink.link` | Everyone | Generate a verification code, cancel it, or open the link menu |
| `/unlink [confirm]` | — | `raylink.unlink` | Everyone | Unlink your Discord account |
| `/linkstatus [player]` | `/lstatus` | `raylink.status` | Everyone | View link status (other players require `raylink.admin.lookup`) |
| `/plugin-info` | — | `raylink.info` | Everyone | Show plugin information |
| `/server-info` | `/sinfo` | `raylink.serverinfo` | Everyone | Show online players, TPS, MSPT, and uptime |
| `/raylink help` | `/rl` | `raylink.admin` | OP | Show admin command help |
| `/raylink reload` | — | `raylink.admin.reload` | OP | Validate and reload config and language files |
| `/raylink status\|info` | — | `raylink.admin` | OP | Show plugin and Discord connection status |
| `/raylink gui` | — | `raylink.admin.gui` | OP | Open the admin control panel GUI |
| `/raylink stats` | — | `raylink.admin.stats` | OP | View linking and chat bridge statistics |
| `/raylink lookup <player\|discordId>` | — | `raylink.admin.lookup` | OP | Look up a linked account |
| `/raylink unlink <player\|discordId> [confirm]` | — | `raylink.admin.unlink` | OP | Force-unlink an account |
| `/raylink debug` | — | `raylink.admin.debug` | OP | View sanitized diagnostics |
| `/raylink export [csv\|json]` | — | `raylink.admin.export` | OP | Export linked account records |
| *(bypass)* | — | `raylink.bypass` | OP | Bypass LinkGuard restrictions |

### Discord Slash Commands

- `/link <code>` — Link your Discord account to Minecraft (private reply).
- `/unlink` — Unlink your account with a confirmation button.
- `/status [player]` — Check link status.
- `/server` — Show live server status.
- `/console <command>` — Run an allowlisted console command (opt-in, admin role required).
- `/logs [lines]` — View recent sanitized server logs (opt-in, admin role required).

## PlaceholderAPI Placeholders

- `%raylink_linked%` — `true` or `false`
- `%raylink_status%` — `Verified` or `Not Linked`
- `%raylink_discord_id%` — Linked Discord ID
- `%raylink_minecraft_name%` — Stored Minecraft username
- `%raylink_linked_date%` — Date linked (`yyyy-MM-dd`)
- `%raylink_total_links%` — Total linked accounts
- `%raylink_bot_connected%` — `true` or `false`
- `%raylink_strict_mode%` — `true` or `false`
- `%raylink_messages_sent%` — Session Minecraft-to-Discord messages
- `%raylink_messages_received%` — Session Discord-to-Minecraft messages

## Optional Dependencies

- **PlaceholderAPI** — enables `%raylink_*%` placeholders.
- **LuckPerms** — enables primary group to Discord role mapping.
- **Vault** (plus an economy plugin) — enables optional one-time link economy rewards.

No plugin dependencies are required.

## Configuration Highlights

```yaml
general:
  language: "en_US" # Built-in: en_US, es_ES
  update-check: false

linkguard:
  strict-mode:
    mode: "restrict" # restrict, grace, or kick

storage:
  type: "sqlite" # sqlite, mysql, or yaml

remote-console:
  enabled: false # Enable only after setting guild-id and admin-roles

rewards:
  enabled: false
```

## Reporting Bugs

Please open a [Bug Report](https://github.com/RayAstra/RayLink/issues/new/choose) and include:
- Minecraft version and server software (e.g., Paper `26.3`, Folia `1.21.11`)
- RayLink version (`/plugin-info`)
- Any reference code shown to players (e.g., `ERR-4F2A`)
- Steps to reproduce

Never post your Discord bot token, database password, or private server credentials in a public issue.

## Credits & License

Created by Ray. Published under [RayAstra](https://github.com/RayAstra).

Copyright (c) 2026 Ray (RayAstra). **All Rights Reserved.** See [LICENSE](./LICENSE).
