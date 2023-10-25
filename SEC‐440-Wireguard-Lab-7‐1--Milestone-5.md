[440 Home](https://github.com/DefiantCoder/Tech-Journals/wiki/SEC%E2%80%90440-Systems-Security)

* Ubuntu Box: 52.206.35.254
* user: ubuntu
* ubuntu@52.206.35.254

* Create your Ubuntu instance and connect to it using xubuntu lan

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/9e470c59-18eb-412a-bba4-5bcf593f33e7)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/179b7454-0588-4586-96e6-2582e75ee078)

* Install wireguard
```
sudo apt-get update 
sudo apt-get install wireguard 
```
![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/23b93eac-286c-41bf-9e82-740a66c6b57b)


* To make our keys first navigate to `/etc/wireguard` as root and run the following on BOTH systems
```
wg genkey | sudo tee /etc/wireguard/private.key
sudo chmod go= /etc/wireguard/private.key
sudo cat /etc/wireguard/private.key | wg pubkey | sudo tee /etc/wireguard/pub.key
```


* Next you will run the following on the Ubuntu AWS
```
ip link add dev wg0 type wireguard
ip address add dev wg0 10.0.101.1/24
wg set wg0 private-key /etc/wireguard/private.key
wg set wg0 listen-port 51900
ip link set wg0 up
wg
```

* Next you will run the following on the xUbuntu LAN
```
ip link add dev wg0 type wireguard
ip address add dev wg0 10.0.101.2/24
wg set wg0 private-key /etc/wireguard/private.key
wg set wg0 listen-port 51900
ip link set wg0 up
wg
```


Finally we run the following to setup the endpoings

```
# On AWS
wg set wg0 peer <your_xubuntu_pub_key> allowed-ips 10.0.102.2/32 endpoint 10.0.5.6:51900


```


```
# On xUbuntu-lan
wg set wg0 peer <your_aws_pub_key> allowed-ips 10.0.101.1/32 endpoint 52.206.35.254:51900
```

* Now we will save our wirguard config using the following command on both systems

```
wg showconf wg0 | tee /etc/wireguard/wg0.conf
```

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/63678b3f-8cfb-4a71-bd08-06ce807bd290)


![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/69d5875a-7ab0-4a69-bb5c-d28c798fa4ce)


* Wireguard commands
```
#Start wireguard with
wg-quick up wg0

#Stop wireguard with 
wg-quick down wg0

#Show wireguard status with 
wg show

```

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/db72f9e7-9a47-4ce3-9b14-f1d75887ec3c)


![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/f9e18db6-933b-4294-91f8-78d8a28084cb)






### Proof 1

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/5710c798-60ce-4c5d-8774-ad8629c48b8c)


### Proof 2

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/9ac62a52-525b-4d17-9385-7c8846179ea1)

### Proof 3










