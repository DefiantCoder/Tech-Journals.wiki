###  Before the lab    Check if these are successful

* rw01 can ping web01 via its static route, rw01 can browse to web01
* wks01 can browse web01
* wks01 can browse wazuh 
* web01 can ping wazuh


## fw01 config
```
set zone-policy zone WAN interface eth0
set zone-policy zone DMZ interface eth1
set zone-policy zone LAN interface eth2
commit save
```