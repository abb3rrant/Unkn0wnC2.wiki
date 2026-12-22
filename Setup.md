# Setup

Everything needed to go from a fresh server to a beacon checking in. The [Usage](Usage) page covers the web UI in detail.

## Prerequisites

- Linux server with a public IP (for the listener)
- One or more domains you control, with NS records pointing at the listener IP
- Go 1.26.11+ and GCC with the required cross-compilers (the build script checks all dependencies)

**Archon Server:** 2 CPU / 2 GB RAM minimum. 4 GB recommended if exfiltrating large files with aggressive timings.
**Listeners:** 1 CPU / 512 MB RAM is sufficient.

## 1. Configure DNS

Set up **glue records** for each domain. Point NS1 and NS2 to your DNS server IP:

```
ns1.yourdomain.com  ->  YOUR_SERVER_IP
ns2.yourdomain.com  ->  YOUR_SERVER_IP
```

You may also use a subdomain for your DNS servers. Ensure your records are set up appropriately for the DNS servers to be authoritative for the desired subdomain.

```
ns1.sub.yourdomain.com -> YOUR_SERVER_IP
```

## 2. Install Archon

The Archon server should be hosted privately, either in a VPC or over Tailscale.

```bash
git clone https://github.com/abb3rrant/Unkn0wnC2
cd Unkn0wnC2
sudo ./build.sh
```

<details>
<summary>What the build script does</summary>

- Compiles and installs Archon to `/usr/bin/unkn0wnc2`
- Installs the update script to `/usr/bin/unkn0wnc2-update`
- Auto-generates secure credentials (displayed once -- **save them!**)
- Creates TLS certificates
- Sets up the WebUI and builder dependencies in `/opt/unkn0wnc2/`
- Creates a systemd service file

</details>

## 3. Start Archon

```bash
# Using systemd (recommended)
sudo systemctl enable --now unkn0wnc2

# Or manually
sudo unkn0wnc2 --bind-addr 0.0.0.0 --bind-port 8443

# Debug mode with verbose logging
sudo unkn0wnc2 --bind-addr 0.0.0.0 --bind-port 8443 --debug
```

## 4. Sign in

Open `https://<archon-ip>:8443/` and log in with the credentials printed by the build script.

![Login](images/login.png)

Change the admin password and add operator accounts under **Settings -> Users** before doing anything else.

## 5. Add a DNS listener

Go to **Listeners** and click **+ Add DNS server**.

![Add DNS server](images/add-dns.gif)

| Field | What it is |
|---|---|
| **Domain** | The domain this listener is authoritative for. NS records are auto-generated as `ns1.<domain>` and `ns2.<domain>`. |
| **Server Address** | The public IP the listener answers A queries with. |
| **Encryption key** (Advanced) | Leave empty to auto-generate. It must match the key embedded in beacons built against this listener. |
| **Forwarding** (Advanced) | Forward non-C2 queries to an upstream resolver. It is recommended to disable DNS forwarding during the listener build to avoid amplification abuse. |

Click **Build DNS server**. Archon queues a build task; when it finishes, the listener binary is available from the Listeners table. Deploy `dns-server` on your public server and start it:

```bash
# Stop systemd-resolved if using DNS port 53
sudo systemctl stop systemd-resolved

# Run listener (DNS, plus any assigned HTTP/HTTPS profiles)
sudo ./dns-server
```

<details>
<summary>Create a systemd service for the listener</summary>

```bash
sudo tee /etc/systemd/system/dns-server.service << 'EOF'
[Unit]
Description=Unkn0wnC2 Listener
After=network.target

[Service]
Type=simple
ExecStart=/path/to/dns-server
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
EOF

sudo systemctl daemon-reload
sudo systemctl enable --now dns-server
```
</details>

Each listener also needs to reach Archon on its configured IP and port. Tailscale is a good option for this.

### HTTP profiles (optional)

An HTTP profile adds an HTTP/HTTPS socket to the same listener process. The beacon's `host` controls where it connects, while `host_header` controls the wire-visible `Host` value. For HTTPS, generate or select a certificate and embed the matching `tls.spki_sha256` pin in the beacon profile.

Profiles live under **Listeners -> HTTP Profiles**. To attach one to a listener, open the listener from the Listeners table, pick a profile under **Assigned HTTP Profiles** and click **Assign**. A static cover site can be attached to the profile too (a folder with `index.html`; only paths that are not C2 URIs are served).

![Listener detail](images/listener-detail.png)

> [!NOTE]
> Request-header presence and order are exact because the beacon writes HTTP manually. Response-header values and omissions are configurable, but Go controls response-header serialization order.

See the [HTTP transport reference](https://github.com/abb3rrant/Unkn0wnC2/blob/main/docs/http-transport.md) for the profile document, endpoint table and deployment steps.

## 6. Build a beacon

Go to **Payloads** and fill in the Beacon Client form:

1. Pick the DNS servers to embed (beacons rotate through the selected domains).
2. Choose platform (Linux / Windows) and architecture.
3. Pick the transport: DNS only, HTTP only, or dual.
4. Optionally adjust check-in timing, payload format, encryption and max payload size under the advanced options.
5. Click build and download the binary from **Saved Builds**.

![Payloads](images/builder.png)

## 7. Catch a beacon

Run the beacon on a test host you own. On its first check-in it appears on the **Dashboard** and its own page records check-in activity, transport and details. See [Usage](Usage) for the beacon page and [Commands](Commands) for what you can send.

## Updating

```bash
cd Unkn0wnC2
git pull
sudo ./update.sh
```

## Where things are

| What | Where |
|---|---|
| Archon binary | `/usr/bin/unkn0wnc2` |
| Update script | `/usr/bin/unkn0wnc2-update` (and `update.sh` in the repo) |
| Web UI and builder files | `/opt/unkn0wnc2/` |
| systemd service | `unkn0wnc2.service` |
