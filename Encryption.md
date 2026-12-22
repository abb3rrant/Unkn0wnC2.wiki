# Encryption and encoding

Beacon protocol messages use **AES-256-GCM encryption**. DNS carries the ciphertext with **Base36 encoding** (a-z, 0-9) for DNS-safe labels. HTTP profiles select their request and response body codecs; the default `aes-gcm-base36` codec carries the same encrypted messages in a configurable JSON field. DNS encryption can be disabled at build time for debugging or environments where plaintext DNS is acceptable.

## Outbound (beacon to server)

```
Plaintext -> AES-GCM -> Base36 -> DNS Labels
   |            |          |          |
"CHK|abc"  [encrypted]  "3g7k2m"  "3g7k.domain.com"
```

## Inbound (server to beacon)

```
DNS TXT -> Base36 Decode -> AES-GCM -> Plaintext
   |            |            |          |
"3g7k..."   [encoded]   [encrypted]   "ACK"
```

## Detailed communication flow

```mermaid
sequenceDiagram
    participant Beacon
    participant DNS_Resolver
    participant DNS_Server
    participant Archon

    Note over Beacon: Generate check-in message
    Beacon->>Beacon: CHK|beaconID|hostname|user|os|arch|buildID
    Beacon->>Beacon: Encrypt with AES-GCM
    Beacon->>Beacon: Encode with Base36
    Beacon->>Beacon: Append timestamp for cache busting
    Beacon->>Beacon: Split into DNS labels (62-char max or payload format)

    Note over Beacon: Select domain (Shadow Mesh)
    Beacon->>Beacon: selectDomain() - rotate through domains

    Beacon->>DNS_Resolver: TXT query: <labels>.<timestamp>.domain
    DNS_Resolver->>DNS_Server: Forward TXT query

    Note over DNS_Server: Process beacon query
    DNS_Server->>DNS_Server: Extract subdomain
    DNS_Server->>DNS_Server: Strip timestamp + decorators
    DNS_Server->>DNS_Server: Base36 decode
    DNS_Server->>DNS_Server: AES-GCM decrypt
    DNS_Server->>DNS_Server: Parse message

    alt First check-in (CHK)
        DNS_Server->>DNS_Server: Register beacon locally
        DNS_Server->>Archon: POST /api/dns-server/beacon
        Archon->>Archon: Resolve build ID -> full config
        Archon->>Archon: Store beacon in database
        Archon-->>DNS_Server: 200 OK
        DNS_Server-->>DNS_Resolver: TXT: ACK (encrypted)
    else Subsequent check-in (POLL)
        DNS_Server->>DNS_Server: Update beacon LastSeen
        alt Task in queue
            DNS_Server-->>DNS_Resolver: TXT: TASK|taskID|command
            DNS_Server->>Archon: POST /tasks/delivered
        else No tasks
            DNS_Server-->>DNS_Resolver: TXT: ACK
        end
    end

    DNS_Resolver-->>Beacon: TXT response
    Beacon->>Beacon: Base36 decode -> AES-GCM decrypt
    Beacon->>Beacon: Process response (ACK/TASK/DOMAINS)
```
