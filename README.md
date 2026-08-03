# Enshrouded Dedicated Server

[![WindowsGSH](.github/assets/windowsgsh-badge.svg)](https://windowsgsh.com)
[![Status](https://img.shields.io/badge/status-beta_candidate-22C55E)](#status)
[![Module version](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FWindowsGSH%2FWindowsGSH.Enshrouded%2Fmain%2FEnshrouded.mod%2Fmodule.json&query=%24.version&prefix=v&label=module&color=0F766E)](Enshrouded.mod/module.json)
[![Requires WindowsGSH](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fraw.githubusercontent.com%2FWindowsGSH%2FWindowsGSH.Enshrouded%2Fmain%2FEnshrouded.mod%2Fmodule.json%3Fbadge%3Dminimum&query=%24.minimumWindowsGshVersion&prefix=v&label=requires%20WindowsGSH&color=2563EB)](Enshrouded.mod/module.json)
[![Licence](https://img.shields.io/badge/licence-MIT-64748B)](LICENSE.md)

This native WindowsGSH module installs, configures, imports, starts, monitors, queries, and backs up an Enshrouded dedicated server.

## Status

**BETA CANDIDATE.** The module has native config preservation, readiness checks, direct/WindowsGSM import, and an A2S client. A current live server must still prove the complete port surface, A2S player data, console behavior, clean shutdown, and restore path before a public beta claim.

## Installation

WindowsGSH installs Steam dedicated-server app `2278520` anonymously and validates it. The expected executable is `enshrouded_server.exe` in the install root.

For an existing server, choose **Import Existing**, select this module, and point it to either the direct install root or a WindowsGSM root containing `serverfiles\enshrouded_server.exe`. Preview reads supported values from `enshrouded_server.json`; Copy and Adopt still require a live lifecycle test before relying on them for production data.

## Configuration

WindowsGSH manages `enshrouded_server.json` as UTF-8 without a BOM. It updates the module-owned server name, bind address, query port, slot count, save/log paths, chat options, gameplay settings, ban-list migration, and Admin/Friend role settings while retaining unrecognized top-level content and custom role objects.

Existing role passwords are preserved when their WindowsGSH password fields remain blank. Fresh configs generate role passwords because the game requires credentials for the default groups. Those values are vendor-required plaintext in the game JSON; protect the file and do not include it unredacted in diagnostics.

The launch line applies `-log`, `-ip`, `-queryPort`, `-slotCount`, and `-name`. Additional arguments are accepted, but duplicate module-managed flags are removed.

## Networking

| Purpose | Default | Protocol | Exposure |
|---|---:|---|---|
| Declared connection/query endpoint | 15637 | UDP | Public; eligible for manual forwarding or opt-in UPnP |

The current module declares only UDP `15637`. Current documentation and community reports have not yet been reconciled with a live socket capture: UDP/TCP behavior around `15636` and `15637` may require a broader model. Do not assume the single declared mapping is sufficient until a current clean install has been remotely joined and its listeners captured. UPnP remains opt-in per server.

## Query, console, and administration

The module implements Source A2S against `network.queryPort` and returns player counts when the server responds. That implementation has not yet been certified against the current live build, so process/PID evidence remains the dependable fallback.

Standard output and error are redirected for log visibility, but the module does not advertise console-command or RCON support. Redirected output alone does not prove that stdin commands work. Stop currently requests a window close, waits five seconds, and then permits a bounded forced termination during an ordinary Stop; save-safe headless shutdown still needs live proof.

## Files and backups

- Executable: `enshrouded_server.exe`
- Configuration: `enshrouded_server.json`
- Default saves: `savegame`
- Default logs: `logs`
- Backup targets: save directory, configuration file, and logs directory

Changing the configured save/log paths does not dynamically change the static backup targets. Verify custom paths and restore behavior before relying on scheduled backups.

## Known limitations

- The complete current port/protocol model is not proven.
- A2S and player-count behavior require a current live capture.
- Console input and a save-safe shutdown command are unverified.
- Static backup paths do not follow custom save/log settings.
- WindowsGSH does not implement Enshrouded RCON.
- JSON comments cannot be preserved because standard JSON has no comment contract.

Official operator references: [dedicated-server configuration](https://enshrouded.zendesk.com/hc/en-us/articles/16055441447709-Dedicated-Server-Configuration), [gameplay settings](https://enshrouded.zendesk.com/hc/en-us/articles/20453241249821-Server-Gameplay-Settings), [roles](https://enshrouded.zendesk.com/hc/en-us/articles/19191581489309-Server-Roles-Configuration), and [FAQ](https://enshrouded.zendesk.com/hc/en-us/articles/16056312924957-Dedicated-Server-FAQ).

## Beta verification checklist

- [ ] Fresh-install app `2278520` and confirm executable/config layout and readiness results.
- [ ] Save every exposed setting, preserve unmanaged JSON/custom roles, and verify password behavior without leaking values.
- [ ] Start, attach the correct PID/card, restart WindowsGSH, reattach, and prove an ordinary and session-ending save-safe Stop.
- [ ] Capture TCP/UDP listeners, remote join, Steam listing, A2S response/player count, manual forwarding, and opt-in UPnP.
- [ ] Test update, Verify Files, crash detection, direct/WindowsGSM Copy and Adopt, backup, custom paths, and restore.

## Support

Report module defects at <https://github.com/WindowsGSH/WindowsGSH.Enshrouded>. Include the module/WindowsGSH versions, sanitized config shape, relevant log lines, listener capture, and reproduction steps. Never attach role passwords.

## Support development

If you like the work I do and would like to support continued WindowsGSH and module development, you can contribute here:

- [Ko-fi](https://ko-fi.com/shenniko)
- [PayPal](https://paypal.me/shenniko)

## Trust and source

C# modules execute with WindowsGSH's Windows permissions. Review [EnshroudedModule.cs](Enshrouded.mod/EnshroudedModule.cs), [module.json](Enshrouded.mod/module.json), dependencies, and download origins before use. Obtain server binaries through SteamCMD or another legitimate source and follow [SECURITY.md](SECURITY.md). Historical upstream attribution is retained in [THIRD_PARTY_NOTICES.md](THIRD_PARTY_NOTICES.md).
