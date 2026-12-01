# BGP Session VPS: What You Need Before You Order, What $3/mo Actually Buys, and Six Limits Worth Checking First (With the Full Frantech Ryzen KVM Plan Table)

A working BGP session VPS needs three things: an ASN you can prove you hold, a prefix the global table will accept (IPv4 /24 or IPv6 /48 at minimum), and a host that lets your own daemon peer eBGP with its routers instead of just assigning you an address inside its routing. Frantech, the company behind the BuyVM VPS line, lists BGP sessions as available on every Ryzen KVM plan starting at **$3.00/mo**, and peering is arranged by support ticket with your ASN rather than through a self-serve checkout field.

Below is the full plan list, what the cheap tiers can realistically carry, the six limits that decide whether a session is usable at all, and the shortest path from a fresh Debian install to a session showing `Established`.

> **Quick pick.** If you already hold an ASN and a /48 of IPv6 and want the cheapest box that can hold a real eBGP session, the 512 MB Ryzen KVM at $3.00/mo is the entry point, configured to take a default route rather than the full table. If you intend to hold a full global table or run prefix filtering on the box itself, start at 2 GB ($10.00/mo). 👉 [See the current Frantech plan list and cart prices](https://my.frantech.ca/aff.php?aff=7343)

## What a BGP session VPS actually is

It is a VPS where you run the routing daemon yourself (BIRD, FRR, OpenBGPD) and exchange routes with the provider over eBGP. Your announced prefixes become part of how traffic finds you, which is what makes bring-your-own-IP work. Most VPS hosts never let you near their routing table: you get a static or NATed address and no influence over path. With a session, you can announce your own space, de-prioritise a path with AS-prepend or a community, or null-route a single address during an attack by announcing a /32 tagged with the blackhole community `65535:666`.

The floor is set by global routability, not by the provider. Vultr's documentation states the requirement plainly: at minimum a /24 of IPv4 or a /48 of IPv6, because smaller subnets are not routable on the internet. A /25 or a /28 will sit in your daemon and go nowhere.

## Frantech Ryzen KVM plans with BGP sessions

Both the Las Vegas and Switzerland Ryzen KVM lineups in the cart carry the same tiers, and the listed starting prices match where both pages show one. Every plan includes 1 IPv4 + /48 IPv6 and 1000 Mbit unmetered bandwidth; DDoS protection is listed from the 1 GB tier upward.

| Plan | RAM / vCPU | NVMe | Price (USD/mo) | Order |
| --- | --- | --- | --- | --- |
| RYZEN KVM 512MB | 512 MB / 1 | 10 GB | $3.00 | [512MB](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 1GB | 1 GB / 1 | 20 GB | see cart | [1GB](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 2GB | 2 GB / 1 | 40 GB | $10.00 | [2GB](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 4GB | 4 GB / 1 | 80 GB | $20.00 | [4GB](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 8GB | 8 GB / 2 | 160 GB | see cart | [8GB](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 12GB | 12 GB / 3 | 240 GB | $56.00 | [12GB](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 16GB | 16 GB / 4 | 320 GB | see cart | [16GB](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 20GB | 20 GB / 5 | 400 GB | $95.00 | [20GB](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 24GB | 24 GB / 6 | 480 GB | $115.00 | [24GB](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 28GB | 28 GB / 7 | 560 GB | $130.00 | [28GB](https://my.frantech.ca/aff.php?aff=7343) |
| RYZEN KVM 32GB | 32 GB / 8 | 640 GB | $145.00 | [32GB](https://my.frantech.ca/aff.php?aff=7343) |

Prices are the "starting from" monthly figures displayed in the cart. The 1 GB, 8 GB and 16 GB tiers appear in the same lineup but their starting prices were not shown on the cart page checked here, so confirm those three before ordering. The 4 GB plan is worth a second look: it still has a single vCPU, so RAM scales faster than CPU at the bottom of the range.

For a routing-only box, the 512 MB tier is enough to run BIRD against a default route and a handful of static announcements. It is not enough to hold a full global table alongside anything else, and the panel's table-view option is the control that decides which of those two jobs you are signing up for.

## Six things to verify before you pay

Provider policies differ more than the CPU counts do. These are the six that decide whether your session comes up and stays up.

| Check | Why it decides the purchase |
| --- | --- |
| Minimum prefix size | /24 IPv4 or /48 IPv6 to reach the global table; anything smaller is unroutable no matter who hosts you |
| Whether you must own the ASN | Vultr requires a verified ASN and subnet; Catalyst Host verifies against IRR and refuses private, reserved or documentation ASNs. A 2022 Pufferfish Host doc said they would supply a private AS instead, so this one is genuinely per-provider |
| RPKI enforcement | Catalyst rejects a prefix with no matching ROA outright rather than announcing and letting downstreams filter it, and revalidates once per 24 hours per ASN. Pufferfish enforces it too and notes upstreams can take up to 24 hours to pull updated records |
| Prefix length floor and max-prefix | Catalyst only puts IPv4 /19–/24 and IPv6 /32–/48 into transit, carries anything shorter internally, and caps each session at 100 IPv4 and 50 IPv6 routes |
| The four operational tripwires | MD5 password, TCP 179 open, the instance's main IP only, and a restart from the control panel after BGP is enabled (an SSH reboot does not apply it) |
| Single-session failure | One VPS announcing one prefix is a single point of failure; the standard fix is the same prefix announced from two nodes |

The RPKI row is the one that costs people a weekend. You can have a perfectly formed session, see `Established`, and still have your prefix rejected at the provider's edge because the ROA names a different origin AS or a different maximum length. Check the ROA before you open a ticket, not after.

The failure row is the one people skip. Catalyst's own documentation says it directly: a single BGP session on a single VPS is a single point of failure at the session level. Vultr's approach is announcing the same /32 from several instances while also announcing the covering /24 or /48, with the constraint that all uses of the smaller announcement stay in the same location. Spread across locations you are doing anycast, and Vultr explicitly does not guarantee even distribution of connections between them.

Want the session fee, the prefix limits and the RPKI requirements in writing before you commit a card? 👉 [Open the Frantech cart and start with a ticket to support](https://my.frantech.ca/aff.php?aff=7343)

## The Frantech flow, step by step

Peering at Frantech starts with a ticket, not a checkout option. A published 2024 walkthrough of the BuyVM/Frantech path describes it this way: pick a VPS and install Debian, open a support ticket with your ASN, and RPKI-signed prefixes import automatically within about an hour. From there the session is configured in the Stallion panel under the server's Networking section, where you choose the BGP tab, select the server's IPv4 and IPv6, the connection mode, and the BGP table view, then save.

Two practical notes on that. The plan list says BGP sessions are available on every tier but does not state whether the session itself carries a separate charge, and the walkthrough does not mention paying one, so ask in the ticket. And because prefixes import from your RPKI records, publishing the ROA is a prerequisite rather than something to fix afterwards.

## Getting to Established with BIRD2

The daemon side is the same shape at every provider; only the neighbour address, the remote AS and the password change. Install `bird2`, set a `router id`, and write one `protocol bgp` block with your local AS, the neighbour address and AS the provider gives you, `multihop` if the session is not directly adjacent, the MD5 password, and `graceful restart on`. A default-route setup with `import none; export all;` is the sane starting point.

Announce with either a static route (`route 198.51.100.0/24 unreachable;`) or by binding the prefix to a dummy interface with `ip link add dummy1 type dummy`. Two details break people here: BIRD needs a `protocol device` block or the static routes never appear, and BIRD 1.5+ wants the nexthop as a quoted string, `via "203.0.113.123"`.

Verify in this order. `birdc show protocol` for `Established`. `birdc show route export <session> all` to confirm your prefix is actually being exported (it is normal for it to be unreachable at this stage because nothing is bound yet). Then bring up the dummy interface and re-check. If you want outbound traffic to use your own prefix as source, add a lower-metric default route with an explicit `src`, the trick one IPv6-only setup used with `metric 512`.

Convergence is the part nobody warns you about: allow up to 72 hours for the whole internet to accept the prefix. If it is still dark after that, check a looking glass for propagation and an IRR explorer for a valid route6 object and RPKI validity.

The config is a couple of hours of work; the waiting is the slow part. 👉 [Pick the plan you'll be configuring here](https://my.frantech.ca/aff.php?aff=7343)

## What the whole thing actually costs

The VPS is the smallest line item. Budget for four:

- **The box.** $3.00/mo at Frantech for 512 MB, $10.00/mo for 2 GB.
- **The session.** Varies by host. Catalyst Host includes it with no extra fee on vDedi plans from $29/mo, which tells you the fee can be zero but is not guaranteed anywhere.
- **Address space.** If you do not hold a /24, you buy or lease one. Catalyst sells additional IPs at $1 per IP per month, which works out to roughly $256/mo for a full /24 at that rate. IPv6 is the cheap side: a /48 is a slice of a /44 allocation.
- **Registry overhead.** One 2022 writeup put a LIR-sponsored ASN at about $54 one-off plus roughly $48/year for a /44 of IPv6; a 2024 post notes RIPE charging €50/year for an ASN. Both are reported figures, not quotes, and they change.

Add the unpaid cost: IRR objects, ROA records, a staff approval step at some hosts, and up to 72 hours of waiting for convergence.

## Who should not buy one

If you do not hold an ASN and have no intention of getting one, a BGP VPS is complexity with no payoff. Ask support whether a private AS is available first; a 2022 Pufferfish Host doc shows that model exists, and it lets you announce without registry paperwork.

If what you actually need is a website with a stable IP, stop here. A plain VPS does that for less money and less risk.

If your interest is IPv6 experimentation on a budget, an IPv6-only BGP VPS is the cheapest route into a real session, but only if you can reach it. The author of that 2024 walkthrough had no native IPv6 and had to SSH in through Cloudflare WARP.

## FAQ

**Do I need my own ASN?** At Vultr and Catalyst Host, yes, verified. At others, a private AS may be available. Frantech's flow is ticket-based with your ASN, which implies you bring one.

**Can I announce something smaller than a /24?** Not to the global table. /24 IPv4 and /48 IPv6 are the floors.

**How long until my prefix works?** The session itself comes up in minutes. RPKI propagation can take up to 24 hours at some upstreams, and full global acceptance up to 72 hours.

**Why does the provider insist on a control-panel reboot?** Because BGP is enabled on their side against your instance, and a running instance does not pick that up. Vultr puts this first in its troubleshooting list, precisely because people reboot over SSH, see no change, and open a ticket.

**What happens if my single VPS goes down?** Its routes are withdrawn and your prefix goes dark. Two nodes announcing the same prefix, with a prepend on the standby, is the usual fix.

**What if my prefix has no ROA?** At Catalyst it is rejected outright. Elsewhere it may be accepted locally and filtered by upstreams, which looks identical from your side: `Established`, no traffic.

## How to choose

You hold an ASN and a /48, and you want the cheapest real session: 512 MB at $3.00/mo, default-route view. You want the full table or on-box filtering: 2 GB at $10.00/mo, and note the 4 GB tier still gives you one vCPU. You need the prefix to survive a node failure: two boxes in the same location announcing the same prefix, with a prepend or BFD for faster failover. You have no ASN: ask about a private AS before you buy anything.

Five questions worth putting in the pre-sales ticket: is the session itself billed; do you require my own ASN and a valid ROA; what is the max-prefix per session and which prefix lengths actually reach transit; is MD5 supported or required, and which table views can I take; can two of my VPS in the same location peer the same prefix.

👉 [Start from the Frantech cart, take the smallest plan that fits the job, and open the BGP ticket with your ASN before you scale up](https://my.frantech.ca/aff.php?aff=7343)
