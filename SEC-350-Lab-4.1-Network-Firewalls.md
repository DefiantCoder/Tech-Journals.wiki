###  Before the lab    Check if these are successful

* rw01 can ping web01 via its static route, rw01 can browse to web01
* wks01 can browse web01
* wks01 can browse wazuh 
* web01 can ping wazuh


# fw01 config
```
set zone-policy zone WAN interface eth0
set zone-policy zone DMZ interface eth1
set zone-policy zone LAN interface eth2
commit save
```

### WAN and DMZ
```
set firewall name WAN-to-DMZ default-action drop
set firewall name DMZ-to-WAN default-action drop
set firewall name WAN-to-DMZ enable-default-log 
set firewall name DMZ-to-WAN enable-default-log
```

### Assigning Firewalls to Zones
```
set zone-policy zone WAN from DMZ firewall name DMZ-to-WAN 
set zone-policy zone DMZ from WAN firewall name WAN-to-DMZ 
commit
save
```

* on fw01 run the following
```
tail -f /var/log/messages | grep WAN
```

![image](https://user-images.githubusercontent.com/90061680/217018916-4cd79616-2e2a-47a8-9db4-a5e026f154c1.png)

![image](https://user-images.githubusercontent.com/90061680/217018832-fcf0adfd-843e-4382-a1b3-eb7b8868a2b8.png)

### WAN-to-DMZ rules
```
configure
set firewall name WAN-to-DMZ rule 10 action accept
set firewall name WAN-to-DMZ rule 10 destination address 172.16.50.3
set firewall name WAN-to-DMZ rule 10 destination port 80
set firewall name WAN-to-DMZ rule 10 protocol tcp
set firewall name WAN-to-DMZ rule 10 description "Allow HTTP from WAN to DMZ"
commit 
save
```

### DMZ-to-WAN firewall rule
```
configure
set firewall name DMZ-to-WAN rule 1 action accept
set firewall name DMZ-to-WAN rule 1 state established enable 
commit
save
```

* Zones
```
set zone-policy zone LAN from DMZ firewall name DMZ-to-LAN
set zone-policy zone DMZ from LAN firewall name LAN-to-DMZ
```








[fw-mgmt config Week 4](https://github.com/DefiantCoder/Tech-Journals/blob/main/fw-mgmt.txt)

[fw01 config Week 4](https://github.com/DefiantCoder/Tech-Journals/blob/main/fw01-config.txt)



































