---
layout: ../../layouts/GuideLayout.astro
title: AppLane User Guide
description: Install AppLane on macOS and Windows, choose apps, set routing rules, and verify connections.
heading: AppLane User Guide
eyebrow: Get started
lang: en
---

- **macOS 14 or later** — Install from the Mac App Store. Allow the network configuration and Network Extension when prompted.
- **Windows 10 (1903 or later) or Windows 11 · x64** — Run the installer and allow administrator access to install the background service and network driver.

## What does AppLane do?

AppLane lets you choose which apps use your proxy while other apps keep using the normal system connection.

For example, you can route a browser through a proxy while your music player, office apps, and system updates continue to use their usual connection. You can also create more precise rules, such as using a proxy only when the browser connects to certain websites or ports.

AppLane does not provide or sell a proxy service. You can use a SOCKS or HTTP proxy running on your computer or a remote server you have permission to use.

## A few useful terms

- **Proxy:** A service that connects to a website or server on your behalf.
- **Route:** The path a connection will use: a proxy, proxy chain, system connection, or block action.
- **System connection:** Your current operating system settings, including any existing system proxy.
- **Routing:** Sending different connections through different routes based on your settings.
- **Rule:** A condition that tells AppLane which route a connection should use.
- **Proxy chain:** A route that passes through several proxies in order before reaching its destination.

## The main window

Use the sidebar to navigate. Available views and button positions may vary by version.

| Section | What it is for |
| --- | --- |
| Dashboard | Check speed, traffic totals, and connection status. Select an app to trace its route. |
| Apps | Add programs and assign quick routes |
| Rules | Route connections by app, destination, and port |
| Proxies | Add, edit, and check proxy servers and chains |
| Connections | See each connection and its result |
| Logs | Review events and errors |

Use the profile menu at the top to create, copy, switch, rename, or delete profiles. The routing control starts or stops routing.

The bottom of the window shows how many apps and active rules are in the current profile, along with the current routing state.

## First setup: four steps

### 1. Add a proxy

Open **Proxies**. You can enter a proxy yourself or ask AppLane to look for common local proxy ports.

If a proxy app is running on this computer:

1. Click **Detect Local Proxies**.
2. If prompted, enter a test destination and start the check.
3. Check the protocol and port before clicking **Add**.

Detection only looks for an available local proxy. It does not change the settings of another proxy app.

If you know the proxy details, click **Add Proxy** and enter a name, protocol, server, port, and optional username and password.

AppLane supports SOCKS5, SOCKS4, SOCKS4A, HTTP CONNECT, and HTTPS CONNECT. Proxy credentials are kept in macOS Keychain or Windows Credential Manager and excluded from configuration exports.

### 2. Add an app and choose its route

Open **Apps**, then:

1. Click **Add Application**.
2. On macOS, select an application. On Windows, select a Start menu entry or the executable that makes the connection.
3. Use the route menu on the right to choose your proxy.

You can also drag an app into Apps. Windows accepts desktop shortcuts as well.

The route menu offers:

- **Use System Connection:** Keep using the current system network settings.
- **Block Connection:** Refuse matching connections.
- **Proxy Server:** Use one proxy.
- **Proxy Chain:** Pass through several proxies in order.

This quick route is best when all connections from an app should use the same path. More specific rules can override it.

### 3. Enable routing

Enable routing at the top of the window. On macOS, confirm that the Network Extension is allowed. On Windows, check that the service and driver are available.

An empty profile intercepts no traffic. If you enabled automatic routing recovery, check the selected profile and routing status after launch.

Only new connections use the current settings. If an app already has an open connection, reopen the page, download, or network session that you want to check.

### 4. Confirm the app connection

Open **Connections**, then create a new connection in the selected app, such as opening a new webpage.

Check that the new record shows the expected app, destination, proxy or chain, and sent and received data.

A successful proxy check only proves that AppLane could connect through that proxy during the test. It does not prove that an app is using it. Use a new record in Connections to confirm actual app routing.

If Dashboard is available, select an app to highlight its rule, proxy, and destination. You can also open the setup guide from Help.

## Feature 1: Manage proxy servers

The Proxies view stores the proxy entries that you want AppLane to use. Each one shows its name, server address, port, and protocol.

You can add, edit, remove, and search proxies, or check whether a proxy can make a selected kind of connection.

### Proxy checks

1. **Proxy Route Only:** Test whether a connection can be established through the proxy.
2. **HTTPS Website:** Test whether the proxy can securely reach a website and receive a response.
3. **UDP:** Test whether a SOCKS5 proxy can send and receive UDP data.
4. **Proxy DNS** (where available): Check whether a domain lookup works through the selected proxy.

Results include the destination, completion time, duration, and any visible failure reason. Changing the proxy keeps an older result from being treated as proof for the new settings.

The HTTPS check reads response headers without downloading the page body or following redirects. The UDP check is available only for SOCKS5.

## Feature 2: Build a proxy chain

Choose **New Proxy Chain** from the add menu in Proxies when you want a connection to pass through several proxies.

Name the chain, add proxies in connection order, arrange them by dragging or using the row menu, and save it. A chain can contain up to eight hops. An HTTPS CONNECT proxy can currently appear only as the first hop.

A chain does not automatically make a connection faster or safer. If any hop is unavailable, the whole connection can fail.

## Feature 3: Set a quick route for an app

Applications is the simplest way to give an app a proxy, chain, system connection, or block action.

Open an app's details to see its name, icon, route, identifying information, and current TCP, UDP, and DNS compatibility.

Some apps use background components or child processes. Confirm the actual program in Connections. On Windows, you may need to select it again if an update changes its path.

## Feature 4: Create precise rules

Use Rules when a single route for the whole app is too broad. A rule can match selected apps, domains, IP addresses or ranges, and individual ports or port ranges, then choose the route to use.

For example, a rule can send a browser through a proxy only when it reaches `*.example.com` on port `443`.

All conditions in a rule must match. Leaving apps, destinations, or ports empty means that the rule does not restrict that part.

### Rule order matters

AppLane checks rules from top to bottom and uses the first match. Put specific rules above broad ones. You can drag rules to reorder them, move them from the context menu, or turn off a rule without deleting it.

If no rule matches, the connection uses the system route.

### Destination formats

- A full domain, such as `api.example.com`
- A wildcard domain, such as `*.example.com`
- An IP address
- A network range, such as `10.0.0.0/8`
- One port, such as `443`
- A port range, such as `8000-9000`
- Several values separated by commas

## Feature 5: Preview a rule without connecting

Click **Preview Rules** in the Rules toolbar. Choose an app, destination, port, TCP or UDP, and an optional destination IP.

AppLane shows the expected route, matched rule, and relevant limits. Preview does not look up DNS or access the network. It explains your rule logic but cannot prove that a proxy works or that routing is active.

## Feature 6: Read connection records

Connections shows recent records while routing is active. A record includes the source app, destination and port, TCP or UDP, chosen route, state, and sent and received data.

Select a record to see more details, including the matched rule, why the route was selected, the start time, and an error description when available.

States can include **Connecting**, **Handed to Proxy**, **Ended**, **Blocked**, and **Connection Failed**. Handed to Proxy means the connection reached the chosen proxy; sent and received data provide stronger confirmation of useful traffic.

The macOS Network Extension and Windows background service each keep up to 200 recent records in memory. Application logs are saved separately on your device. AppLane does not automatically send these records to the developer.

## Feature 7: Save several profiles

Profiles help separate settings for work, browser routing, or temporary testing. From the current profile menu, you can create an empty profile, copy, switch, rename, or delete a profile.

AppLane stores up to 20 profiles and always keeps at least one. Switching affects only new connections. Existing connections continue with the profile they started with.

Try undoing a deletion immediately to restore a profile. Undo history ends when you quit AppLane.

## Feature 8: Import, export, undo, and redo

Use **Settings > Configuration** to import or export the current profile.

Configuration exports contain app identifiers, rules, proxy addresses, and chains. They omit proxy usernames and passwords, credential references, local app paths, and file-access bookmarks.

Import replaces the current profile. Export a backup first. After switching computers or operating systems, reselect local apps, enter proxy credentials, and check your rules.

On macOS, use `Command-Z` to undo and `Shift-Command-Z` to redo. On Windows, use `Ctrl+Z` to undo and `Ctrl+Y` or `Ctrl+Shift+Z` to redo.

## Feature 9: Menu bar and system tray

Use the AppLane icon in the macOS menu bar or Windows system tray to view routing status, open the main window, start or stop routing, open Settings, or quit.

When routing stops, new connections follow the current system network settings.

## Feature 10: Network, privacy, and app information

In Settings, **Use System Settings for Local Networks** keeps local network addresses on the system path. Loopback addresses and connections to the proxy server itself always keep their original path to prevent a routing loop.

Settings also provides the current AppLane version, compatibility details, import and export controls, the privacy policy, and support.

## Current network compatibility

The details below are intended for users with more specific network requirements. For ordinary web access, start with the TCP section.

### TCP

AppLane can route TCP through SOCKS5, SOCKS4, SOCKS4A, HTTP CONNECT, HTTPS CONNECT as the first hop, and supported proxy chains.

**macOS** apps that use TCP half-close may disconnect early or receive incomplete responses. Send the app name, operating system version, and error message to support.

### UDP

UDP routing requires a SOCKS5 server with UDP support. On macOS, use a single hop and a fixed destination IP. On Windows, verify the service and driver, then test UDP and check an actual connection.

### DNS

System DNS uses your existing resolver settings. With proxy DNS, macOS can send DNS-over-HTTPS through SOCKS5. Windows can use DNS-over-TCP through a proxy and retry using DNS-over-HTTPS. Windows may fall back to system DNS if proxy resolution is unavailable. Check the actual resolver path in Dashboard or Settings.

### Continuous disconnection protection

AppLane does not provide a persistent kill switch. If routing, the macOS Network Extension, or the Windows service stops, apps may return to the system network.

## Privacy and security

AppLane requires no account, does not supply proxy servers, and does not upload connection records to the developer.

Configuration stays on your computer. Proxy credentials are stored in macOS Keychain or Windows Credential Manager. Use only trusted proxies because proxy operators and destination services can process the traffic they handle.

Do not send passwords, system credentials, or unreviewed exports, logs, or diagnostic files. Include the operating system and version, Mac model or Windows architecture, AppLane version, proxy protocol, connection state, and error message.

## Common questions

### Why is Enable Routing unavailable?

Wait for routing to finish starting or stopping. On macOS, check Network Extension permissions. On Windows, check that AppLaneService is running and the WinDivert driver is available. Use the full installer to repair missing components.

### Why did the proxy check pass while the app did not use it?

Confirm that the app was added, the expected route or matching rule is enabled, routing is active, the app opened a new connection, and Connections shows a new record for it.

### Why did an old connection stay the same after I edited a rule?

Rule edits and profile changes affect only new connections. Close the existing connection and connect again, or reopen the app if needed.

### Why is some traffic from an app missing?

The app may use a background component, system service, UDP, or another connection type outside the current support range. Search Connections by app and destination, then review the app's compatibility details.

### Does AppLane fall back to a direct connection when a proxy fails?

If proxy negotiation fails for a connection assigned to a proxy, AppLane closes that connection. DNS resolution is separate. Windows may fall back to system DNS when proxy DNS fails.

### Does AppLane change another proxy app?

No. It can detect common local proxy ports and connect to the proxy you select, but it does not change another app's mode, server, ports, rules, or subscriptions.

### Where can I find the version, privacy policy, and open-source notice?

Open AppLane Settings and look in About.

## Get support

- [Support](/applane-site/en/support/)
- [Privacy Policy](/applane-site/en/privacy/)
- Email: [szlab.ai@outlook.com](mailto:szlab.ai@outlook.com)
