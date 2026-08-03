# Security policy

## Security and trust

The Enshrouded module executes C# with the current user's Windows permissions and starts the vendor server executable. WindowsGSH cannot guarantee arbitrary third-party modules. Review this repository, its manifest, dependencies, and download origins before use.

## Download modules safely

Use the official WindowsGSH repository or another source you trust. Review repository and release provenance, avoid repackaged binaries, and obtain Enshrouded server files through SteamCMD app `2278520` or another legitimate vendor source.

## Protect credentials and server data

`enshrouded_server.json` contains plaintext role passwords required by the game. Restrict access to the server folder, use strong unique values, protect backups, and redact configs, command lines, logs, screenshots, and support bundles. Rotate any credential that is exposed.

## Report a vulnerability

Use the [private repository advisory page](https://github.com/WindowsGSH/WindowsGSH.Enshrouded/security/advisories/new). Do not publish exploits, role passwords, private server data, or unredacted diagnostics.

## Include in a report

Include the module and WindowsGSH versions, affected workflow, reproduction steps, impact, and the smallest redacted diagnostic sample needed to reproduce the issue.

## Supported versions

Security fixes target the latest module release and current WindowsGSH module API unless stated otherwise.
