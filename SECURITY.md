# Security Policy

## Reporting a Vulnerability

Please do **not** open a public GitHub issue for security vulnerabilities, bypasses, or exploits.

Instead, report vulnerabilities privately through GitHub's private vulnerability reporting feature on this repository (**Security** tab -> **Report a vulnerability**), or open a brief notice asking for a private contact without including exploit steps or proof-of-concept payloads.

## Supported Versions

Only the latest release (`1.1` and newer) receives security fixes.

## Good Practices for Server Owners

- Never commit or share your `discord.bot-token` or MySQL password.
- Keep `remote-console.enabled: false` unless you specifically need Discord console access, and always set both `discord.guild-id` and `discord.admin-roles`.
- Grant `raylink.admin.*` and `raylink.bypass` only to trusted staff.
- Back up `plugins/RayLink/` before upgrading or changing storage backends.
