# Hopline – Privacy Policy

_Last updated: 22 December 2026_

Hopline ("the app") is a network diagnostic tool. This policy explains what the app does with information.

## Summary
- The app **does not collect, store on any server, or share** any personal data.
- There are **no ads, no analytics, no tracking and no accounts**.
- Your traces and settings stay **on your device**.

## Network traffic the app sends
To trace a route, the app sends network probes (ICMP/UDP packets) to the host you enter and to the routers along the path to it. That is how traceroute and ping work; the hosts you trace receive those packets as normal network traffic.

If **Reverse DNS** or **ASN & country** lookups are switched on (both can be turned off in Settings), the app looks up the IP addresses of the hops using DNS-over-HTTPS (Cloudflare `cloudflare-dns.com` or Google `dns.google`). Only the router IP addresses are sent in these lookups. Those services handle the queries under their own privacy policies.

The app does not send anything to the developer.

## Information stored on your device
Saved trace sessions (targets, hop addresses and timing statistics), recent targets and your settings are stored only in the app's private storage on your device. Uninstalling the app or clearing its data removes them.

## Exporting
If you choose **Copy**, **Export CSV** or **Share**, the app creates text or a file of a trace session. It is only shared where **you** choose. The app does not upload it.

## Permissions
- **Internet / network state:** to send probes and run the optional lookups.
- **Notifications and foreground service:** to keep a trace you started running in the background and show its progress.

## Children
The app is not directed at children and does not knowingly collect any information from anyone.

## Changes
If this policy changes, the new version will be posted on this page with a new date.

## Contact
Questions about this policy: **info@stephenndegwa.com**
