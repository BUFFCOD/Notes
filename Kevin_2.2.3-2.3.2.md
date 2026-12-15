# Combine GRE with IP VPN 


Site to Site VPNs are often used to connect two or more sites over the Internet. However, in some cases, you may want to combine GRE (Generic Routing Encapsulation) with an IP VPN to achieve specific networking goals.



CAn use common broadband tech

Transparent to the client devices

Can use router or a dedicate VPN concentrator


## GRE (Generic Routing Encapsulation)

Does not provide security

Can encapsulate nearly any type of data



## IPsec


Provides:
encryption
hashing
authetication PSK or digital certificates
anti replay 

applies serial number to packets



Can only encapuslate unicast ip packets


Two modes

Transport mode: encrypts only the payload of the IP packet, leaving the header intact. This mode is typically used for end-to-end communication between two hosts.

Tunnel mode: encrypts the entire IP packet, including the header. This mode is commonly used for site-to-site VPNs, where the entire packet needs to be protected during transit between two networks.



Establish IKE phase1 tunnel and ISakmp tunnel

Establish IKE Phase 2 tunnel




GRE over IPsec



GRE encapsulates nearly any traffic type into GRE packet, which are unicast ip packets

The GRE are protected over the IPsec tunnel


![VPN Ipsec GRE](images/GRE.png)


Config:





