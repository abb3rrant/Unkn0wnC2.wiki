# DNS listeners

A **listener** is the DNS server beacons call back to. In Archon, a DNS server entry is that listener: it always answers DNS, and it can also serve HTTP/HTTPS profiles assigned to it (see [HTTP listeners and profiles](HTTP-Profiles)).

## Before you build one

Each listener needs:

- A **domain** you control, with NS records (glue) pointing at the listener's public IP:

  ```
  ns1.yourdomain.com  ->  YOUR_LISTENER_IP
  ns2.yourdomain.com  ->  YOUR_LISTENER_IP
  ```

  A subdomain works too as long as the DNS servers are authoritative for it:

  ```
  ns1.sub.yourdomain.com -> YOUR_LISTENER_IP
  ```

- A **public IP** the listener answers A queries with (`Server Address`)
- Network access from the listener host to **Archon** (port 8443, or whatever Archon is bound to). Tailscale is a common choice. Without this the listener cannot register beacons or fetch tasks.
- Port **53** free on the listener host (UDP and TCP). Stop `systemd-resolved` if it is holding the port.

You can run several listeners on different hosts, each on its own domain. Beacons built with several domains rotate across them (Shadow Mesh).

## Build a listener in Archon

**Listeners -> DNS Servers -> + Add DNS server**.

![Add DNS server](images/add-dns.gif)

| Field | Required | Notes |
|---|---|---|
| **Domain** | yes | The domain the listener is authoritative for. NS records are generated as `ns1.<domain>` and `ns2.<domain>`. |
| **Server Address** | yes | Public IP returned in A answers. |
| **Encryption key** (Advanced) | no | Shared key for beacon traffic. Leave empty to auto-generate. Beacons built against this listener embed the key, so changing it later means rebuilding beacons. |
| **Enable DNS forwarding** (Advanced) | no | Forward queries that are not C2 traffic to an upstream resolver. Off by default. It is recommended to leave forwarding disabled: an open forwarder can be abused for DNS amplification. |
| **Upstream DNS** (Advanced) | no | Upstream resolver used when forwarding is on (default `8.8.8.8:53`). |

Click **Build DNS server**. Archon compiles the listener binary for your domain, saves the build and registers the DNS server in the engagement. The build artifact and log appear on the **Payloads** page under Saved Builds; download the `dns-server` binary from there.

## Deploy the listener

Copy the binary to your public host and start it:

```bash
# Stop systemd-resolved if using DNS port 53
sudo systemctl stop systemd-resolved

sudo ./dns-server
```

A systemd unit:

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

The listener binds DNS on port 53. It also binds one HTTP/HTTPS socket for each HTTP profile that Archon assigns to it, and pulls its assignments from Archon every 60 seconds. Keep the host's firewall open for 53 and for any HTTP profile ports you assign.

If the listener cannot reach Archon it keeps serving DNS with its last known configuration; it just cannot pick up new tasks or assignments.

## Verify it

From a machine outside your network:

```bash
# Should be answered by the listener (NS/A for your domain)
dig NS yourdomain.com @ns1.yourdomain.com
dig A ns1.yourdomain.com @8.8.8.8

# A random non-C2 label gets a random IP (or forwards upstream)
dig A not-a-beacon.yourdomain.com @ns1.yourdomain.com
```

In Archon, open the listener from the Listeners table. The header shows domain, address, status and last check-in. The listener reports its status on check-in, so a new listener shows `last check-in` once the first beacon or health check reaches it.

![Listener detail](images/listener-detail.png)

## The listener page

| Section | What it shows |
|---|---|
| **Transport** | DNS is authoritative for the domain. HTTP shows which profiles are assigned (or that it serves DNS only). |
| **HTTP Listeners on this host** | What the listener reports it is actually serving right now, including why a profile is not running (for example a port already in use or a certificate that does not match its pin). |
| **Assigned HTTP Profiles** | Pick a stored profile and click **Assign** to serve it on this listener; **Manage Profiles** opens the profile editor. A **Cover site** can be attached to the profile: a folder (with `index.html` at its root) served for paths that are not C2 URIs. |

Assignments are delivered on the listener's next sync (within a minute) and applied without a restart. A change to bind address, port, scheme or certificate makes that listener rebind itself.

## Shadow Mesh: several domains

Add more DNS servers under **Listeners**, each with its own domain. When building a beacon, select every DNS server it should embed. On a live beacon, open the beacon page -> **Overview -> Transport** and check or uncheck **DNS Domains**, then **Apply To Beacon**. The beacon picks up the new list without a restart and rotates through the active domains.

## Rebuilding and removing

- Rebuilding an existing domain reuses the listener record. A domain owned by another engagement is refused with `409`.
- Deleting a DNS server in Archon removes the listener record; stop the listener process on the host as well. Beacons that pointed at it keep their history but lose that DNS server reference.
- Deleting an engagement is refused while it still owns beacons or DNS servers.
