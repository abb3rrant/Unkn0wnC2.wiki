# Malleable payload format

The **Payload Format** option in the Payloads builder lets you disguise beacon DNS queries by defining a template for the subdomain structure. Instead of raw base36 labels, the encoded data is woven into a pattern of your choosing.

## How it works

The format string uses `X` characters as data slots and any other characters as literal decorators. Dots (`.`) become DNS label separators.

| Format template | Example query |
|----------------|---------------|
| *(empty, default)* | `k7m2x9a4b1c3.e8f2g5h7j6.domain.com` |
| `XXXX-XXXX.XXXX-XXXX` | `k7m2-x9a4.b1c3-e8f2.domain.com` |
| `api-v2-XXXXXXXX.cdn-XXXXXXXX` | `api-v2-k7m2x9a4.cdn-b1c3e8f2.domain.com` |
| `XXXXXXXXXXXX.assets.static` | `k7m2x9a4b1c3.assets.static.domain.com` |

## Capacity and constraints

- Each `X` in the format carries one base36 character of encoded data
- Each DNS label (segment between dots) must be <= 63 characters (RFC 1035)
- Total FQDN must be <= 253 characters (RFC 1035)
- Payload format applies to **POLL and DATA queries only**. CHK (registration) always uses default label encoding to avoid a chicken-and-egg problem: the server has to decode CHK to learn the beacon's format.

## Max payload size calculation

The maximum raw bytes per DNS query depends on encryption, subdomain budget and payload format:

```
encoded_size = (overhead + raw_bytes) * 1.6   (base36 expansion factor)
encoded_size must fit within available subdomain space
```

| Setting | Overhead | Notes |
|---------|----------|-------|
| Encrypted (AES-GCM) | 63 bytes | 28 bytes AES-GCM (nonce + tag) + 35 bytes framing |
| Unencrypted (base36 only) | 35 bytes | Framing + timestamp only |

**Available subdomain space** is determined by (in priority order):

1. **Payload Format**: if set, the number of `X` slots is the budget
2. **Max Subdomain Length**: if set (> 0), this value is the budget
3. **Default**: `253 - len(domain)` characters (full FQDN limit minus the domain)

**Formula:**

```
max_raw_bytes = (subdomain_budget * 5/8) - overhead
```

**Examples** (encryption enabled, overhead = 63):

| Domain length | Subdomain budget | Max raw bytes/query | Notes |
|---------------|-----------------|---------------------|-------|
| 20 chars | 233 (default) | ~83 bytes | Default, no format |
| 20 chars | 120 (explicit) | ~12 bytes | Restricted subdomain length |
| -- | 160 X-slots (format) | ~37 bytes | Custom payload format |
| -- | 80 X-slots (format) | -- | Too small for data; format applies to CHK only, DATA falls back to default |

The builder UI shows warnings when a payload format is too small to carry task output (below 104 X-slots encrypted, 58 unencrypted). In that case check-ins use the format for traffic shaping, but task results automatically fall back to default base36 labels.
