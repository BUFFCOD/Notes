Useful Commands:

access-list 123 permit ip 10.1.7.0 0.0.0.255 host 6.6.6.6
route-map PBR permit 10
match ip address 123
set ip next-hop 10.78.0.8
exit

int gig 0/0
ip policy route-map PBR
exit
ip local policy route-map PBR
end

show access-list
show route-map
show ip policy   
debug ip policy