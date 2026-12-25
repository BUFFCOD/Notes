

IACL - control mgmt to the network infrasture device. The IACL is used to control the management access to the network infrastructure device. It can be used to permit or deny access to specific management protocols such as SSH, Telnet, SNMP, etc. The IACL can also be used to restrict access based on source IP addresses or subnets.





Control plane policing (CoPP) 

1- ID traffic


first step make acl example permit icmp any any


then make class-map

what action we want to take on this traffic, for example police it or drop it or rate-limit it.


then make policy-map and attach the class-map to it and define the action we want to take on this traffic.


then where do we want to apply this policy-map? we can apply it to the control plane of the device using the command "control-plane" and then "service-policy input <policy-map-name>".




