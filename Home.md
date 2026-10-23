# Welcome to the UrNetwork v3.23 Fix Wiki

This wiki documents the heavily customized **v3.23-fix** fork of the UrNetwork provider running a modernized hybrid engine based on the stable 3.23 build with all modern features supported. It is tuned for people who run large proxy lists and many nodes.

> [!TIP]
> **New here? Start here.** Four steps cover most operators.
>
> 1. **Install.** Follow [Installation](Installation) for Linux, macOS or Windows. Docker users go to [Docker Deployment](Docker-Deployment).
> 2. **Add your proxies.** Run `urnet-tools proxy add <file>`. See [Adding Proxies](Adding-Proxies).
> 3. **Check that it works.** Run `urnet-tools status`, then `urnet-tools logs`. A client ID in the log means you are connected. If not, see [Troubleshooting](Troubleshooting).
> 4. **Update.** Run `urnet-tools update`. Linux and Windows installs can also update on a timer; see [Installation](Installation).

> [!NOTE]
> **Bittensor: do I need to do anything?** Almost certainly not on your nodes. To be paid on Subnet 25 you sign one message, once, from your own computer. Everything else about Bittensor is optional. Read the short answer in [Bittensor Quick Start](Bittensor-Quick-Start).

The final v34 tag is **v3.23.0-fix.34.3**, the Bittensor Subnet 25 mainnet release.

## All pages

### Get started
- [Installation](Installation): Linux, macOS and Windows installers and the `urnet-tools` commands.
- [Docker Deployment](Docker-Deployment): run one container.
- [Multi-Container Scaling](Multi-Container-Scaling): several containers on one host.
- [Adding Proxies](Adding-Proxies): load a proxy list on each OS, including the Windows `.txt.txt` trap.
- [OpenRC](OpenRC): Alpine and other OpenRC installs.
- [FreeBSD](FreeBSD): the FreeBSD `rc.d` service.

### Bittensor (Subnet 25)
- [Bittensor Quick Start](Bittensor-Quick-Start): do I need to do anything? Start here.
- [Bittensor Head Tier](Bittensor-Head-Tier): the optional higher tier.
- [Bittensor Glossary](Bittensor-Glossary): plain meanings of the terms.
- [Bittensor Operations](Bittensor-Operations): running a provider on SN25.
- [Bittensor Hotkey Delegation](Bittensor-Hotkey-Delegation): sign a consent or delegate to a hotkey.
- [Bittensor Claim Daemons](Bittensor-Claim-Daemons): claim epochs automatically.
- [Bittensor Fleet](Bittensor-Fleet): register a head fleet.
- [Multi-Operator](Multi-Operator): one provider per operator.

### Run and manage
- [Configuration](Configuration): every environment variable.
- [urnet-tools (Go)](urnet-tools-go): manage a node or a fleet from one CLI.
- [urnet-docker (Host-Side Tool)](urnet-docker): manage provider containers from the Docker host.
- [Proxy Management](Proxy-Management): file lists, add and remove, health and traffic views.
- [Proxy URL Sources](Proxy-URL-Sources): live proxy-list URLs and runtime source commands.
- [Proxy Hot-Reload](Proxy-Hot-Reload): add and remove proxies without a restart.
- [HotSwap](HotSwap): update the binary with no gap where no provider runs.
- [Dual-Stack](Dual-Stack): IPv4 and IPv6 together.
- [H3 Auto](H3-Auto): scale H3 proxies by memory pressure.
- [Node Identity](Node-Identity): the label your node shows in the Client Manager.
- [Advanced Deployment](Advanced-Deployment): Docker flags, log limits and host networking.

### Monitoring and tuning
- [Monitoring](Monitoring): the Prometheus `/metrics` endpoint and the Grafana bundle. This is the fleet view.
- [Operational Monitoring](Operational-Monitoring): the key log lines and where traffic stats live.
- [High-Volume Performance Tuning](High-Volume-Performance-Tuning): profiles, contracts and timeouts.
- [Traffic Amplification](Traffic-Amplification): how contract tuning raises billable traffic.

### Security and admission
- [Proxy Admission Pipeline](Proxy-Admission-Pipeline): stage probes, MITM detection and the auth gate.
- [Egress Security Policy (DPI)](Egress-Security-Policy): CFAA reputation, DMCA BitTorrent detection and the web-standard matcher.

### Fix problems and look things up
- [Troubleshooting](Troubleshooting): common errors and fixes.
- [Log Message Reference](Log-Message-Reference): what each log line means.

### For contributors
- [Project Structure](Project-Structure): directory layout.
- [CI and Release Process](CI-and-Release-Process): workflows, the pre-tag check and how a release is cut.
- [Installer Matrix CI](Installer-Matrix-CI): how the installers are tested.

## 🚀 Docker Quick Start

The v33 entrypoint selects the login with `AUTH`. `AUTH=authcode` uses `AUTHCODE` (also accepted as `URNETWORK_AUTH_CODE`); `AUTH=userpass` uses `USER_AUTH` and `PASSWORD`. The legacy `BUILD=stable|nightly|jwt` selector still works and wins on a conflict.

```bash
docker run -d \
  --name=urnetwork \
  --pull=always \
  --restart=unless-stopped \
  --cap-add=NET_ADMIN \
  --cap-add=NET_RAW \
  --sysctl net.ipv4.ip_forward=1 \
  -e AUTH=authcode \
  -e AUTHCODE='YOUR_AUTH_CODE_HERE' \
  -v urnetwork_data:/root/.urnetwork \
  -v /path/to/your/proxy.txt:/app/proxy.txt \
  ghcr.io/full-bars/urnetwork-3.23-fix:latest
```

Mount `/root/.urnetwork` on a persistent volume. Without it, every container restart creates a new provider identity.

vnStat, the CGI stats page and container port 8080 are retired. There is no inbound service port; the Prometheus `/metrics` listener binds `9100` inside the container and is reachable only if you publish it. For a higher-volume container add the log limits from [Docker Deployment](Docker-Deployment).

Multi-operator containers set `ALL_OPERATORS=1` and leave `AUTH` unset; the operator variables are listed in [Configuration](Configuration) and [Multi-Operator](Multi-Operator).

### 💡 Resource Usage Tips

- **Log Management**: set `--log-driver=json-file --log-opt max-size=10m --log-opt max-file=3` to keep logs from consuming the disk. This is strongly recommended.
- **CPU Limiting**: on a small VPS, `--cpus=1.0` keeps the provider from monopolizing the host, but a cap that is too tight for the proxy count can starve the signaling layer and cause contract timeouts. Only set a cap you have measured the provider staying under.

> [!IMPORTANT]
> If you manage **1,000+ proxies**, do **not** set a CPU limit. Strict CPU capping at high volume is a primary cause of signaling timeouts and dropped connections.

## 🛠 Support & Contributions

If signaling timeouts or connection instability persist after applying a tuning profile, start with the [High-Volume Performance Tuning](High-Volume-Performance-Tuning) troubleshooting section, then check [Troubleshooting](Troubleshooting).
