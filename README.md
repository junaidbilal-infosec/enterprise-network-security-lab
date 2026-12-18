# Enterprise Network Security Lab (Cisco Packet Tracer)

**Status:** Completed in Cisco Packet Tracer (simulation). A few verification items are listed openly in [Items to verify](#items-to-verify).

A three-department enterprise network with centralised DHCP and DNS, separate IT and Finance web servers, IPv4/IPv6 addressing, switch Port Security and extended ACL-based website access control.

> This is a student lab built in a simulator. It is not a production design.

## Objectives
- Design and address a multi-department network and route between departments
- Provide centralised DHCP and DNS services
- Host separate internal websites for IT and Finance
- Restrict inter-department website access with extended ACLs
- Protect access switch ports with sticky-MAC Port Security
- Verify the network with Cisco IOS `show` commands and browser tests

## Topology
- One Cisco 2911 router
- Three department switches: Administration, IT, Finance
- Nine PCs (three per department: PC0-PC2, PC3-PC5, PC6-PC8)
- Servers: DNS, DHCP, IT web server, Finance web server

Topology diagram: add `network-topology.png` to the [topology](topology/) folder.

## Technologies and concepts
Cisco Packet Tracer, Cisco IOS CLI, IPv4/IPv6 addressing, DHCP, DNS, HTTP, router-based inter-department routing, extended access control lists (ACLs), Layer 2 Port Security.

## Documentation
| Topic | File |
|---|---|
| IPv4 and IPv6 addressing | [addressing/addressing.md](addressing/addressing.md) |
| DHCP and DNS | [configurations/dhcp-dns.md](configurations/dhcp-dns.md) |
| Router ACLs and web access policy | [configurations/router-acls.md](configurations/router-acls.md) |
| Switch Port Security | [configurations/switch-port-security.md](configurations/switch-port-security.md) |
| Testing and verification | [testing/verification-and-test-cases.md](testing/verification-and-test-cases.md) |

## Departmental website access policy
| Source department | IT website (192.168.10.11) | Finance website (192.168.10.12) |
|---|---|---|
| Administration | Allow | Allow |
| IT | Allow | Block |
| Finance | Block | Allow |

## Results
Website access tests behaved as intended in Packet Tracer (see the testing document).

## Items to verify
These were not fully visible in my captured evidence, so they are marked as unverified instead of assumed:
- Exact ACL interface and direction mapping
- Which department switch produced the Port Security output, and the output for the other two switches
- Exact unused switch-port ranges that were shut down
- DHCP relay (`ip helper-address`) configuration on the router interfaces
- Full client IPv6 addresses and prefix lengths
- Whether HTTPS is enabled and tested on both web servers

## Known issue found in review
In the captured `FINANCE-WEB-ACCESS` ACL, `permit ip any any` (rule 30) appears before rules 40 and 50, so those two rules can never match. They are also not needed for the stated policy. See [router-acls.md](configurations/router-acls.md) for the recommended cleanup.

## What I learned
- How subnet design, default gateways and router interfaces fit together
- Why a centralised DHCP server needs DHCP relay for remote subnets
- That ACL rules are processed top-down, so rule order matters
- How sticky-MAC Port Security limits devices on an access port

## Author
Junaid Bilal Abbasi, BS Cybersecurity, University of Haripur
Portfolio: https://junaidbilal-infosec.github.io
