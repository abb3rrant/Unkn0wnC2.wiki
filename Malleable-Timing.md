# Malleable timing

All timing parameters are configurable in the Payloads builder to balance **stealth vs. throughput**.

| Component | Parameter | Default | Purpose |
|-----------|-----------|---------|---------|
| **Stager** | jitter_min/max_ms | 60000-120000 | Delay between bursts |
| Stager | chunks_per_burst | 5 | Chunks before pause |
| Stager | burst_pause_ms | 120000 | Pause between bursts |
| Stager | max_retries | 5 | Retry attempts |
| **Beacon** | sleep_min/max | 60-120s | Check-in interval (randomized within range) |
| Beacon | exfil_jitter_min/max_ms | 1000-2000 | Delay between exfil chunks |
| Beacon | exfil_chunks_per_burst | 10 | Result chunks before pausing |
| Beacon | exfil_burst_pause_ms | 5000 | Pause between result bursts |

## Transfer time calculations

**Formula:** `time = chunks * RTT + bursts * (avg_jitter + burst_pause)`

| Scenario | Chunks | Bursts | Est. time |
|----------|--------|--------|-----------|
| Stager (defaults) | 100 | 20 | ~6 min |
| Exfil (defaults) | 100 | 20 | ~48 min |

Slower is stealthier. Faster is noisier.
