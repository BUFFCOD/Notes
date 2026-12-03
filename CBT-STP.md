show spanning-tree
show spanning-tree vlan [id]
show spanning-tree blockedports
spanning-tree vlan [id] priority [value]
show spanning-tree vlan [id]
show spanning-tree root
(config) spanning-tree vlan [id] root [primary | secondary]

debug spanning-tree bpdu transmit
debug spanning-tree events
spanning-tree vlan [id] hello-time [seconds]
spanning-tree vlan [id] forward-time [seconds]
spanning-tree vlan [id] max-age [seconds]


show spanning-tree
spanning-tree vlan 1 root [primary | secondary] diameter [#] hello-time [seconds]



show spanning-tree
show spanning-tree interface [id]
show spanning-tree blockedports
(config) spanning-tree pathcost method [short | long]
(config-if) spanning-tree [vlan + id] cost [value]



show spanning-tree vlan [id]
show spanning-tree interface [id] detail
(config) spanning-tree portfast default
(config-if) spanning-tree portfast
(config-if) spanning-tree portfast trunk




(config) spanning-tree mode mst
(config) spanning-tree mst configuration
(config-mst) name [string]
(config-mst) revision [id]
(config-mst) instance [id] vlan [id-list]
Optional Configs
(config-if) spanning-tree mst [id] cost [value]
(config-if) spanning-tree mst [id] port-priority [value]
(config) spanning-tree mst hello-time [value]
(config) spanning-tree mst forward-delay [value]
(config) spanning-tree mst max-age [value]
Verification Commands
show spanning-tree
show spanning-tree mst configuration
debug spanning-tree mstp [option]