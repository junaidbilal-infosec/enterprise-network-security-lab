# Centralised DHCP and DNS

## DHCP (server 192.168.10.2)
| Department | Pool name | Default gateway | DNS server | Start IP | Mask | Max users |
|---|---|---|---|---|---|---|
| IT | serverPool1 | 192.168.20.1 | 192.168.10.10 | 192.168.20.21 | 255.255.255.0 | 50 |
| Administration | serverPool | 192.168.10.1 | 192.168.10.10 | 192.168.10.21 | 255.255.255.0 | 50 |
| Finance | serverPool2 | 192.168.30.1 | 192.168.10.10 | 192.168.30.21 | 255.255.255.0 | 50 |

**To verify:** a centralised DHCP server serving remote subnets normally needs DHCP relay on the router interfaces (`ip helper-address 192.168.10.2` on the IT and Finance interfaces). The exact configuration was not captured in my evidence. Check it with `show running-config`.

## DNS (server 192.168.10.10)
| Record type | Hostname | Address |
|---|---|---|
| A | it.company.local | 192.168.10.11 |
| A | finance.company.local | 192.168.10.12 |

## Web hosting
- IT website: it.company.local on 192.168.10.11
- Finance website: finance.company.local on 192.168.10.12

The two websites are hosted on separate Packet Tracer servers.
