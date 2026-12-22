# Changelog

All notable player-facing and server-owner-facing changes for RayLink are listed here.

## 1.1 (Beta) — Minecraft 1.21 to 26.4.1

Supports Minecraft Java Edition `1.21` through `26.4.1` on Paper and Folia (excluding `1.21.2` and `26.1`, which have no Paper builds).

### Added
- Discord slash commands: `/link`, `/unlink` with confirmation button, `/status`, `/server`, `/console`, and `/logs`.
- Direct-message account verification using your in-game code.
- Bi-directional Minecraft and Discord chat bridge with optional embed mode and avatar display.
- Server event relay to Discord for start, stop, join, first join, quit, death, and advancements.
- Automatic Discord role and nickname sync on link and role removal on unlink, plus optional LuckPerms group-to-role mapping.
- Admin audit log embeds in Discord for link, unlink, lockout, and remote console events.
- Remote console and log viewer commands on Discord (disabled by default, restricted to configured guild and admin roles).
- One-time account link rewards supporting optional Vault economy payouts and console commands (disabled by default; cannot be claimed again after unlinking).
- Grace period mode and optional verification-code-on-kick mode for LinkGuard.
- In-game menus for players (`/link gui`) and administrators (`/raylink gui`), including a paginated linked-accounts browser.
- New commands and subcommands: `/link cancel`, `/linkstatus [player]`, `/raylink help`, `/raylink gui`, `/raylink stats`, `/raylink lookup`, `/raylink unlink`, `/raylink debug`, and `/raylink export [csv|json]`.
- Command aliases: `/rl`, `/verify`, `/lstatus`, `/sinfo`.
- Tab completion filtered by sender permissions and click-to-copy verification codes.
- Dedicated language files with built-in English (`en_US`) and Spanish (`es_ES`).
- Optional MySQL/MariaDB and YAML storage modes alongside the default SQLite storage.
- PlaceholderAPI placeholders (`%raylink_*%`) and public events for third-party plugins.
- Optional passive update check setting (disabled by default; never downloads files).
- Additional permissions: `raylink.bypass`, `raylink.status`, `raylink.info`, `raylink.serverinfo`, and granular `raylink.admin.*` nodes.

### Changed
- Dynamic Discord bot presence now replaces `%online%`, `%max_players%`, `%tps%`, `%mspt%`, `%server_ip%`, `%linked%`, and `%uptime%`.
- LinkGuard now restricts unlinked players consistently across movement, block breaking/placing, interaction, item drop/pickup, inventory/hand swaps, chat, and commands, while still allowing camera look and gentle landing.
- LinkGuard actionbar reminders are now rate-limited to avoid spam.
- Config reload now validates changes before applying and keeps previous settings if invalid YAML is detected.
- `/server-info` now displays MSPT and uptime alongside clamped TPS.

### Fixed
- Fixed formatting codes such as `&9&l` and `&7` appearing as plain text in messages.
- Fixed `/link` allowlist matching so unintended commands cannot bypass LinkGuard.
- Fixed TPS reporting values above `20.00`.
- Fixed an issue where linking could overwrite an existing linked account instead of rejecting duplicates.
- Fixed an issue where chat messages could trigger unintended Discord mentions or in-game message formatting.
- Fixed plugin version display showing `2.0.0` in startup messages instead of the actual version.
- Fixed missing default messages for strict-mode kicks and actionbars.
- Fixed unlink confirmation checks not expiring or resetting properly.
- Reduced server tick delay when checking player link status during gameplay.
- Fixed compatibility across Minecraft `1.21` through `26.4.1` and Folia servers.

### Upgrade Notes
- Back up your `plugins/RayLink/` folder before upgrading.
- Existing `config.yml` and SQLite database files migrate automatically with backups saved to `plugins/RayLink/backups/`. Existing user values are preserved.
- Minecraft `1.21`–`1.21.11` requires Java 21; Minecraft `26.1.1`–`26.4.1` requires Java 25.
- Remote console and link rewards default to `false`.
