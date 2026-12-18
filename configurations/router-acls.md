# Router Extended ACLs

## Policy
| Source department | IT website | Finance website |
|---|---|---|
| Administration | Allow | Allow |
| IT | Allow | Block |
| Finance | Block | Allow |

The rules target TCP 80 (HTTP) and TCP 443 (HTTPS). DNS (port 53) is not blocked.

## Captured FINANCE-WEB-ACCESS
```cisco
ip access-list extended FINANCE-WEB-ACCESS
 10 deny tcp 192.168.20.0 0.0.0.255 host 192.168.10.12 eq www
 20 deny tcp 192.168.20.0 0.0.0.255 host 192.168.10.12 eq 443
 30 permit ip any any
Rules 10 and 20 deny HTTP/HTTPS from the IT subnet to the Finance web server.

### Commands used to create FINANCE-WEB-ACCESS
```cisco
enable
configure terminal
ip access-list extended FINANCE-WEB-ACCESS
 deny tcp 192.168.20.0 0.0.0.255 host 192.168.10.12 eq www
 deny tcp 192.168.20.0 0.0.0.255 host 192.168.10.12 eq 443
 permit ip any any
 deny tcp 192.168.20.0 0.0.0.255 host 192.168.10.10 eq www
 deny tcp 192.168.20.0 0.0.0.255 host 192.168.10.10 eq 443
 exit
```
The sequence numbers 10 to 50 are assigned automatically in the order the lines were entered.

### Recommended cleanup (not part of the captured evidence)
```cisco
ip access-list extended FINANCE-WEB-ACCESS
 no 40
 no 50
```
Keep the `permit ip any any` rule last, so that other traffic is not blocked.

## Captured IT-WEB-ACCESS
```cisco
ip access-list extended IT-WEB-ACCESS
 10 deny tcp 192.168.30.0 0.0.0.255 host 192.168.10.11 eq www
 20 deny tcp 192.168.30.0 0.0.0.255 host 192.168.10.11 eq 443
 30 permit ip any any
```
Rules 10 and 20 deny HTTP/HTTPS from the Finance subnet to the IT web server.

### Commands used to create IT-WEB-ACCESS
```cisco
ip access-list extended IT-WEB-ACCESS
 deny tcp 192.168.30.0 0.0.0.255 host 192.168.10.11 eq www
 deny tcp 192.168.30.0 0.0.0.255 host 192.168.10.11 eq 443
 permit ip any any
 exit
```

### Applying the ACLs to the router interfaces
```cisco
interface GigabitEthernet0/1
 ip access-group FINANCE-WEB-ACCESS in
 exit
interface GigabitEthernet0/2
 ip access-group IT-WEB-ACCESS in
 exit
end
```

### Saving the configuration
```cisco
copy running-config startup-config
```

## Rule meanings
- `deny` / `permit`: discard or allow matching traffic
- `192.168.20.0 0.0.0.255`: IT subnet; `192.168.30.0 0.0.0.255`: Finance subnet
- `host 192.168.10.12`: Finance web server; `host 192.168.10.11`: IT web server
- `eq www`: TCP port 80; `eq 443`: TCP port 443
- `permit ip any any`: allow all other IPv4 traffic not matched earlier

## To verify
I confirmed that both ACLs were applied to the intended department interfaces. Verify with:
```cisco
show ip interface
show running-config
show access-lists
```
