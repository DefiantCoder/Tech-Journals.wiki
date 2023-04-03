# fw-mgmt firewall rules
```
set firewall name LAN-to-MGMT rule 60 action accept
set firewall name LAN-to-MGMT rule 60 description “ADDS to MGMT02”
set firewall name LAN-to-MGMT rule 60 destination address 172.16.200.11
set firewall name LAN-to-MGMT rule 60 destination port 135,1024-65535,389,636,3268,3269,53,88,445
set firewall name LAN-to-MGMT rule 60 protocol tcp_udp

set firewall name MGMT-to-LAN rule 60 action accept
set firewall name MGMT-to-LAN rule 60  description “ADDS to wks1”
set firewall name MGMT-to-LAN rule 60 destination address 172.16.150.0/24
set firewall name MGMT-to-LAN rule 60 destination port 1024-65535, 53
set firewall name MGMT-to-LAN rule 60  protocol tcp_udp

```