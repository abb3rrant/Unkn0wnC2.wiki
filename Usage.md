# Usage

A walkthrough of the Archon web UI. Every page is in the sidebar on the left; the engagement selector sits at the top of the sidebar.

## Sign in and layout

Open `https://<archon-ip>:8443/`. After signing in you land on the **Dashboard**.

The sidebar shows:

- **Engagement selector** at the top: the engagement you are currently working in
- **Dashboard**, **Tasks**, **Payloads**, **Listeners**, **Exfils**, **Logs**, **Report**, **Settings**
- At the bottom: **Report a bug** (opens the GitHub issues page), the live connection indicator (`Live`), the signed-in user, **Logout** and **Collapse**

## Engagements

Everything in Archon belongs to an engagement: beacons, DNS servers, tasks, results and exfil transfers. Operators only see the engagements they have been granted, and everything they do is recorded under the active engagement.

Switch engagements from the selector at the top of the sidebar. Archon asks for confirmation, then reloads every page into the new engagement's data.

![Switching engagement](images/engagement-switch.gif)

The selector only lists engagements you can access. Administrators can access every engagement; other operators see the ones they are assigned to under **Settings -> Engagements**.

## Dashboard

The Dashboard summarises the active engagement: active beacons, DNS servers, pending tasks and completed results, plus a live beacon table.

- Use the **status chips** (All / Online / Offline), the **OS filter** and the **search box** to narrow the list.
- Click a beacon row to open its beacon page.
- Select beacons with the checkboxes and use **Send command** to task several at once.
- A small sparkline per row shows recent check-in activity.

![Dashboard](images/dashboard.png)

## Beacon page

One host in one place. The header shows hostname, status, beacon ID, name, user, OS, architecture, IP, last seen, first seen, transport and build ID.

![Beacon page](images/beacon.png)

| Tab | Contents |
|---|---|
| **Overview** | Check-in Activity (per DNS domain / HTTP listener: type, endpoint, check-ins, last contact, first contact), Transport (DNS domains and HTTP listeners to use, then **Apply To Beacon**), and Details (IDs, OS, IP, payload format, encoding, build ID and so on) |
| **Tasks** | Every task sent to this beacon with its status |
| **Console** | A quick shell console for this beacon with command history and quick commands |
| **Details** | The full key/value detail grid and a local notes field |

Header actions: **Send command**, **Refresh** and **Delete** (with confirmation).

Use the Transport card to move a live beacon between DNS, HTTP and dual mode or to check/uncheck Shadow Mesh domains. Changes are delivered on the next check-in without restarting the beacon.

## Sending commands

Use **Send command** on a beacon, **New task** on the Tasks page, or press `Ctrl+K` anywhere.

1. Pick one or more beacons. The search box filters by hostname, IP or beacon ID; click to add, and remove with the chip's x.
2. Type a shell command, or `bof:<name>` for a BOF module.
3. Optionally switch to **Load BOF file** to deliver a compiled BOF object from disk, with optional arguments.
4. Press **Send**. Archon shows a toast with the number of beacons targeted.

![Sending a command](images/send-command.gif)

The composer estimates how the command will travel over DNS (character count, number of requests and approximate delivery time) and keeps a recent commands list.

![Composer](images/composer.png)

![Composer: Load BOF file](images/composer-bof.png)

See [Commands](Commands) for every built-in command.

## Tasks

**Tasks** lists every task across the engagement with the beacon it targeted, command, status and times.

- Status chips filter by **Pending / Sent / Failed / Completed**.
- The search box filters by beacon, command or task ID.
- Click a row to expand its result inline: output, line and character counts, **Copy**, and **Open beacon**.
- Results are fetched lazily when you open a row.

![Tasks](images/tasks.png)

![Opening a task result](images/task-result.gif)

## Listeners

The Listeners page has two tabs:

- **DNS Servers**: every listener in the engagement, its domain, status, assigned HTTP profiles and reported HTTP listeners. **+ Add DNS server** opens the build form (see [Setup](Setup)).
- **HTTP Profiles**: create and edit malleable HTTP/HTTPS profile documents, including cover sites.

![Listeners](images/listeners.png)

Click a DNS server row to open its detail page. There you can see its transport, what the listener reports it is actually serving, and assign or remove HTTP profiles. Changes are delivered to the listener on its next sync and applied without a restart (a change to bind address, scheme or certificate rebinds the listener).

![Listener detail](images/listener-detail.png)

![HTTP Profiles editor](images/listeners-http.png)

See [DNS listeners](DNS-Listeners) and [HTTP listeners and profiles](HTTP-Profiles) for the full setup and profile reference.

## Payloads

The Payloads page builds beacon clients. Pick the DNS servers to embed, platform, architecture and transport, optionally configure timing and payload options, then build. Finished builds are listed under **Saved Builds** with download and delete actions.

![Payloads](images/builder.png)

## Exfils

**Exfils** tracks file transfers sent with the `exfil` command.

- Summary cards: total sessions, receiving, completed, total data.
- Each card shows the file, session, chunk progress, source DNS server, job ID, ETA or status.
- Completed transfers can be downloaded; running ones can be failed or deleted.
- Auto-refresh can be toggled in the top right.

![Exfils](images/exfils.png)

## Logs

**Logs** shows Archon and listener logs with search and filtering, so you can follow check-ins and errors while you work.

![Logs](images/logs.png)

## Report

**Report** summarises the engagement: infrastructure map, operation timeline, exfil sessions and the MITRE ATT&CK techniques observed. Use **Export** to save a copy.

![Report](images/report.png)

## Settings

Settings has three tabs:

- **Users**: operator accounts and roles (admin / operator), create, edit and deactivate.
- **Engagements**: create engagements, and manage members with the **Members** panel. Administrators always have access; toggle operators on or off per engagement. An engagement that still owns beacons or DNS servers cannot be deleted.
- **MCP**: enable or disable the hosted `/mcp` endpoint (loopback only by default, or allow remote agents), use **Connect an Agent** to mint a scoped token and copy a ready-to-paste client config, and manage tokens in the table (Renew / Revoke). See [MCP server](MCP).

![Settings: engagements](images/settings-engagements.png)

![Settings: users](images/settings-users.png)

![Settings: MCP tokens](images/settings-mcp.png)
