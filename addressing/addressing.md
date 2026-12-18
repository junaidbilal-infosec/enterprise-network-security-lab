# IPv4 and IPv6 Addressing

## IPv4 departmental networks
All departmental networks use mask `255.255.255.0` (/24).

| Department | Network | Default gateway | Router interface |
|---|---|---|---|
| Administration | 192.168.10.0/24 | 192.168.10.1 | GigabitEthernet0/0 |
| IT | 192.168.20.0/24 | 192.168.20.1 | GigabitEthernet0/1 |
| Finance | 192.168.30.0/24 | 192.168.30.1 | GigabitEthernet0/2 |

Captured router interface status:

| Interface | IPv4 address | Status |
|---|---|---|
| GigabitEthernet0/0 | 192.168.10.1 | up/up |
| GigabitEthernet0/1 | 192.168.20.1 | up/up |
| GigabitEthernet0/2 | 192.168.30.1 | up/up |
| Vlan1 | Unassigned | administratively down/down |

## Server addressing
| Server | Role | IPv4 address | Mask | Gateway |
|---|---|---|---|---|
| Server2 | DNS | 192.168.10.10 | 255.255.255.0 | 192.168.10.1 |
| Server0 | DHCP | 192.168.10.2 | 255.255.255.0 | 192.168.10.1 |
| Server1 | IT web server | 192.168.10.11 | 255.255.255.0 | 192.168.10.1 |
| Server3 | Finance web server | 192.168.10.12 | 255.255.255.0 | 192.168.10.1 |

All servers sit in the Administration subnet. The DHCP pools start at .21, so they do not overlap with the static server addresses.

## IPv6 router addressing
Captured `show ipv6 interface brief`:

| Interface | Global IPv6 address | Link-local address |
|---|---|---|
| GigabitEthernet0/0 | 2001:10:ABCD::1 | FE80::230:A3FF:FE11:EB01 |
| GigabitEthernet0/1 | 2001:20:ABCD::1 | FE80::230:A3FF:FE11:EB02 |
| GigabitEthernet0/2 | 2001:30:ABCD::1 | FE80::230:A3FF:FE11:EB03 |

All three interfaces were up/up. Client IPv6 addresses and prefix lengths were not fully captured.
