### [Home](https://github.com/DefiantCoder/Tech-Journals/wiki)
# SEC-350: Enterprise and Network Security Controls

![SEC-350_AL_Network drawio](https://user-images.githubusercontent.com/90061680/227809486-7d231f50-9d9d-4130-91d0-bc8230d48cb9.png)

| Machine | Network | IP |
| ---     |     --- |--- |
|  Edge01-Adam |  10.0.17.112 (eth0)  |  SEC-WAN  |
|   Edge01-Adam    |    172.16.50.2 (eth1)     |  ADAM-DMZ  |
|  Edge01-Adam    |    172.16.150.2 (eth2)     |  ADAM-LAN  |
| Traveler-Adam |     10.0.17.12     |  SEC-WAN  |
|   NGINX-Adam  |  172.16.50.3   |  ADAM-DMZ  |
| Jump-Adam    |   172.16.50.4  |  ADAM-DMZ  |
|   MGMT01-Adam  |  172.16.150.10   |    ADAM-LAN  |
|   WKS01-Adam  |  DHCP IP   |  ADAM-LAN    |
|  DHCP-Adam   |   172.16.50.5  |   ADAM-LAN   |
|   FW-MGMT  |  172.16.150.3 (eth0)   |   ADAM-LAN   |
|   FW-MGMT  |  172.16.200.2 (eth1)   |  ADAM-MGMT  |
|  Wazuh-Adam|  172.16.200.10   |  ADAM-MGMT   |
|   MGMT02-Adam  |  172.16.200.11   |  ADAM-MGMT   |


### Lab 1.1
[VyOS](https://github.com/DefiantCoder/Tech-Journals/wiki/VyOS)

[SYSLOG](https://github.com/DefiantCoder/Tech-Journals/wiki/SYSLOG)

### Lab 2.1
[Loggers & Time Settings](https://github.com/DefiantCoder/Tech-Journals/wiki/Loggers-&-Time-Settings)

### Lab 2.2
[SEC-335-Lab-2.2](https://github.com/DefiantCoder/Tech-Journals/wiki/SEC-335-Lab-2.2)

###  Lab 3.1
[SEC-350-Lab-3.1-Segmentation](https://github.com/DefiantCoder/Tech-Journals/wiki/SEC-350-Lab-3.1-Segmentation)

### Lab 4.1
[SEC-350-Lab-4.1-Network-Firewalls](https://github.com/DefiantCoder/Tech-Journals/wiki/SEC-350-Lab-4.1-Network-Firewalls)
### Lab 5.1
[Lab 5.1 Wazuh WAF](https://github.com/DefiantCoder/Tech-Journals/wiki/SEC-350-Lab-5.1-Wazuh-WAF)
### OSQuery
[OSQuery Project](https://github.com/DefiantCoder/Tech-Journals/wiki/SEC-350-OSQuery-Project)
### Lab 6.1
[Port-Forwarding-&-Jump-Boxes](https://github.com/DefiantCoder/Tech-Journals/wiki/SEC-350-Lab-6.1-Port-Forwarding-&-Jump-Boxes)

### Assessment Prep
[SEC-350-Assessment-Prep](https://github.com/DefiantCoder/Tech-Journals/wiki/SEC-350-Assessment-Prep)

### Lab 9.1
[Lab 9.1 RDP over SSH](https://github.com/DefiantCoder/Tech-Journals/wiki/SEC-350-Lab-9.1-----*-RDP-over-SSH-*)

[Project-2-VPN](https://github.com/DefiantCoder/Tech-Journals/wiki/SEC-350-Project-2-VPN)
###  Lab 10.1
 [Lab-10.1-Wazuh-Windows-Logging](https://github.com/DefiantCoder/Tech-Journals/wiki/SEC-350-Lab-10.1-Wazuh-Windows-Logging)

### [Project 3 Threat Hunting](https://github.com/DefiantCoder/Tech-Journals/wiki/SEC-350-Project-3-Threat-Hunting)







# Old Network

![SEC-350_AL_Network](https://user-images.githubusercontent.com/90061680/215383888-8a5d7501-efa9-4afb-be7d-7be0d61da52a.jpg)


edge01 / fw01:
 * WAN/24: 10.0.17.112
 * DMZ/29: 172.16.50.2
 * LAN/24: 172.16.150.2

nginx:
 * DMZ/29: 172.16.50.3

dhcp / log01:
 * DMZ/29: 172.16.50.5

jump:
 * DMZ/29: 172.16.50.4

traveler:
 * WAN/24: 10.0.17.12

wks01: 
 * LAN/24: 172.16.150.50

fw-mgmt:
 * LAN/24: 172.16.150.3
 * MGMT/28: 172.16.200.2

mgmt01(linux): User: adam-adm
 * LAN/24: 172.16.150.10

mgmt02(windows)
 * sec350.local: 172.16.200.11

wazuh (ubuntu)
 * MGMT: 172.16.200.10 /28

ca 
 * MGMT/28: 172.16.200.12