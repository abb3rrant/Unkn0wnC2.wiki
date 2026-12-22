# Usage

The basics of the web UI. Every page is in the sidebar on the left.

## Sign in

Open `https://<archon-ip>:8443/`. After the first login, change the admin password and add operator accounts in **Settings**.

## Engagements

Everything in Archon belongs to an engagement. The selector at the top of the sidebar shows the active one.

- Operators only see the engagements they have been granted (Settings -> Engagements).
- Switching engagements asks for confirmation and reloads every page into that engagement's beacons, tasks and results.

## Dashboard

Shows active beacons, DNS servers, pending tasks and completed results for the active engagement. Use the chips, search and OS filter to narrow the beacon list, or click a row to open the beacon.

## Listeners

Listeners are the DNS servers beacons call back to. Add one with the **Add DNS server** panel (domain, address, encryption key). HTTP profiles can be assigned to a listener from its detail page to give beacons an HTTP/HTTPS fallback.

## Payloads

Build a beacon client:

1. Pick the DNS servers to embed.
2. Choose platform (Linux / Windows) and architecture.
3. Set the check-in interval and transport (DNS only, HTTP only or dual).
4. Build. The binary shows up under saved builds for download.

## Beacon page

One host in one place: status, check-in activity, transport, details, and the commands sent to it. Use **Send command** to task that beacon.

## Sending commands

Use **Send command** on a beacon, **New task** on the Tasks page, or press `Ctrl+K` anywhere.

- Pick one or more beacons.
- Type a shell command, or a `bof:<name>` BOF command.
- Switch to **Load BOF file** to send a BOF from disk instead.

## Tasks

**Tasks** lists every task across the engagement with status chips and search. Click a row to see its output inline, or use **Open beacon** to jump to the host it ran on.

## Settings

- **Users**: operator accounts and roles
- **Engagements**: create engagements and manage who is in them
- **MCP**: API tokens for the MCP server, each scoped to capabilities and one engagement
