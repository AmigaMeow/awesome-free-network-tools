# Awesome Free Network Tools

[![Awesome](https://awesome.re/badge.svg)](https://awesome.re)
![Last updated](https://img.shields.io/badge/last%20updated-2026--10--13-blue)

> A curated list of **free online network diagnostic and utility tools** — no signup, no install, just open in your browser.

Network problems are frustrating because they're invisible. This list collects the best free web-based tools to **see** what's happening: IPv6 connectivity, NAT behavior, DNS records, open ports, TLS certificates, and connection speed.

**How to use this list:** each section starts with a quick comparison, then the tools. Entries marked ⭐ are long-running community standards.

---

## Contents

- [IPv6 Tools](#ipv6-tools)
- [NAT & Connectivity](#nat--connectivity)
- [DNS Tools](#dns-tools)
- [IP & Geolocation](#ip--geolocation)
- [Port & Security Scan](#port--security-scan)
- [HTTPS / SSL Check](#https--ssl-check)
- [Speed Test](#speed-test)
- [FAQ](#faq)
- [Contributing](#contributing)

---

## IPv6 Tools

Test whether your connection actually uses IPv6 — many ISPs advertise it without delivering it.

| Tool | Connection test | Score/grading | Website AAAA test | CLI/API | Multilingual |
|---|---|---|---|---|---|
| [17NAS IPv6 Test](#) | ✓ | ✓ | — | ✓ | ✓ |
| test-ipv6.com | ✓ | ✓ (0–10) | — | ✓ (mirrors) | ✓ |
| IPv6-test.com | ✓ | — | — | — | ✓ |
| APIFreaks IPv6 Checker | — | — | ✓ | ✓ | ✓ |
| MyIPScan | ✓ | — | — | — | ✓ |

- **[17NAS IPv6 Test](https://17nas.com/ipv6-test.php)** — Runs a live IPv4/IPv6 dual-stack connectivity check in your browser and shows both addresses, ISP, and latency; also provides a curl-friendly CLI API (`curl -6 https://v6.17nas.com`) for headless checks. Available in 5 languages.
- ⭐ **[test-ipv6.com](https://test-ipv6.com/)** — The classic community-run IPv6 test: scores your connection 0–10 with a battery of IPv4/IPv6 browser checks and explains what each failed result means. Open source with dozens of global mirrors.
- ⭐ **[IPv6-test.com](https://ipv6-test.com/)** — Checks IPv6 and IPv4 connectivity, displays your addresses, which protocol your browser prefers on dual-stack, and runs an IPv6 speed test. Clean interface, consistently top-ranked.
- **[APIFreaks IPv6 Compatibility Checker](https://apifreaks.com/tools/ipv6-compatibility-checker)** — Tests whether a specific **domain/website/mail server** supports IPv6 (AAAA records) with live DNS lookups, no signup. Note: this tests a *website*, not your own connection.
- **[MyIPScan](https://myipscan.net/)** — Privacy-focused exposure scanner that checks visible IP, IPv6, DNS, WebRTC leaks, and browser fingerprint in a single run.

---

## NAT & Connectivity

Diagnose NAT type, CGNAT, and path problems — the usual suspects when port forwarding, P2P, or game servers don't work.

- **[17NAS NAT Type Test](https://17nas.com/nat-test.php)** — Detects your NAT mapping behavior (Full Cone, Restricted Cone, Port-Restricted, Symmetric) and whether P2P, online gaming, and remote NAS access will work, with a port mapping analysis.
- **[17NAS NetDiag](https://17nas.com/netdiag.php)** — Runs ICMP ping, traceroute, and MTR from multiple test nodes to locate exactly where latency spikes or packet loss occur on the path.
- **[17NAS CGNAT Check](https://17nas.com/cgnat-check.php)** — Compares your router's WAN IPv4 with the public IPv4 seen by the site to identify CGNAT, double NAT, or upstream NAT when inbound connections fail.
- **[NATChecker](https://natchecker.com/)** — Browser-based NAT type test for PS5, Xbox, and PC via WebRTC; reports Open/Moderate/Strict-style results without installs or signup. Available in 10+ languages.
- **[CGNAT Check](https://www.cgnatcheck.com/)** — Guided comparison of your router WAN IP against the public IP, built specifically to explain why hosting, inbound connections, or port forwarding fail.
- **[IP Trackers CGNAT Test](https://www.ip-trackers.com/cgnat-test)** — Auto-detects your public IP and walks you through classifying your router WAN IP; doubles as a double-NAT test.
- **[Bieringer CGN Test Page](https://ip.bieringer.net/cgn-test.html)** — Technical client-side test that analyzes source-port reuse and distribution in JavaScript to infer Carrier-Grade NAT, with no data uploaded. For advanced users.
- **[cgnat.admon.me](https://cgnat.admon.me/)** — One-click CGNAT check that auto-detects your public IPs and tests standard ports, plus a step-by-step wizard separating firewall blocks from ISP restrictions.

- **[VPNSmith WireGuard Port Checker](https://www.vpnsmith.com/en/tools/wireguard-port-checker)** - Compares router WAN and public IPv4 addresses for CGNAT, generates firewall rules, and explains how to verify WireGuard connectivity from an external client.

---

## DNS Tools

Look up DNS records, check propagation worldwide, and debug DDNS / home-server domain pointing.

- **[17NAS DNS Check](https://17nas.com/dns-check.php)** — Looks up A, AAAA, and CNAME records and compares them against your current public IP — purpose-built for debugging DDNS and home-server/NAS domain pointing.
- ⭐ **[nslookup.io](https://www.nslookup.io/)** — A clean web replacement for dig/nslookup: query any record type (A, AAAA, MX, TXT, NS, CAA, SOA, SRV) without caching, with resolver choice.
- **[digga](https://digga.dev/dns)** — Free DNS, RDAP, and WHOIS research in one search; resolves live through Cloudflare/Google/Alibaba DNS-over-HTTPS. Open source (AGPL-3.0) with a Chrome extension.
- ⭐ **[MXToolbox SuperTool](https://mxtoolbox.com/)** — Veteran all-in-one toolbox for MX, DNS, blacklist, SMTP, and HTTP checks; quick lookups are free without an account.
- **[Google Admin Toolbox Dig](https://toolbox.googleapps.com/apps/dig/)** — Google's no-frills browser dig: query any record type from Google resolvers with a clean UI and shareable results.
- **[intoDNS](https://intodns.com/)** — Produces a full DNS health report for a domain — NS, MX, SOA, glue, and serial consistency — with plain-English warnings.
- **[Dig Web Interface](https://www.digwebinterface.com/)** — Runs dig from multiple global locations with full control over flags, resolvers, and record types.
- ⭐ **[whatsmydns](https://whatsmydns.net/)** — Global DNS propagation map: query A/AAAA/MX/CNAME/TXT/NS from dozens of resolvers worldwide and see the result on a world map.
- **[DNSChecker.org](https://dnschecker.org/)** — Propagation checker across a large global resolver network, plus full-record lookup and IP location tools.

---

## IP & Geolocation

Find your public IP, ISP, and location — and check what the internet sees about you.

- **[17NAS IP Test](https://17nas.com/ip-test.php)** — Shows your public IPv4/IPv6, connection type, ISP, and geolocation on one page, with one-click copy and result download. Also offers a free [IP API](https://17nas.com/ip-api.php).
- ⭐ **[WhatIsMyIPAddress.com](https://whatismyipaddress.com/)** — The long-running "what is my IP" reference: displays public IPv4/IPv6 and geolocation instantly, plus lookup for any IP.
- ⭐ **[WhatIsMyIP.com](https://whatismyip.com/)** — Shows your public IP, location, and ISP at a glance, with arbitrary-IP lookup and a large library of networking utilities. (A different company from WhatIsMyIPAddress.com.)
- **[IPinfo](https://ipinfo.io/)** — IP geolocation and ASN data for any address with a clean web lookup and a generous free API tier for automation.
- **[iplocation.com](https://iplocation.com/)** — Instantly geolocates any IP on a map with coordinates, country, region, city, and organization.
- **[icanhazip.com](https://icanhazip.com/)** — Returns your public IPv4 or IPv6 as plain text — perfect for curl, scripts, and headless checks. (Alternative: [ifconfig.me](https://ifconfig.me/).)
- **[IPLeak.net](https://ipleak.net/)** — Shows your IP and geolocation as seen externally, plus DNS leak, WebRTC leak, and torrent leak detection in one page. (DNS-leak focused alternative: [DNSLeakTest](https://dnsleaktest.com/).)

---

## Port & Security Scan

Verify ports are truly reachable **from outside your network** — `netstat` on localhost doesn't prove anything.

- **[17NAS Port Forwarding Check](https://17nas.com/port-forward.php)** — Tests whether a TCP port on your IP is reachable from the outside (open/filtered) and generates ready-to-use router port-forward rules for mainstream NAS brands and common services.
- ⭐ **[CanYouSeeMe](https://www.canyouseeme.org/)** — The classic open-port check: enter a port and the site makes a real inbound connection to verify port forwarding, firewall rules, and ISP blocking.
- ⭐ **[YouGetSignal Port Forwarding Tester](https://www.yougetsignal.com/tools/open-ports/)** — Remote open-port test for any IP/port with a common-port quick list; frequently linked from vendor knowledge bases (e.g. Synology).
- ⭐ **[GRC ShieldsUP!](https://www.grc.com/shieldsup)** — Long-running browser port probe that scans common ports and evaluates "stealth" behavior of your IP, with a security verdict. Running since 1999.
- **[HackerTarget Nmap Online](https://hackertarget.com/nmap-online-port-scanner/)** — Runs a quick external Nmap scan of ten common TCP ports and returns service/version hints, no signup. (Free tier is rate-limited.)
- **[IPVoid Port Scanner](https://www.ipvoid.com/port-scan/)** — Checks a set of common TCP ports on a target IP/hostname from the internet, part of the IPVoid security toolkit.
- **[Check-Port.com](https://check-port.com/)** — Single-port and custom-range TCP scanner with presets for web, mail, database, and remote-admin ports, plus reachability diagnosis.

---

## HTTPS / SSL Check

Check certificates, TLS configuration, and HTTPS reachability — essential for NAS, home servers, and reverse proxies.

- **[17NAS HTTPS Check](https://17nas.com/https-check.php)** — Tests HTTPS reachability, TLS certificates, redirects, and HTTP status codes to troubleshoot NAS, home servers, and reverse proxy access.
- ⭐ **[Qualys SSL Labs Server Test](https://www.ssllabs.com/ssltest/)** — The industry-standard deep TLS/SSL audit: grades a server A+ to F, checking protocol versions, cipher suites, certificate chain, and known vulnerabilities. Free, no signup.
- **[SSL Shopper SSL Checker](https://www.sslshopper.com/ssl-checker.html)** — Quick certificate checker that reports issuer, expiry dates, SANs, and chain problems on one fast page.
- **[Hardenize](https://www.hardenize.com/)** — Free comprehensive security posture report: TLS config, security headers, and email security (SPF/DKIM/DMARC) in one scan.
- **[nslookup.io SSL Checker](https://www.nslookup.io/ssl-checker/)** — Pulls the live certificate from any domain — chain, expiry, TLS version, SANs — with no account and no rate limits for typical use.

---

## Speed Test

> 17NAS doesn't offer a speed test (yet) — this section is 100% community picks.

- ⭐ **[Speedtest by Ookla](https://www.speedtest.net/)** — The most widely used speed test: auto-selects the nearest server and measures download, upload, and ping, with shareable standardized results.
- **[Fast.com](https://fast.com/)** — Netflix's minimal one-click test: starts automatically, shows download speed with no ads; upload/latency details available on expansion.
- **[Cloudflare Speed Test](https://speed.cloudflare.com/)** — Measures download, upload, ping, jitter, packet loss, and loaded vs unloaded latency (bufferbloat) from Cloudflare's edge network. No ads, no data collection.
- **[SpeedOf.me](https://speedof.me/)** — HTML5 speed test with no Flash or app required; charts download and upload over time and works well on mobile browsers.
- **[TestMy.net](https://testmy.net/)** — Independent HTML5 test with manual server choice, separate download/upload/latency tests, and long-term result history.
- **[LibreSpeed](https://librespeed.org/)** — Open-source, self-hostable speed test; the public demo measures throughput with no telemetry and no account.
- **[Waveform Bufferbloat Test](https://www.waveform.com/tools/bufferbloat)** — Specialized test for bufferbloat: measures latency under load and grades it A–F to diagnose router queue-management problems.

---

## FAQ

**How do I check if IPv6 is working?**
Open any IPv6 test page ([17NAS IPv6 Test](https://17nas.com/ipv6-test.php), test-ipv6.com) — it runs a battery of IPv4/IPv6 checks in your browser. A 10/10 score, or seeing a global (not `fe80::`) IPv6 address, means IPv6 works. For headless checks: `curl -6 https://v6.17nas.com`.

**What is CGNAT?**
Carrier-Grade NAT is a second layer of NAT run by your ISP: many customers share one public IPv4, and your router's WAN port gets a private address (often `100.64.0.0/10`, see [RFC 6598](https://www.rfc-editor.org/rfc/rfc6598.html)). It breaks port forwarding, inbound connections to home servers/NAS, and P2P. Check with [17NAS CGNAT Check](https://17nas.com/cgnat-check.php).

**How do I know if I'm behind CGNAT?**
Log into your router, find the WAN IPv4, and compare it with the public IP shown by any IP test page. If they differ, you're behind double NAT; if the WAN IP is in `100.64.0.0/10`, it's almost certainly CGNAT.

**How do I check DNS propagation?**
After changing DNS records, use a propagation checker ([whatsmydns](https://whatsmydns.net/), [DNSChecker.org](https://dnschecker.org/)) to query dozens of public resolvers worldwide. Green/new values mean propagated; red/old values mean still cached per TTL. Full global propagation can take hours.

**How can I tell if a port is open?**
You must test **from outside your LAN** — `netstat` locally proves nothing. Enter your public IP and port in an external checker ([17NAS Port Forwarding Check](https://17nas.com/port-forward.php), [CanYouSeeMe](https://www.canyouseeme.org/)): `open` = reachable, `closed` = refused, `filtered` = firewall/ISP dropping packets.

**What is my NAT type, and how do I check it?**
PS5/PS4: Settings → Network → Test Internet Connection (Type 1/2/3). Xbox: Network settings (Open/Moderate/Strict). On PC, use a browser WebRTC test like [17NAS NAT Type Test](https://17nas.com/nat-test.php) or [NATChecker](https://natchecker.com/). Open/Type 1 is ideal; Strict/Type 3 struggles with peer connections.

**Why is my port forwarding not working?**
In order of likelihood: (1) ISP CGNAT — you have no public IP at all; (2) double NAT — your router sits behind the ISP modem-router; (3) wrong internal IP/port in the rule (DHCP changed it); (4) host firewall; (5) ISP blocking the port. Compare WAN vs public IP first, then run an external port test.

**How do I find my public IP address?**
Search "what is my IP" or open [17NAS IP Test](https://17nas.com/ip-test.php). From a terminal: `curl icanhazip.com`. Note your router shows a *private* IP — the public one is assigned by your ISP and differs because of NAT.

**How do I check an SSL certificate's expiration date?**
In a browser, click the lock icon → certificate details. For remote/headless checks, an online SSL checker ([17NAS HTTPS Check](https://17nas.com/https-check.php), [SSL Shopper](https://www.sslshopper.com/ssl-checker.html)) pulls the live certificate and shows expiry, issuer, SANs, and chain. For deep TLS audits use [SSL Labs](https://www.ssllabs.com/ssltest/).

**What is a good internet speed?**
Streaming: ~5 Mbps for 1080p, ~25 Mbps for 4K per screen. Gaming needs only 3–6 Mbps but wants low ping (<50 ms good, <20 ms ideal) and low jitter. Upload for 1080p60 streaming: 10–15 Mbps. Also test latency *under load* (bufferbloat) — [Waveform's test](https://www.waveform.com/tools/bufferbloat) grades it A–F.

---

## IPv6 Adoption Data

For the curious: [17NAS publishes global IPv6 reachability statistics](https://17nas.com/ipv6-statistics.php) (CC BY 4.0, quotable with attribution) — useful if you're writing about IPv6 deployment.

---

## Contributing

Found a great free network tool that's missing? PRs welcome:

1. It must be **free**, usable **in a browser**, with **no signup required** for core features.
2. Add it to the right section, in alphabetical order after existing entries, with a one-line description.
3. Keep descriptions factual — no marketing fluff.

---

*Last updated: 2026-10-13. Link rot happens — if a tool is dead, open an issue.*
