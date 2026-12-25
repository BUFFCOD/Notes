in netflow

what you want to collect
a record is

what is being matched on

Source ip 
destionation ip
protocol




Exporter
specify where to send the cached flow information



monitor

include records that match the specified criteria
and 
include exporter information in the flow records


config
ip flow ingress
ip flow egress
ip flow-export destination <ip-address> <port>
 