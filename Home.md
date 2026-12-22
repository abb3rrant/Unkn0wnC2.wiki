# Unkn0wnC2 Wiki

Unkn0wnC2 is a DNS and HTTP command and control framework for authorized red team operations and detection engineering. **Archon** is the controller: a server with a web UI, a payload builder, a task queue and a database. **Listeners** are DNS/HTTP edge servers that beacons call back to.

![Dashboard](images/dashboard.png)

## What makes it different

- **Malleable timing**: beacon check-in and result exfiltration intervals are configurable, so large outputs are spread over time instead of leaving in one burst.
- **Shadow Mesh**: a beacon can rotate across multiple domains and switch them at runtime without a restart.
- **DNS, HTTP or dual transport**: choose at build time or change on a live beacon. Dual mode keeps DNS quiet (readiness signal only) and carries tasks and results over HTTP.
- **Malleable HTTP profiles**: URIs, methods, header set and order, user agents, body codecs, response headers and status codes are profile driven.
- **Malleable payload format**: shape DNS query labels into realistic looking patterns (for example `api-v2-XXXXXXXX.cdn-XXXXXXXX.domain.com`).
- **Encrypted protocol**: AES-256-GCM for messages, base36 labels for DNS.

## Documentation

| Page | What it covers |
|---|---|
| [Setup](Setup) | Install Archon, configure DNS, deploy a listener, build and run the first beacon |
| [DNS listeners](DNS-Listeners) | Build, deploy and verify DNS servers, Shadow Mesh domains, the listener page |
| [HTTP listeners and profiles](HTTP-Profiles) | HTTP/HTTPS transport, profile authoring, TLS pins, assigning profiles, live transport changes |
| [MCP server](MCP) | Hosted /mcp endpoint, the Connect an Agent wizard, scoped tokens, the stdio binary and the tool reference |
| [Usage](Usage) | The web UI walkthrough with screenshots and GIFs |
| [Commands](Commands) | Shell commands and built-in beacon commands (BOF, exfil, setvar, ...) |
| [Architecture](Architecture) | Components, Shadow Mesh, DNS and HTTP transport flows |
| [Protocol](Protocol) | Message formats, stager, exfil and result delivery |
| [Encryption](Encryption) | Encryption, encoding and the wire flow |
| [Malleable Payloads](Malleable-Payloads) | Payload formats, capacity and max payload size |
| [Malleable Timing](Malleable-Timing) | Timing parameters and transfer time estimates |
| [Detection](Detection) | Detection thresholds and what Shadow Mesh does not evade |

## Quick links

- Source and issues: https://github.com/abb3rrant/Unkn0wnC2
- HTTP profile reference: https://github.com/abb3rrant/Unkn0wnC2/blob/main/docs/http-transport.md
- BOF loader notes: https://github.com/abb3rrant/Unkn0wnC2/blob/main/docs/bof.md

> [!CAUTION]
> **FOR AUTHORIZED SECURITY TESTING ONLY.** Get explicit written authorization before deploying. Use only in controlled environments you own or are contracted to test. The author is not responsible for misuse.
