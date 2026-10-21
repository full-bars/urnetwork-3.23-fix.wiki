# Operational Monitoring

This fork promotes critical connection events to the standard INFO log level, allowing you to monitor high-volume proxy environments without enabling verbose debugging.

## 1. Interpreting "High-Signal" Logs

Standard UrNetwork logs are often either too quiet or too "noisy." We have promoted specific events to help you see the "heartbeat" of your node:

*   **`[net][s]select`**: This represents a successful proxy connection handshake. In a healthy high-volume node, you should see a steady stream of these lines.
*   **`[contract]create`**: Logs every time a new contract is requested from the signaling layer.
*   **`oob err`**: Logs signaling failures. See the [Troubleshooting Guide](Troubleshooting) for details on specific OOB errors.

## 2. Watching Traffic and the Fleet

The old vnStat page, the port 8080 web server and the container stats script have been removed. Nothing listens on a port by default.

To watch traffic, connection counts and health, use the Prometheus `/metrics` endpoint:

```bash
urnet-tools metrics on
```

Then start the Monitoring bundle (Prometheus plus Grafana) on any machine that can reach your nodes. One Grafana page then shows the whole fleet. The steps are in [Monitoring](Monitoring). In Docker, set `URNETWORK_METRICS` instead; see [Docker Deployment](Docker-Deployment).

`ENABLE_VNSTAT` is still accepted so old compose files do not break. It starts nothing and only logs a warning.
