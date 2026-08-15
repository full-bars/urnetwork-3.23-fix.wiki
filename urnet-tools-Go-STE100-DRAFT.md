# urnet-tools (Go) — Provider-Aware Fleet Ops

> [!NOTE]
> This tool applies to v3.23.0-fix.27.0 and later. The legacy shell tool is replaced by a single provider-aware Go binary. The legacy tool was a POSIX script in `Provider_Install_Linux.sh` plus a Windows `urnet-tools.ps1`. Subcommand names are unchanged. What changed is how the tool decides which provider it operates on.

## Why this exists

The legacy `urnet-tools` resolved its target from a hardcoded path. That path was `$HOME/.local/share/urnetwork-provider`. The tool had zero awareness that other providers exist on the box. On a multi-provider machine, it could act on the wrong provider entirely.

The Go rewrite makes the tool's most important guarantee structural. It never guesses which provider you mean.

## The two binaries

| Binary | What it manages |
|---|---|
| `urnet-tools` | Process and systemd providers. |
| `urnet-docker` | Docker-deployed providers. It discovers containers and delegates via `docker exec`. |

Both are cross-compiled from one Go source. The shell-to-PowerShell drift is gone.

## Command reference

| Command | What it does |
|---|---|
| `providers` | List all providers on the box. Uses JWT identity, all users. |
| `status [target]` | Show detailed status of one provider. |
| `update [target]` | Update providers to the latest release. Interactive. `--tag` pins a version. |
| `self-update` | Update the tool binary itself. It touches no providers. |
| `summary [target]` | Fleet-style summary for one provider. Shows up, dead, degraded, and connecting counts by source. |
| `report <url> [target]` | Set the hub report URL at runtime. No restart needed. `report off` disables reporting. |
| `hot-restart [target]` | Restart one provider's systemd unit. |
| `logs [target] [N]` | Show recent provider logs. N lines, default 250. |
| `version` | Print the tool version. |

### Proxy subcommands

| Command | What it does |
|---|---|
| `proxy add <file>` | Add proxies from a file. Format: `host:port[:user:pass]`. |
| `proxy clear` | Remove all proxies. |
| `proxy remove` | Remove proxies. Use `--all` or a target. |
| `proxy refresh` | Re-read the proxy source. `--force` bypasses the warmup gate. |
| `proxy add-source <url>` | Add a URL proxy source. It is fetched and cached immediately. |
| `proxy remove-source <url>` | Remove a URL proxy source. |
| `proxy health` | Show proxy health from state files. Single target. |
| `proxy traffic` | Show proxy traffic from state files. Single target. |
| `proxy remove-dead` | Remove dead or degraded proxies. Single target. |

### Provider-binary commands

The provider binary also exposes these directly. Run them inside the container or as the provider user.

| Command | What it does |
|---|---|
| `provider proxy activity` | Interactive live proxy activity monitor. Raw terminal, `q` to quit. |
| `provider proxy summary` | Up, dead, degraded, and connecting counts by source. Sources are url, file, and internal. |
| `provider print-network-id <file>` | Dump the network id. |

## Provider discovery — not path guessing

`urnet-tools providers` inventories every provider on the box:

```
UNIT                       USER   NETWORK           STATE-DIR
urnetwork-native.service   urnet  tacogonzalez3000  /home/urnet/.urnetwork
urnetwork-beta.service     urnetwork-beta beta-test /home/urnetwork-beta/.urnetwork
```

- Discovery is a process scan of `/proc` plus systemd unit enumeration. No hardcoded paths.
- Identity is JWT-derived. `network_name` and `network_id` come from decoding each provider's JWT. Paths only locate state. They never decide which provider.

## Targeting

| Flag | Selects by |
|---|---|
| `--unit <name>` | systemd unit name (system or user). |
| `--user <user>` | the OS user running the provider. |
| `--network <name>` | JWT network name, the account. |
| `--network-id <id>` | JWT network ID. Use for duplicate network names. |
| `--state-dir <path>` | explicit state directory. |

Rules:

- Multi-provider box with no target is a refusal. The command errors and prints the inventory. It never picks for you.
- Single provider with no target proceeds. It echoes the target first.
- Conflicting selectors are an error. Example: `--unit x --network y`.
- `-f` and `--force` only skip the confirm prompt. They never pick a provider. `-f` alone on a multi-provider box is still refused. `-f --all` or `-f --include a,b` is the explicit bypass.
- `--help` always prints help. It never executes anything.

## Destructive ops

`proxy clear`, `proxy remove --all`, and `uninstall` print the target and effect. Then they require a typed `yes` confirmation. `-f` and `--yes` bypass the prompt for scripts. The audit trail is always printed to stderr, even under `-f`.

## Safety properties

- `update` requires digest verification. The release tarball is SHA-256 verified against the release API digest. A missing digest refuses the update. `--tag` resolves the digest automatically.
- Staging is private. Each update uses a 0700 temporary directory. A local user cannot pre-create the stage path and swap the tarball between verify and extract.
- The binary swap is atomic. `dst.new` plus rename. Never O_TRUNC on a running executable.
- The hub install check reads ELF magic bytes. It never executes the freshly downloaded binary.
- `--help` never executes. `-n` and `--dry-run` print the plan and do nothing.
- Temp JWT scratch files are always removed.

## report and hot-restart

These two commands are NOT delegations to the provider binary. They are implemented in the Go tool itself. The provider has no `report` or `hot-restart` subcommands.

- `urnet-tools report <url> [target]` writes `~/.urnetwork/report_url` in the provider state dir. The provider's bandwidth reporter re-reads that file every tick. The change takes effect without a restart. `report off` disables reporting. The file is written 0644. A provider running as a different user than the tool can read it.
- `urnet-tools hot-restart [target]` restarts the provider's systemd unit. It uses the same typed-`yes` confirmation gate as `proxy remove` and `clear`. `-f` skips the prompt. `-n` prints the plan.

## Proxy URL sources

`proxy add-source <url>` and `proxy remove-source <url>` manage URL proxy sources. A single target is required. A source is per-provider. `add-source` fetches and probes the list immediately. `remove-source` drops the source. Previously fetched proxies keep running until `remove-dead` prunes them.

## proxy refresh --force

`refresh --force` forwards `--force` to the provider. It bypasses the warmup gate. A provider needs 8 to 12 hours of uptime before a plain refresh. In earlier builds, the gate refused even with `--force`.

## Version

`urnet-tools version`, `--version`, and `-v` print the stamped tool version. This comes from the release build. It is useful for confirming which release asset a box is running.

## Tool distribution and self-update

The Go tools are release assets. They ship as `urnet-tools-<os>-<arch>` and `urnet-docker-<os>-<arch>` on every release. The Linux and macOS installers fetch the Go binary and verify the SHA-256 digest. Docker users run `install-urnet-docker.sh`.

The tool updates itself. `urnet-tools update` refreshes the provider and the tool. `self-update` refreshes only the tool.

## Migrating scripts

- All 25 legacy subcommands dispatch identically. On single-provider boxes, nothing changes.
- On multi-provider boxes, scripts that relied on silent targeting must now pass a target. The tool refuses and prints the inventory if they do not.

## optimize is platform-aware

- Linux: socket buffers, FD limit, ephemeral-port pool, and TIME_WAIT recycling.
- Windows: `netsh` dynamic port pool and the TCP timed-wait delay registry equivalent.

## Getting the tool

| Deployment | How the tool is installed |
|---|---|
| systemd or native provider | `Provider_Install_Linux.sh` installs the Go `urnet-tools` binary. It is SHA-256 verified against the release API. |
| docker-only providers | Run `install-urnet-docker.sh`. It installs `urnet-docker` to `/usr/local/bin`, or `~/.local/bin` when not root. The same script installs `urnet-tools` with `sh -s -- urnet-tools`. |
| macOS | `Provider_Install_Mac.sh` installs the Go binary. It is SHA-256 verified with `shasum`. |

## Migration status

- Phase 1 complete: tool subcommands in Go. The installer stays shell.
- Phase 2 complete: tool distribution as Go release assets. Installers fetch them digest-verified.
- In progress: retire `urnet-tools.ps1` and the docker shell variant.
- Planned: installer logic in Go.
