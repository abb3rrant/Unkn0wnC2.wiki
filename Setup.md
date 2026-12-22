# Setup

The short version of getting Unkn0wnC2 running. The README covers every option and the protocol details.

## What you need

- A Linux server with a public IP for the listener
- One or more domains you control, with NS records pointing at the listener IP
- Archon: 2 CPU / 2 GB RAM minimum (4 GB for large exfil). Listener: 1 CPU / 512 MB
- Go 1.26.11+ and GCC with cross-compilers (the build script checks them)

## 1. Point DNS at your listener

Create glue records for each domain:

```
ns1.yourdomain.com  ->  YOUR_LISTENER_IP
ns2.yourdomain.com  ->  YOUR_LISTENER_IP
```

## 2. Install Archon

```bash
git clone https://github.com/abb3rrant/Unkn0wnC2
cd Unkn0wnC2
sudo ./build.sh
```

The script builds Archon, installs it to `/usr/bin/unkn0wnc2`, puts the web UI and builder files in `/opt/unkn0wnc2/`, creates TLS certificates, installs a systemd service and prints the admin credentials once. Save them.

## 3. Start Archon

```bash
sudo systemctl enable --now unkn0wnc2
```

Or run it in the foreground:

```bash
sudo unkn0wnc2 --bind-addr 0.0.0.0 --bind-port 8443
```

Archon serves HTTPS on port 8443. Keep it on a private network or Tailscale.

## 4. Open the web UI

Browse to `https://<archon-ip>:8443/` and sign in with the admin credentials.

## 5. First steps

1. **Listeners** -> **Add DNS server**: enter your domain. This is the server beacons call back to.
2. Deploy the `dns-server` listener on your public server and start it.
3. **Payloads** -> **Beacon Client**: select the DNS server, choose platform and architecture, then build.
4. Run the beacon on a test host. It appears on the **Dashboard**.

## Where things are

| What | Where |
|---|---|
| Archon binary | `/usr/bin/unkn0wnc2` |
| Web UI and builder files | `/opt/unkn0wnc2/` |
| systemd service | `unkn0wnc2.service` |
