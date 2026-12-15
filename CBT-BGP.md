# BGP (Border Gateway Protocol)

## Path Selection

BGP compares paths in order and stops at the first step that breaks the tie. Mnemonic: **"We Love Oranges AS Oranges Mean Pure Refreshment"**.

| # | Attribute | Preferred |
| --- | --- | --- |
| 1 | Weight (Cisco only, local to the router) | Higher |
| 2 | Local Preference (shared within the AS, default 100) | Higher |
| 3 | Locally originated (`network`, `aggregate-address`, redistribution; shows next hop `0.0.0.0`) | Locally originated |
| 4 | AS_PATH length | Shorter |
| 5 | Origin code | IGP (`i`) < EGP (`e`) < Incomplete (`?`) |
| 6 | MED (Multi-Exit Discriminator) | Lower |
| 7 | Path type | eBGP over iBGP |
| 8 | IGP metric to the next hop | Lower |
| 9 | Oldest eBGP path | Older (more stable) |
| 10 | Router ID of neighbor | Lower |
| 11 | Neighbor IP address | Lower |

> Next hop `0.0.0.0` isn't an attribute that's "best" on its own. It means the router originated the route itself, and step 3 prefers locally originated routes.

The BGP table (Loc-RIB) holds every path learned. The best path for each prefix is marked `>` in `show ip bgp` and gets offered to the routing table (RIB).

---

## Router ID

Selected the same way as OSPF:

1. Manually set with `bgp router-id`
2. Highest IP on an up/up loopback
3. Highest IP on an up/up physical interface

---

## Basic Config

```text
(config) router bgp [asn]                                    ! Start the BGP process (one per router)
(config-router) bgp router-id [ip]                           ! Set the router ID manually
(config-router) neighbor [ip] remote-as [asn]                ! Define a peer (same ASN = iBGP, different = eBGP)
(config-router) network [prefix] mask [subnet-mask]          ! Advertise a prefix into BGP
```

### `network` Command

- Uses a **subnet mask** with the `mask` keyword, not a wildcard mask like OSPF. If you leave `mask` off, it assumes the classful mask.
- It does **not** turn BGP on for interfaces like the OSPF `network` command does. It only advertises a prefix.
- The prefix and mask must **exactly match** a route already in the routing table, or BGP won't advertise it.
- Once it's in the BGP table, the route goes to **all** BGP neighbors (iBGP and eBGP), subject to normal BGP rules. It isn't limited to the local AS.

---

## Address Families and `bgp default ipv4-unicast`

On IOS/IOS-XE, `bgp default ipv4-unicast` is **on by default**: every neighbor you define is activated for the IPv4 unicast address family automatically.

If you turn it off, neighbors are defined but don't exchange any routes until you activate them under an address family:

```text
(config-router) no bgp default ipv4-unicast
(config-router) neighbor [ip] remote-as [asn]
(config-router) address-family ipv4 unicast                  ! Or: address-family ipv6 unicast
(config-router-af) neighbor [ip] activate                    ! Exchange routes with this neighbor in this AF
(config-router-af) network [prefix] mask [subnet-mask]
```

This is the usual setup for multiprotocol BGP (IPv4 and IPv6), because it keeps each address family separate.

---

## Route Summarization (`aggregate-address`)

```text
(config-router) aggregate-address [prefix] [mask]                         ! Advertise the summary AND the specific routes
(config-router) aggregate-address [prefix] [mask] summary-only            ! Advertise only the summary
(config-router) aggregate-address [prefix] [mask] summary-only as-set     ! Summary only, and keep the AS info of the component routes
```

At least one component (more specific) route has to be in the BGP table for the aggregate to be created.

### `summary-only`

Suppresses the more specific routes so **all neighbors** see only the summary. Specific routes show `s` (suppressed) in `show ip bgp`.

Without `summary-only`, neighbors see:

```text
192.168.1.0/24
192.168.1.0/27
192.168.1.64/26
```

With `summary-only`, neighbors see:

```text
192.168.1.0/24
```

### `as-set`

A summary normally drops the AS_PATH info of its component routes. The router sets the AS_PATH to start from its own AS and adds the `ATOMIC_AGGREGATE` attribute. Losing that path info can cause routing loops.

`as-set` puts every AS number from the component routes into the summary's AS_PATH as an **unordered set**, shown in braces:

```text
Network          Next Hop      Metric LocPrf Weight Path
*> 192.168.1.0/24  0.0.0.0                  32768 {65002,65003} i
```

If a router receives a route that already has its own ASN in the AS_PATH, it rejects the route. So the set keeps loop prevention working.

---

## Null0 Routes

Null0 is a virtual interface that drops anything sent to it, so it acts as a "black hole" route. By default, Cisco sends ICMP unreachables back for traffic dropped on Null0. Use `no ip unreachables` on `interface Null0` to drop traffic silently.

When you create a BGP aggregate, the router automatically installs a summary route that points at Null0:

```text
      192.168.1.0/24 is variably subnetted, 5 subnets, 4 masks
B        192.168.1.0/24 [200/0], 00:00:11, Null0
```

- `[200/0]`: locally generated BGP routes use AD 200, the same as iBGP.
- Purpose: **loop prevention**. Traffic for part of the summary that you don't have a more specific route for gets dropped instead of following a default route back upstream, where it would loop.

You can do the same thing by hand with a static route, which is common when you advertise a summary with the `network` command, because that route must exist in the routing table:

```text
(config) ip route 10.0.0.0 255.255.0.0 Null0
```

```text
S     10.0.0.0/16 is directly connected, Null0
```

---

## Verify

```text
show ip bgp                       ! BGP table: best path (>), valid (*), suppressed (s), AS path, origin
show ip bgp summary               ! Neighbors, state, prefixes received
show ip bgp neighbors [ip]        ! Detailed neighbor info
show ip bgp [prefix]              ! All paths and attributes for one prefix
show ip route bgp                 ! BGP routes installed in the routing table
```
---

## LAB

![BGP LAB](images/BGP-LAB.png)