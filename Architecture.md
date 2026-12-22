# Architecture

## Shadow Mesh overview

Shadow Mesh lets beacons use **multiple domains simultaneously**:

- **Dynamic domains**: add or remove domains without restarting the beacon
- **Load distribution**: spread traffic across domains
- **Resilience**: if one domain is burned, the others keep working

```mermaid
flowchart TB
    subgraph Victim["Victim Environment"]
        direction TB
        A[Beacon] -->|DNS TXT/A| B[Local DNS]
    end

    B -->|DNS| C{Root DNS}
    C -->|DNS| D{TLD}
    D --> E & F & G
    A -.->|HTTP/HTTPS| E & F & G

    subgraph Adversary["Adversary Infrastructure"]
        direction TB
        E[Listener 1<br/>ns1.evilcorp.com] -->|HTTPS Relay| H
        F[Listener 2<br/>ns1.badguys.net] -->|HTTPS Relay| H
        G[Listener 3<br/>ns1.adversary.org] -->|HTTPS Relay| H
        H[Archon Server]
        I[Operator] ==>|HTTPS| H
    end

classDef victim stroke:#0f0,stroke-width:2px
classDef adversary stroke:#f00,stroke-width:2px
class Victim victim
class Adversary adversary
```

## Component roles

| Component | Language | Role |
|-----------|----------|------|
| **Archon** | Go | Central management server. Hosts the WebUI, builder, profile store, task queue and database. Assigns profiles and runtime transport changes to listeners and beacons. Operators interact only with Archon. |
| **Listener** | Go | DNS-capable edge server deployed on public infrastructure. Serves authoritative DNS by default and can terminate profile-driven HTTP/HTTPS on the same process. Decodes beacon traffic and relays it to Archon. Multiple listeners form the Shadow Mesh. |
| **Client (Beacon)** | Go | Implant running on the target. Operates in DNS, HTTP-only or dual mode. Supports runtime transport and domain changes, listener failover, task deduplication and chunked result delivery. |
| **Stager** | C | Minimal first-stage loader. Retrieves the full beacon binary over DNS in chunks and executes it. |

## DNS resolution flow

Unkn0wnC2 acts as an **authoritative DNS server** for your domain(s):

```mermaid
flowchart TD
    A{Query for your domain?} -->|No| B[Forward to upstream DNS]
    A -->|Yes| C{Long subdomain?}
    C -->|No| D[Return random IP]
    C -->|Yes| E{Base36 encoded?}
    E -->|No| D
    E -->|Yes| F{Encrypted?}
    F -->|No| G[Process as Stager]
    F -->|Yes| H[Decrypt & Process Beacon]
    B & D & G & H --> I[Respond]
```

## HTTP/HTTPS transport flow

HTTP terminates inside the listener process and enters the same C2 message handler as DNS. This keeps registration, tasking, result assembly, Shadow Mesh delivery and Archon relay behavior identical across transports.

```mermaid
sequenceDiagram
    participant Beacon
    participant Listener
    participant Archon

    Beacon->>Listener: Profile-shaped HTTP/HTTPS registration
    Listener->>Listener: Verify path, headers, HMAC, codec, and SPKI/TLS policy
    Listener->>Archon: Report beacon through listener API
    Archon-->>Listener: ACK
    Listener-->>Beacon: Profile-shaped response

    loop Task polling
        Beacon->>Listener: HTTP task request
        Listener->>Archon: Sync pending tasks
        Archon-->>Listener: Task or ACK
        Listener-->>Beacon: Encoded task response
    end

    Beacon->>Listener: RESULT_META -> DATA -> RESULT_COMPLETE
    Listener->>Archon: Forward chunks and completion
```

In **dual mode**, the DNS A-record poll is only a side-effect-free readiness signal. The beacon fetches the task and returns results through HTTP, so a DNS poll on one Shadow Mesh node cannot strand a task that is fetched from another.
