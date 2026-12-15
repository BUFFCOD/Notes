# FHRPs (First Hop Redundancy Protocols)

## HSRP (Hot Standby Router Protocol)

Cisco proprietary. Highest priority wins (default 100). Active router forwards traffic; standby takes over if active fails.

### HSRP Config

```text
(config-if) standby [group] ip [virtual-ip]                                    ! Activate HSRP
(config-if) standby [group] priority [1-255]                                   ! Set priority (default 100)
(config-if) standby [group] preempt [delay minimum seconds]                    ! Enable preemption
(config-if) standby [group] authentication {text string | md5 key-chain name}  ! Authentication
(config-if) standby [group] timers [msec] hellotime [msec] holdtime            ! Timers (default: hello 3s, hold 10s)
(config-if) standby [group] track [object] decrement [value]                   ! Track object, decrement priority
```

### HSRPv2

| Feature | v1 | v2 |
| --- | --- | --- |
| Group range | 0–255 | 0–4095 |
| Multicast | 224.0.0.2 | 224.0.0.102 |
| Virtual MAC | 0000.0C07.ACxx | 0000.0C9F.Fxxx |
| IPv6 support | No | Yes |
| Millisecond timers | Limited | Full support |

```text
(config-if) standby version 2    ! Enable HSRPv2 on the interface
```

### HSRP Verify

```text
show standby
show standby brief
```

---

## VRRP (Virtual Router Redundancy Protocol)

Open standard (RFC 5798). Uses term "Master" instead of "Active". Preemption is **on by default**. If the virtual IP matches the interface IP, that router becomes the owner (priority 255).

### VRRP Config

```text
(config-if) vrrp [group] ip [virtual-ip]                          ! Activate VRRP
(config-if) vrrp [group] priority [1-255]                         ! Set priority (default 100)
(config-if) vrrp [group] preempt                                  ! Preemption (on by default)
(config-if) vrrp [group] timers advertise [msec] seconds          ! Advertise timer (default 1s)
(config-if) vrrp [group] track [object] decrement [value]         ! Track object, decrement priority
```

### VRRP Verify

```text
show vrrp
show vrrp brief
```

---

## GLBP (Gateway Load Balancing Protocol)

Cisco proprietary. Unlike HSRP/VRRP, all routers can actively forward traffic simultaneously. One **AVG** (Active Virtual Gateway) per group answers ARPs and assigns virtual MACs to **AVFs** (Active Virtual Forwarders). Default priority 100; highest becomes AVG.

### GLBP Config

```text
(config-if) glbp [group] ip [virtual-ip]                                        ! Activate GLBP
(config-if) glbp [group] priority [1-255]                                       ! Set priority (default 100)
(config-if) glbp [group] preempt [delay minimum seconds]                        ! Enable preemption for AVG
(config-if) glbp [group] load-balancing {round-robin | weighted | host-dependent} ! Load balancing method (default: round-robin)
(config-if) glbp [group] timers [msec] hellotime [msec] holdtime                ! Timers (default: hello 3s, hold 10s)
(config-if) glbp [group] weighting [max] lower [lower] upper [upper]            ! Weighting thresholds (for weighted LB)
(config-if) glbp [group] track [object] decrement [value]                       ! Track object, decrement weighting
```

### GLBP Verify

```text
show glbp
show glbp brief
```
