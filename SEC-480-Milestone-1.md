# ESXi Setup
Using the ip address for your server (192.168.7.29 in my case) use the login: ADMIN and the PWD password on the server

![image](https://user-images.githubusercontent.com/90061680/213236891-48bac207-f565-4096-83e6-9ad5b567c18e.png)

From here go to Remote Control > IKVVM/HTML5 and launch the console

![image](https://user-images.githubusercontent.com/90061680/213238668-4d0801ea-269f-4061-b443-61d0df5eae13.png)

During the boot press F11 on the second SuperMicro screen to enter boot setup

![image](https://user-images.githubusercontent.com/90061680/213239101-2603f746-59af-4326-9c7c-1407b07dc603.png)

select the UEFI boot device 

![image](https://user-images.githubusercontent.com/90061680/213242276-ed5c5eb5-dcab-4fc3-8b0b-c275c5176c1d.png)

Once you reach the following screen select the first hard drive for the setup, you will have to confirm

![image](https://user-images.githubusercontent.com/90061680/213242680-04b3a41f-a44f-499f-9a62-84923a24c347.png)

select your preferred language

![image](https://user-images.githubusercontent.com/90061680/213242884-f7f15cfc-6c37-45b3-8726-79b969bdb9cd.png)

At this point you need to set your root password and make sure to record it for future use

![image](https://user-images.githubusercontent.com/90061680/213242955-67c45246-3682-4ef6-97c5-cc1ae356cfd2.png)

Make sure to confirm the install, once this is complete you will reboot the server

![image](https://user-images.githubusercontent.com/90061680/213243396-bf418645-9730-4fc0-b973-885d2b048fcb.png)

from here press F2 to customize your settings, you will need to login using root and your password

![image](https://user-images.githubusercontent.com/90061680/213243779-6281c579-17dc-459f-b8e1-b9d85b42ec45.png)

select network adapters and from there unselect the first option and select the second option that states connected, exit and save the config

![image](https://user-images.githubusercontent.com/90061680/213244017-6f73ff7a-b1f2-4de1-93be-e0ddfa2d81d2.png)
![image](https://user-images.githubusercontent.com/90061680/213244122-7b01c7d9-2be2-458a-abba-05aa9c95bdd4.png)

* At this point set your IP address to your number plus 10 (192.168.7.29) with a mask of /24 and a gateway of 192.168.7.250 set the name to 
  super19.cyber.local
* in DNS Configuration set the primary to 192.168.4.4 and the secondary to  192.168.4.5 and under Custom DNS suffixes set it to cyber.local

![image](https://user-images.githubusercontent.com/90061680/213244897-1ad92ad7-a415-462d-b07e-b83d2fb724af.png)

once that is saved go to your IP address and login using root and your password

![image](https://user-images.githubusercontent.com/90061680/213245783-9be9774e-8087-4bdb-9cc3-efc043e1c3b5.png)
![image](https://user-images.githubusercontent.com/90061680/213245806-01366be9-a35b-4328-b462-0c7baa9a9515.png)

From here you have successfully setup ESXi

![image](https://user-images.githubusercontent.com/90061680/213245875-de460b45-d720-4962-8b7d-ff65c6ceb7bd.png)

# ISOs & Networking

### ISOs
* First rename the data store to `datastore1-super1`
* In `Datastore browser` add a new directory called `isos` which will house the isos
* Next enable secure ssh from `Host > Services > Secure Shell (SSH)`

![image](https://user-images.githubusercontent.com/90061680/214599180-33c1a3a0-a39b-4851-a851-78f30a70be9c.png)

* test ping super19 and once that is successful you can ssh into your root@super19

![image](https://user-images.githubusercontent.com/90061680/214599847-9a881663-bd86-4de5-b47e-768e8bf7d2df.png)

Go to this site and copy the link address of the highlighted link. From here run
```
wget http://192.168.3.120:8000/vyos-1.4-rolling-202301111512-amd64.iso
```

repeat the process for the xubuntu iso and for the VCSA iso
```
# you need to be in the correct directory to install the isos
cd /vmfs/volumes/datastore1-super1/iso
wget http://192.168.3.120:8000/xubuntu-22.04.1-desktop-amd64.iso

wget http://192.168.3.120:8000/VMware-VCSA-all-8.0.0-20519528.iso
```

### Networking
From this point navigate to `Networking > Virtual Switches > Add standard switch` with the following settings

![image](https://user-images.githubusercontent.com/90061680/214601589-2329200d-bb91-47f0-b769-4161b78d6084.png)

Navigate to `Port groups > add port group` and configure as follows

![image](https://user-images.githubusercontent.com/90061680/214602376-5113efe7-ae28-4b79-890e-aaedda917b8f.png)

# 480 Firewall

Navigate to `datastore1-super1 > Datastore browser > isos`  to make sure the vyos iso is installed

![image](https://user-images.githubusercontent.com/90061680/214603103-56a3f3c9-049b-4655-b167-c65855d09003.png)

From here we will create a VM through `Virtual Machines > Create/ Register VM `

![image](https://user-images.githubusercontent.com/90061680/214603680-38c1cf1e-9311-461e-9a48-c7225050320a.png)

![image](https://user-images.githubusercontent.com/90061680/214603858-6a6e5f22-c221-4ca7-80c3-700e9b3b03d0.png)

add a network adapter and configure as shown

![image](https://user-images.githubusercontent.com/90061680/214604397-9866620c-6dc6-4ecc-bd8c-05709e3da24a.png)

![image](https://user-images.githubusercontent.com/90061680/214604837-c4c98c69-d151-4c28-9349-3b513b5c1b81.png)

navigate to `Virtual Machines > 480-fw` and power on the VM

![image](https://user-images.githubusercontent.com/90061680/214605732-3d643f62-dfe7-4873-a0b1-722806ba28a2.png)

Login through the default credentials and install the image

![image](https://user-images.githubusercontent.com/90061680/214606016-4ad8f9f7-1d29-49d2-ae00-ae8e66c5c7f6.png)

hit enter for each question unless stated otherwise

* add a password & hit enter for [sda]
* Now reboot and log it

run the following commands to format the iso for general use
```
configure
show interfaces

delete interfaces ethernet eth0 hw-id
delete interfaces ethernet eth1 hw-id
commit
save

show interfaces
```

set eth0

```
set interfaces ethernet eth0 address dhcp
set service ssh listen-address 0.0.0.0
commit
save

exit
poweroff
```

navigate to Virtual Machines > 480-fw > Edit settings and change the following
![image](https://user-images.githubusercontent.com/90061680/214608822-38934cfd-25cf-49c3-85ab-e98e6b6b4dd1.png)

right click on 480-fw and take a snapshot called `base`3

power on 480-fw and right-click to edit settings and change the following
![image](https://user-images.githubusercontent.com/90061680/214610127-853ae707-bd64-47dd-bc8a-1d85670a6fb0.png)

set your eth0 ip
```
delete interfaces ethernet eth0 address dhcp
#192.168.7.59
set interfaces etherneteth0 address <your ip>
commit
save
```
test ping the default gateway
```
ping 192.168.7.250
```

```
set protocols static route 0.0.0.0/0 next-hop 192.168.7.250
set interfaces ethernet eth0 description CYBERLAB

set interfaces ethernet eth1 description 480-WAN
set interfaces ethernet eth1 address 10.0.17.2/24
```
![image](https://user-images.githubusercontent.com/90061680/214614150-fca76ed1-2312-4df7-b73f-2ff531713b21.png)

### DNS Forwarding

![image](https://user-images.githubusercontent.com/90061680/214615411-9aa1b01e-1911-4037-9474-b7a04d82b479.png)

![image](https://user-images.githubusercontent.com/90061680/214616176-3ab66e9a-27b6-4fcd-bdb3-b54b949bfc23.png)

* At this point ping `google.com` to test for successful DNS resolution

![image](https://user-images.githubusercontent.com/90061680/214616424-f506aaac-9240-46bb-925b-adc42b998746.png)

# xubuntu

* Create the xubuntu vm Virtual Machines > Create VM

![image](https://user-images.githubusercontent.com/90061680/214617407-ac62c556-ba51-4e5e-8720-8a2df73e69a9.png)

![image](https://user-images.githubusercontent.com/90061680/214617966-46afd456-6f19-4531-9ed5-30a506b5fb24.png)

![image](https://user-images.githubusercontent.com/90061680/214618131-5cab2bad-b116-4eac-aa51-7665e3b542ad.png)

* Select the xubuntu iso 

![image](https://user-images.githubusercontent.com/90061680/214618364-1f362683-465c-4132-a368-54c6011c9afc.png)

* Do minimal setup for xubuntu

* after the setup run the following script found here to make your VM image more ready for generic use.

https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-desktop.sh

```
#!/bin/sh
#script to prepare ubuntu desktop vm for linked cloning
apt-get update
apt-get upgrade
#chrome remote desktop
wget https://dl.google.com/linux/direct/google-chrome-stable_current_amd64.deb
sudo apt install --assume-yes ./google-chrome-stable_current_amd64.deb

wget https://dl.google.com/linux/direct/chrome-remote-desktop_current_amd64.deb
sudo apt install --assume-yes ./chrome-remote-desktop_current_amd64.deb

#open ssh
apt-get install -y open-vm-tools-desktop openssh-server
cat /dev/null > /var/log/wtmp 
cat /dev/null > /var/log/lastlog 
rm -rf /tmp/*
rm -rf /var/tmp/*
rm -f /etc/ssh/ssh_host*
rm -f /etc/udev/rules.d/70-persistent-net.rules
cat <<EOL | sudo tee /etc/rc.local
#!/bin/sh -e
test -f /etc/ssh/ssh_host_dsa_key || dpkg-reconfigure openssh-server
exit 0
EOL
echo xubuntu > /etc/hostname
apt-get clean
chmod +x /etc/rc.local
systemctl stop apt-daily-upgrade.timer
systemctl disable apt-daily-upgrade.timer
systemctl stop apt-daily.timer
systemctl disable apt-daily.timer
sudo apt autoremove -y
#truncate the machine id to avoid duplicate dhcp
echo > /etc/machine-id
```

* Next remove the CD from the xubuntu vm and refresh the vm

![image](https://user-images.githubusercontent.com/90061680/216070008-249d8be7-9673-4857-9ca1-1ad022c98609.png)

* From here take a snapshot called xubuntu base and then change the network adapter to `480-WAN`

![image](https://user-images.githubusercontent.com/90061680/216070782-fce80eda-14f9-42d7-acbc-6876b5e22bea.png)

* Add a new sudo user called user then login as that account to delete champuser

```
sudo adduser user
sudo usermod -aG sudo user
```
```
sudo killall -u champuser
sudo userdel champuser
# or you can force delete with
sudo userdel -f username
```

* From here we will edit the IPv4 settings to enable internet connection and will be set as follows

![image](https://user-images.githubusercontent.com/90061680/216072866-a1bf03af-5630-4c34-9c12-4f00d91209d1.png)

* Finally we will test for the requirements of milestone 1
![image](https://user-images.githubusercontent.com/90061680/216074367-69c1939f-a6dc-42c7-9846-93c6d518a259.png)

![image](https://user-images.githubusercontent.com/90061680/216074413-11d30876-16c8-4c31-9a23-39ea2b56400c.png)



Reflection:
I ran into an issue with pinging super19 and this was due to the pathway not being set. After Devin reset it I was able to ping super19.cyber.local and finally super19
