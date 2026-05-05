# Advanced Deployment

This guide covers advanced Docker flags and environment variables inherited from the TechRoy/v3.23 engine.

## 1. Managing Log Ballooning
Because this fork promotes high-signal logs to the INFO level, log management is **mandatory** to prevent disk exhaustion.

Always include these flags in your `docker run` command:
```bash
--log-driver=json-file \
--log-opt max-size=1m \
--log-opt max-file=1
```
*   **`max-size=1m`**: Caps the current log file at 1MB.
*   **`max-file=1`**: Ensures only one rotation file is kept.

## 2. CPU Limiting & Stability
The `--cpus` flag can be used to prevent the provider from consuming all host resources.

```bash
--cpus=0.25
```
*   **The Stability Trade-off**: For providers on lower-end devices (e.g., small VPS instances), limiting the CPU ensures the host remains responsive.
*   **The Throughput Danger**: In high-volume environments, limiting the CPU too strictly can "starve" the signaling layer, causing contract timeouts and connection drops. Use this flag with caution if you are prioritizing throughput over host stability.

## 3. Environment Variables

| Variable | Default | Description |
| :--- | :--- | :--- |
| `ENABLE_VNSTAT` | `true` | Enables the web-based traffic monitor on port 8080. |
| `ENABLE_IP_CHECKER` | `false` | If `true`, queries and logs your public IP on startup. Useful for debugging NAT issues. |
| `BUILD` | `stable` | Set to `jwt` for token authentication. |

## 4. System Privileges
*   **`--cap-add=NET_ADMIN` & `NET_RAW`**: Required for the provider to manage the network stack and create necessary tunnels.
*   **`--sysctl net.ipv4.ip_forward=1`**: Enables kernel-level IP forwarding, which is required for tunneling traffic between your proxies and the URnetwork fabric.
