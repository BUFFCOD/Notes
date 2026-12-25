Switched port analyzer (SPAN) is a feature that allows you to monitor network traffic by mirroring packets from one or more source ports to a destination port. This is useful for network troubleshooting, performance monitoring, and security analysis. this done on the same switch or on a remote switch (RSPAN).


erspan (Remote Switched Port Analyzer) is an extension of SPAN that allows you to monitor traffic from a source port on one switch and send it to a destination port on another switch. This is useful for monitoring traffic across different switches in a network. but uses encapsulation to send the mirrored traffic over the network, which can introduce additional overhead and complexity. ERSPAN is typically used in larger networks where monitoring traffic across multiple switches is necessary.


config

monitor session <session-number> source interface <source-interface>
monitor session <session-number> destination interface <destination-interface>








Useful commands:


! SW1 and SW2
vlan 999
remote-span

SW2
monitor session 2 source int gig 0/1
monitor session 2 dest remote vlan 999

SW1
monitor session 2 source remote vlan 999
monitor session 2 dest int gig 3/3
