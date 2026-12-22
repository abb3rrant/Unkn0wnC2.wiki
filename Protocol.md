# Protocol

## Build ID system

At build time, Archon generates a **6-character base36 build ID** (for example `k7m2x9`) and embeds it in the beacon binary. The beacon sends this ID in the `BeaconName` field during CHK registration, with no wire protocol change. Archon resolves the full build configuration (sleep intervals, jitter, payload format, encryption, and so on) from its database, so the beacon never needs to transmit its full build config over the wire.

## Beacon to listener messages

All transports use the same pipe-delimited control protocol. A five-digit timestamp is appended automatically by the client as the last field; DNS uses it for cache busting and the shared parser uses it to preserve DATA payloads that contain pipe characters.

| Message | Format | Description |
|---------|--------|-------------|
| **CHK** | `CHK\|beaconID\|hostname\|user\|os\|arch[\|buildID]` | Full check-in (first contact). Registers the beacon with its host info. The optional `buildID` field (6-char base36) lets Archon look up the full build config. |
| **POLL** | `POLL\|beaconID` | Lightweight check-in (all later contacts). Only sends the beacon ID to poll for tasks. |
| **STATUS** | `STATUS\|beaconID\|status` | Status update, sent when the beacon enters a new state (for example `exfiltrating`, `active`). |
| **RESULT_META** | `RESULT_META\|beaconID\|taskID\|totalSize\|totalChunks` | Announces an incoming chunked result. Sent before any DATA chunks. |
| **DATA** | `DATA\|beaconID\|taskID\|chunkIndex\|totalChunks\|chunkData` | A single result chunk (1-indexed). Chunk data may contain pipe characters. In Shadow Mesh, chunks from the same task may arrive at different listeners; Archon reassembles regardless of source. |
| **RESULT_COMPLETE** | `RESULT_COMPLETE\|beaconID\|taskID\|totalChunks` | Signals all chunks have been sent. Archon marks the task complete only after receiving this. |

## Listener to beacon responses

DNS returns responses in TXT records, encrypted and base36-encoded to match the beacon's build config. HTTP returns the same plaintext protocol response through the profile's response-body codec and status/header shape.

| Response | Format | Description |
|----------|--------|-------------|
| **ACK** | `ACK` | No pending tasks, or message received successfully. |
| **TASK** | `TASK\|taskID\|command` | Deliver a task. The full response (including task ID and command) must fit in about 210 characters after encoding. |
| **REREG** | `REREG` | Returned in response to a POLL from an unknown beacon ID. Tells the beacon to send a full CHK to re-register. |
| **update_domains** | `update_domains:["a.com","b.net"]` | Delivered as a task. Replaces the beacon's active domain list for Shadow Mesh rotation. |
| **update_transport** | `update_transport:{"mode":"http",...}` | Delivered as a fire-and-forget task. Applies a validated DNS, HTTP or dual transport configuration without restarting the beacon. |

## Stager protocol

The stager is a minimal C loader that retrieves the full beacon binary over DNS in chunks.

| Direction | Message | Format | Description |
|-----------|---------|--------|-------------|
| Stager to server | **STG** | `STG\|clientIP\|os\|arch` | Initialize a stager session. The server returns binary metadata. |
| Server to stager | **META** | `META\|sessionID\|totalChunks` | Session info with the total chunk count for the binary. |
| Stager to server | **CHUNK** | `CHUNK\|chunkIndex\|clientIP\|sessionID` | Request a specific binary chunk (0-indexed). |
| Server to stager | **CHUNK** | `CHUNK\|base64data` | The requested chunk data, base64-encoded. |

DNS servers cache the full beacon binary locally after the first sync with Archon, so stager delivery keeps working even if the Archon connection is temporarily lost.

## Exfil protocol

The beacon's built-in `exfil` command uses a label-encoded protocol with an `EX` prefix. Each DNS query carries a structured envelope and payload:

```
EX<envelope>.<payload_labels>.<domain>
```

| Frame | Description |
|-------|-------------|
| **INIT** | File metadata: filename, size, chunk count. The envelope contains the session tag and flags. |
| **DATA** | File data chunk. The payload is the raw file bytes, encrypted if configured. |
| **COMPLETE** | Transfer complete signal. The payload is `0`. |

**Envelope structure** (9 bytes, encrypted with AES-GCM if enabled):

- Version (1 byte): protocol version
- Flags (1 byte): frame type, encryption, record type
- Session Tag (3 bytes): random per-transfer identifier
- Counter (4 bytes): frame sequence number

Each frame receives an ACK from the DNS server before the next one is sent. Failed frames are retried automatically.

## Result delivery (3-phase protocol)

When a beacon executes a command, the output is returned with a 3-phase chunked protocol:

```
1. RESULT_META     -- "I have N chunks of X bytes for task T"
2. DATA (x N)      -- one chunk per transport exchange, with jitter between each
3. RESULT_COMPLETE -- "All chunks sent for task T"
```

In Shadow Mesh mode, chunks from the same task may arrive at **different listeners**. Each listener forwards chunks to Archon independently, and Archon reassembles the full result regardless of source or carrier. The task is marked complete only when Archon receives RESULT_COMPLETE.
