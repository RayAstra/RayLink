# Support Guide

Need help setting up or troubleshooting RayLink?

## Quick Checks

1. Run `/raylink debug` in-game or from console to confirm:
   - Server software and Minecraft version
   - Storage backend (`SQLite`, `MySQL`, or `YAML`)
   - Bot token status (`configured` vs `not configured` — never reveals the token)
   - Discord connection state and active hooks (`PAPI`, `Vault`, `LuckPerms`)
2. Confirm both **Server Members Intent** and **Message Content Intent** are enabled in the Discord Developer Portal.
3. Confirm the bot role sits **above** the verified role in Discord if role or nickname sync is enabled.
4. For Minecraft `26.1.1+`, ensure your server runs on **Java 25**. For `1.21`–`1.21.11`, use **Java 21**.

## Opening a Support Request

- General questions: [GitHub Discussions](https://github.com/RayAstra/RayLink/discussions)
- Setup help: [Support Issue Template](https://github.com/RayAstra/RayLink/issues/new?template=support.yml)
- Bugs: [Bug Report Template](https://github.com/RayAstra/RayLink/issues/new?template=bug_report.yml)

If you see a message like `Something went wrong. Reference: ERR-4F2A`, include that reference code and the matching console log line (with any secrets removed).
