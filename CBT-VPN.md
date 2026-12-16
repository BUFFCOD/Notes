# VPN: Site-to-Site IPsec on Cisco

## IPsec Overview

IPsec needs 2 sets of parameters:

- **IKE parameters**: defined in the ISAKMP policy
- **IPsec parameters**: defined in the transform set and IPsec profile

### IKE Phases

- **Phase 1**: Defines the key exchange method and validates the IKE policy between peers. Establishes a secure channel for further negotiation.
- **Phase 2**: Negotiates the IPsec parameters and establishes the IPsec Security Associations (SAs) for the actual data transfer. Peers exchange and match IPsec policies for authentication and encryption of data traffic.

The IKE and IPsec parameters must match on both sides of the tunnel. IKE must also be enabled for IPsec to work. If it is disabled, turn it on with `crypto isakmp enable`.

---

## Steps to Set Up an IPsec Tunnel

1. **Define the ISAKMP policy**
   - `crypto isakmp policy <policy-number>` creates a new ISAKMP policy.
   - Specify the encryption, hash, authentication method, and Diffie-Hellman group.
   - Mnemonic **HAGLE**: Hash, Authentication, Group, Lifetime, Encryption
2. **Transform set**
   - `crypto ipsec transform-set <transform-set-name> <encryption> <hash>` defines how the IPsec traffic will be encrypted and authenticated.
3. **IPsec profile**
   - `crypto ipsec profile <profile-name>` creates an IPsec profile and associates it with the transform set from the previous step.
4. **Define the tunnel interface**
   - `interface Tunnel <tunnel-number>` creates a tunnel interface.
   - `ip address <ip-address> <subnet-mask>` assigns it an IP address.

---

## ISAKMP Policy (Phase 1)

To see the configured policies, use `show crypto isakmp policy`. If no custom policies are configured, built-in defaults are available: policy **65507** is the most secure and recommended, and **65514** is the least secure and not recommended.

| Parameter      | Options                                          | Default          | Recommended                          |
| -------------- | ------------------------------------------------ | ---------------- | ------------------------------------ |
| authentication | pre-share \| rsa-encr \| rsa-sig                 | rsa-sig          | (varies)                             |
| encryption     | des \| 3des \| aes \| aes [128\|192\|256]        | des              | aes (or higher)                      |
| group          | 1 \| 2 \| 5 \| 14 \| 15 \| 16 \| 19 \| 20 \| 24  | 1                | 14 (or higher)                       |
| hash           | md5 \| sha \| sha256 \| sha384 \| sha512         | sha              | sha256 (or higher)                   |
| lifetime       | 60-86400 (in seconds)                            | 86400 (24 hours) | (shorter timeframes are more secure) |

### Default Custom Policy

A new custom policy starts with these defaults, so you need to keep changing it to the values you want:

```text
Global IKE policy
Protection suite of priority 10
        encryption algorithm:   DES - Data Encryption Standard (56 bit keys).
        hash algorithm:         Secure Hash Standard
        authentication method:  Rivest-Shamir-Adleman Signature
        Diffie-Hellman group:   #1 (768 bit)
        lifetime:               86400 seconds, no volume limit
```

Whatever policy you make must match on both sides of the tunnel. If you use a custom policy, create it on both sides and make sure the two match.

### Pre-Shared Key

```text
(config) crypto isakmp key <key> address <peer-ip-address>    ! Pre-shared key for authentication between peers
```

Use the same key on both sides of the tunnel.

---

## IPsec Transform Set (Phase 2)

```text
(config) crypto ipsec transform-set <transform-set-name> <encryption> <hash>
```

```text
R1(config)#crypto ipsec transform-set S2S-VPN esp-aes ?
  128              128 bit keys.
  192              192 bit keys.
  256              256 bit keys.
  ah-md5-hmac      AH-HMAC-MD5 transform
  ah-sha-hmac      AH-HMAC-SHA transform
  ah-sha256-hmac   AH-HMAC-SHA256 transform
  ah-sha384-hmac   AH-HMAC-SHA384 transform
  ah-sha512-hmac   AH-HMAC-SHA512 transform
  comp-lzs         IP Compression using the LZS compression algorithm
  esp-md5-hmac     ESP transform using HMAC-MD5 auth
  esp-sha-hmac     ESP transform using HMAC-SHA auth
  esp-sha256-hmac  ESP transform using HMAC-SHA256 auth
  esp-sha384-hmac  ESP transform using HMAC-SHA384 auth
  esp-sha512-hmac  ESP transform using HMAC-SHA512 auth
  <cr>
```

The bit number is the key size for the encryption algorithm. The higher the number, the more secure it is. The default is 128-bit keys.

### What a Transform Set Is

An IPsec transform set defines how Phase 2 (IPsec SA) traffic is protected: which security protocol, which encryption and integrity algorithms, and which mode to use. It's the Phase 2 counterpart to the ISAKMP policy. The peers have to agree on a matching transform set before the IPsec SAs can come up.

What it specifies:

- **Security protocol**: ESP (encryption plus integrity) or AH (integrity only, with no encryption and no NAT support).
- **Encryption**: `esp-aes 256`, `esp-3des`, `esp-gcm`, and so on.
- **Integrity/HMAC**: `esp-sha256-hmac`, `esp-sha-hmac`, and so on.
- **Mode**: tunnel (the default, which wraps the whole original IP packet) or transport (protects only the payload, for host-to-host traffic or GRE over IPsec).

---

## Interesting Traffic (ACL)

An access list defines the "interesting traffic" that will be encrypted and sent through the tunnel.

```text
(config) access-list <acl-number> permit ip <source-ip> <source-wildcard> <destination-ip> <destination-wildcard>
```

---

## Crypto Map

A crypto map ties the ACL to the transform set and peer. Once created, it is applied to the physical interface that the tunnel uses.

```text
(config) crypto map <map-name> <sequence-number> ipsec-isakmp     ! Create the crypto map
(config-crypto-map) set peer <peer-ip-address>                    ! Remote peer's IP address
(config-crypto-map) set transform-set <transform-set-name>        ! Transform set to use
(config-crypto-map) match address <acl-number>                    ! Interesting traffic ACL
(config) interface <interface-name>
(config-if) crypto map <map-name>                                 ! Apply to the physical interface
```

Applying the crypto map to the interface enables the IPsec tunnel on that interface.

---

## Verify

```text
show crypto isakmp policy                      ! ISAKMP (Phase 1) policies
show crypto ipsec sa                           ! IPsec security associations
show crypto ipsec transform-set <name>         ! Transform set details
```

```text
R1#sh cry ips trans S2S-VPN
{ esp-256-aes esp-sha256-hmac  }
   will negotiate = { Tunnel,  },
```
