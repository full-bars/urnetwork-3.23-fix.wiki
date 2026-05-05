# Advanced Deployment

This guide covers advanced Docker flags and environment variables inherited from the TechRoy/v3.23 engine.

## 1. Managing Log Ballooning
Because this fork promotes high-signal logs to the INFO level, log management is **mandatory** to prevent disk exhaustion.

Always include these flags in your `docker run` command:
```bash
--log-driver=json-file \
--log-opt max-size=100m \
--log-opt max-file=3
```
*   **`max-size=100m`**: Caps the current log file at 100MB.
*   **`max-file=3`**: Ensures only three rotation files are kept (300MB total).

### ⚠️ Limitations:
By capping the log size, you will **lose older log history** once the 300MB limit is reached. If you are debugging a problem that only occurs once every few days, you may need to increase the `max-file` count or use a dedicated logging solution like Grafana Loki.

## 2. CPU Limiting & Stability
The `--cpus` flag can be used to prevent the provider from consuming all host resources.

```bash
--cpus=1.0
```
*   **The Stability Trade-off**: For providers on lower-end devices (e.g., small VPS instances), limiting the CPU ensures the host remains responsive.
*   **The Throughput Danger**: In high-volume environments, limiting the CPU too strictly can "starve" the signaling layer, causing contract timeouts and connection drops. 

### ⚠️ IMPORTANT: High-Volume Disclaimer
If you are operating an extremely high-volume node (e.g., managing **1,000+ concurrent proxies**), you should **remove the CPU limit entirely** or set it to at least `2.0` or higher. 

At this scale, the overhead of managing thousands of simultaneous connection handshakes and contract refills requires more than a single core's worth of cycles. Using a strict `--cpus=1.0` limit with 1,000+ proxies is a primary cause of `oob err = Timeout` crashes, as the signaling thread cannot get enough CPU time to process responses before they expire.

## 3. Environment Variables

| Variable | Default | Description |
| :--- | :--- | :--- |
| `ENABLE_VNSTAT` | `true` | Enables the web-based traffic monitor on port 8080. |
| `ENABLE_IP_CHECKER` | `false` | If `true`, queries and logs your public IP on startup. Useful for debugging NAT issues. |
| `BUILD` | `stable` | Set to `jwt` for token authentication. |

## 4. System Privileges
*   **`--cap-add=NET_ADMIN` & `NET_RAW`**: Required for the provider to manage the network stack and create necessary tunnels.
*   **`--sysctl net.ipv4.ip_forward=1`**: Enables kernel-level IP forwarding, which is required for tunneling traffic between your proxies and the URnetwork fabric.
