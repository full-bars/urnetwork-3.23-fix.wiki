# Troubleshooting Guide

High-volume networking introduces specific failure modes related to resource exhaustion and signaling congestion.

## 1. Common OOB (Out-of-Band) Errors

The signaling layer is responsible for contract creation and connection handshaking.

| Error | Cause | Recommended Action |
| :--- | :--- | :--- |
| `oob err = Timeout` | The signaling response took >60s. | Check for network congestion or CPU starvation. |
| `oob err = Invalid` | Authentication token (JWT) or credentials failed. | Verify your `<AUTH-CODE>` or email/pass. |
| `exit could not create contract` | Repeated timeouts prevented contract initialization. | See [Performance Tuning](High-Volume-Performance-Tuning). |

## 2. Resource Exhaustion

### Disk Space (Log Ballooning)
UrNetwork logs are notoriously "chatty." Without management, they can grow to several gigabytes in hours.
*   **Symptoms**: "No space left on device" errors, system instability.
*   **Fix**: Always use Docker log rotation flags (see [Advanced Deployment](Advanced-Advanced-Deployment)).

### CPU Starvation
In high-volume environments, a pegged CPU can delay the processing of OOB signaling packets.
*   **Symptoms**: Frequent `Timeout` errors despite a stable network.
*   **Fix**: If using `--cpus`, ensure the limit is high enough to handle the signaling overhead of your proxy list.
