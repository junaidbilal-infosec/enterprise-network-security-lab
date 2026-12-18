# Switch Port Security

Captured output from one switch:

| Port | Max secure MACs | Current secure MACs | Violation count | Violation action |
|---|---|---|---|---|
| Fa0/3 | 1 | 1 | 0 | Shutdown |
| Fa0/4 | 1 | 1 | 0 | Shutdown |
| Fa0/5 | 1 | 1 | 0 | Shutdown |

Sticky MAC table:

| Port | MAC address | Type |
|---|---|---|
| Fa0/3 | 00E0.F7E1.E7EC | SecureSticky |
| Fa0/4 | 0001.6343.CDD7 | SecureSticky |
| Fa0/5 | 00E0.8F33.2DC9 | SecureSticky |

## Commands used to configure Port Security
```cisco
enable
configure terminal
interface range fastEthernet 0/3 - 5
 switchport mode access
 switchport port-security
 switchport port-security maximum 1
 switchport port-security mac-address sticky
 switchport port-security violation shutdown
 exit
```
Sticky MAC addresses are learned after a connected device sends traffic, which is why the table shows one SecureSticky entry per port.

### Shutting down unused ports
```cisco
interface range fastEthernet 0/6 - 24
 shutdown
 exit
end
```

### Saving the configuration
```cisco
copy running-config startup-config
```
## Useful commands
```cisco
show port-security
show port-security address
show port-security interface fastEthernet 0/3
show interfaces status
```
