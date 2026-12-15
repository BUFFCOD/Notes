# Spanning Tree Protocol: Command Reference

## Root Bridge Election

```
show spanning-tree
show spanning-tree vlan [id]
show spanning-tree root
show spanning-tree blockedports

(config) spanning-tree vlan [id] priority [value]
(config) spanning-tree vlan [id] root {primary | secondary}
```

## STP Timers

```
(config) spanning-tree vlan [id] hello-time [seconds]
(config) spanning-tree vlan [id] forward-time [seconds]
(config) spanning-tree vlan [id] max-age [seconds]

(config) spanning-tree vlan [id] root {primary | secondary} diameter [#] hello-time [seconds]

debug spanning-tree bpdu transmit
debug spanning-tree events
```

## Port Cost / Path Selection

```
show spanning-tree interface [id]
show spanning-tree blockedports

(config)    spanning-tree pathcost method {short | long}
(config-if) spanning-tree [vlan [id]] cost [value]
```

## PortFast

```
show spanning-tree vlan [id]
show spanning-tree interface [id] detail

(config)    spanning-tree portfast default
(config-if) spanning-tree portfast
(config-if) spanning-tree portfast trunk
```

## MST (Multiple Spanning Tree)

### Required Config

```
(config)     spanning-tree mode mst
(config)     spanning-tree mst configuration
(config-mst) name [string]
(config-mst) revision [id]
(config-mst) instance [id] vlan [id-list]
```

### Optional Config

```
(config-if) spanning-tree mst [id] cost [value]
(config-if) spanning-tree mst [id] port-priority [value]
(config)    spanning-tree mst hello-time [value]
(config)    spanning-tree mst forward-delay [value]
(config)    spanning-tree mst max-age [value]
```

### Verification

```
show spanning-tree
show spanning-tree mst configuration
debug spanning-tree mstp [option]
```

## Command Glossary

| Command | Description |
|---|---|
| `spanning-tree mode mst` | Enables MST mode |
| `spanning-tree mst configuration` | Enters MST configuration mode |
| `name region-name` | Sets the MST region name |
| `revision version` | Sets the MST configuration revision number |
| `instance instance-id vlan vlan-range` | Maps one or more VLANs to an MST instance |
| `show interfaces [type number]` | Shows Layer 2 status for interfaces; with type/number, shows detail for that interface |
| `show running-config` | Shows the active configuration |
| `show spanning-tree` | Shows spanning-tree state information |
| `show spanning-tree interface {interface-id \| port-channel number}` | Shows the MST config for the given interface |
| `show spanning-tree mst [instance-id \| configuration]` | Shows the switch's MST configuration |
| `show spanning-tree root [address \| cost \| detail \| port \| priority]` | Shows root bridge status and config |
| `show spanning-tree summary` | Shows a summary of port states |
| `show vlan` | Shows VLAN information |