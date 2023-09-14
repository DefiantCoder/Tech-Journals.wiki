[SEC-440](https://github.com/DefiantCoder/Tech-Journals/wiki/SEC%E2%80%90440-Systems-Security)

## Vyos 1 Config
```
configure 
set system login user vyos authentication plaintext-password [password]
set system login user [adam-adm]
set system login user [adam-adm] authentication plaintext-password [password]
set system host-name vyos1-adam

# Network 1 config
show interfaces
set interfaces ethernet eth0 description "WAN"
set interfaces ethernet eth0 address 10.0.17.19/24 
set interfaces ethernet eth1 description "LAN"
set interfaces ethernet eth1 address 10.0.5.2/24

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2
commit
save

# DNS setup
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding listen-address 10.0.5.1
set service dns forwarding system
```
## Vyos 2 Config

```
configure 
set system login user vyos authentication plaintext-password [password]
set system login user [adam-adm]
set system login user [adam-adm] authentication plaintext-password [password]
set system host-name vyos2-adam
commit 
save

# Network 2 config
show interfaces
set interfaces ethernet eth0 description "WAN"
set interfaces ethernet eth0 address 10.0.17.79/24 
set interfaces ethernet eth1 description "LAN"
set interfaces ethernet eth1 address 10.0.5.3/24

set protocols static route 0.0.0.0/0 next-hop 10.0.17.2
set system name-server 10.0.17.2

commit
save

# DNS setup
set service dns forwarding allow-from 10.0.5.0/24
set service dns forwarding listen-address 10.0.5.1
set service dns forwarding system
```

## Xubuntu-wan Config

```
sudo adduser adam-adm
sudo usermod -aG sudo adam-adm
sudo passwd champuser
```

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/ffbc0345-2efe-4299-a491-4e82f60ebda5)

### Xubuntu-wan network
![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/d2911ca1-14b1-4fb9-87e6-59d35326da40)


## Xubuntu-lan Config

```
sudo adduser adam-adm
sudo usermod -aG sudo adam-adm
sudo passwd champuser

```

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/bb52f4ee-87a7-44ad-bc93-56160af01086)

### Xubuntu-lan network
![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/3159ab79-c23b-4678-bd41-b6795a7c9013)


## Web01 Config
* Set this VM to your LAN network in vSphere

```
sudo adduser adam-adm
sudo passwd adam-adm
sudo usermod -aG wheel adam-adm

sudo passwd root
# begins network and hostname configuration 
nmtui
```

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/d0ed179a-7d04-4997-8a02-f92e6639d44d)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/df623ff8-2670-44ba-9b27-f3985553c094)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/12a57ee2-1e27-4b9d-b799-12cb38ab2b1b)

# Configure firewall to allow ssh & http

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/f5f07dbb-5966-4f2c-bbcb-a4248363dc68)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/19434fa2-fc74-442c-b649-047a2d6f22c0)


## Redundant WAN & LAN


### Project 1 Reflection