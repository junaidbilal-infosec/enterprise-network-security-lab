# Testing and Verification

Website access tests were reported to work as intended in Packet Tracer.

| Test source | Destination | Expected result |
|---|---|---|
| Administration PC | http://it.company.local | Allow |
| Administration PC | http://finance.company.local | Allow |
| IT PC | http://it.company.local | Allow |
| IT PC | http://finance.company.local | Block |
| Finance PC | http://finance.company.local | Allow |
| Finance PC | http://it.company.local | Block |

Run HTTPS tests only if HTTPS is enabled on the Packet Tracer servers.

## Verification commands
```cisco
show ip interface brief
show ipv6 interface brief
show access-lists
show ip interface
show port-security
show port-security address
```

## Evidence to add
- Screenshots of each allowed and blocked test (add them to a `screenshots` folder)
- Output of `show access-lists` after testing
