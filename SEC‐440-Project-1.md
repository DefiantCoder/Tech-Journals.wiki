[SEC-440](https://github.com/DefiantCoder/Tech-Journals/wiki/SEC%E2%80%90440-Systems-Security)

## Vyos 1 Config
```
configure 
set system login user vyos authentication plaintext-password [password]
set system login user [adam-adm]
set system login user [adam-adm] authentication plaintext-password [password]
set system host-name vyos1-adam

# adding addresses
show interfaces
set interfaces ethernet eth0 description "WAN"
set interfaces ethernet eth0 address 10.0.17.19/24 
set interfaces ethernet eth1 description "LAN"
set interfaces ethernet eth1 address 10.0.5.2/24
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
```

## Xubuntu-wan Config

```
sudo adduser adam-adm
sudo usermod -aG sudo adam-adm
sudo passwd champuser
```
### Xubuntu-wan network
![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/d2911ca1-14b1-4fb9-87e6-59d35326da40)


## Xubuntu-lan Config

```
sudo adduser adam-adm
sudo usermod -aG sudo adam-adm
sudo passwd champuser

```
### Xubuntu-lan network
![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/3159ab79-c23b-4678-bd41-b6795a7c9013)


## Web01 Config
* Set this VM to your LAN network in vSphere

```
sudo adduser adam-adm
sudo passwd adam-adm
sudo usermod -aG wheel adam-adm

```

## Redundant WAN & LAN


### Project 1 Reflection