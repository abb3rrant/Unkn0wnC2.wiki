# Detection

> [!IMPORTANT]
> Most IDS rules use `track by_src`, which aggregates ALL queries from a source IP regardless of domain. **Shadow Mesh does NOT evade these rules. Only timing does.**

| Rule type | Threshold | Queries to evade |
|-----------|-----------|------------------|
| High volume DNS | 30/60s | < 0.5/min |
| Large query detection | 10/60s | < 0.16/min |
| TXT record abuse | 30/60s | < 0.5/min |

```
# Example Suricata threshold
threshold:type both, track by_src, count 10, seconds 60;
```
