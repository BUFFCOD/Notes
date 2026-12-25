# Multicast

## PIM (Protocol Independent Multicast)

PIM is a routing protocol used to efficiently route Internet Protocol (IP) packets to multicast groups that may span wide-area and inter-domain internets. It is designed to support both sparse and dense multicast groups, making it versatile for various network topologies.

---

## IGMP (Internet Group Management Protocol)

IGMP is a communication protocol used by hosts and adjacent routers on IP networks to establish multicast group memberships. It allows a host to inform its local router that it wants to receive transmissions addressed to a specific multicast group.

---

## Useful Commands

### R4 Config

```text
ip multicast-routing
ip pim rp-address 2.2.2.2

int range gig 1/0,gig2/0,fa4/1
 ip pim sparse-mode
```

### R4 Test

```text
ping 224.67.8.3 source gig 2/0
```

### Verify (All Routers)

```text
show ip mroute
show ip pim neighbor
show ip igmp interface
```

