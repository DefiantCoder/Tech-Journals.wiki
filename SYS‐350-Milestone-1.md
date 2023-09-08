[SYS-350](https://github.com/DefiantCoder/Tech-Journals/wiki/SYS%E2%80%90350-Enterprise-Virtualization)

# ESXi Installation

* First plug in your usb drive into your server (super8 for me)
* then go to your ipmi address in a browser (192.168.7.92 for me)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/a66594df-015a-4b97-a7c2-abee0dd70109)

* From there login and navigate to Remote Control > iKMB/HTML and launch the console

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/76cda1a5-e88b-4b71-8d2b-2149b98dfd54)

from there power cycle and using the below virtual keyboard press f11 one the below shown screen

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/733cf7b9-a73c-4656-915d-6621e2c62ea7)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/7b7f334b-b963-459e-8c0e-2eecdc19396f)


* on the boot menu select your USB drive to boot your ESXi installer

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/24be9921-eb06-4af0-a728-750f6c39bd8e)

* When selecting your disk choose the smaller 476 GB drive

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/539802a9-e436-499f-8b74-71354c660c2e)

* Choose US Default & set your root password

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/7bbdb90c-224d-4968-bac2-acad4d30f2bb)
![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/7d578d53-d0ec-42b8-ac1a-df6b2dc73f2d)

* Confirm the install

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/9a2519c5-590f-4bdb-86f2-31ba006f2c25)

* Once that is done reboot your server

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/fd4f4a0c-4c8c-4711-88f1-6c6e657d56e8)

* After you have successfully rebooted press *f2* and log into root using the password you set earlier

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/f482001c-6dce-4788-8267-cfda27edff9f)

* Navigate to Configure Management Network > IPv4 Config

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/21ae84e4-a575-474c-b8fa-1f9d5d655cc2)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/355df682-badd-4b87-bd1b-f6a3443051ec)

* Set IPv4 to static add your ESXi ip address, subnet mask to /24 and the default gateway to the room ip of 192.168.7.250

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/2532d91f-f658-46a9-bfa0-ce0be65b19c3)

* Next configure the DNS and DNS Suffix

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/6d38b9e9-9e9c-46ee-8534-10755dfa1db6)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/b1daa00e-10fe-46b5-ba1e-43313bbd4912)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/2ca6e73f-032f-4630-8f9b-fb97fbf57c6c)

Once this is complete save and attempt to launch ESXI using the hostname.DNS Suffix  (super8.cyber.local)

## Deliverable 1 

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/860043dd-e816-439c-8c11-4e00cd926a46)

* the ip is different and it's all PAULS FAULT!!!!!!!!!

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/eae7fa2c-2f22-41bd-992a-3a99f322e2bc)



# Datastore Configuration

* To start off we will navigate to storage and rename the two datastores as shown below using our super number to specify that these are super8's datastores.

* Next we will add a directory in **datastore2** called `isos` which will contain the pfsense & xubuntu isos we will upload to the **isos** directory

## Deliverable 2

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/f6f8c841-da07-4a9b-af92-6e7d9223f7f1)

# VSwitch Creation

* By navigating to Networking > Virtual Switches > Add standard virtual switch you can create your own virtual switch

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/0fc176c7-8a52-4351-8f34-96f3a5b41c5b)

* Next navigate to Networking > Port groups > add port group and add the following:

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/84be009e-016e-4220-a6a5-f12217ce7c42)

## Deliverable 3

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/62d4a734-32b3-40bd-91bd-e5fa2c606136)

# pFsense Firewall & LAN Management workstation Creation

### pFsense VM Creation

* Next we will setup our pFsense Firewall by creating a new VM and configuring as shown:

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/131eedc9-01c6-45f1-9d29-bf2de16bc061)


![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/8aa6a4ed-89bb-40a8-b2ef-9f8978e4f435)


![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/b72704e8-5c40-4a74-be97-b24085630666)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/8c493219-f21b-4bbb-a329-3cecc4dd0bc2)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/2ac108ea-38af-4d86-aa53-f6d46cc2e63d)

* Once you have configured as shown select finish to create your vm

### Xubuntu Vm Creation

* We will now create a new Xubuntu VM as shown below: 

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/169090a5-528c-4cb7-85a6-3754857552c2)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/d345cd2d-fe89-4d1a-8a7b-0be94209204e)


![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/a7aab147-f8c2-4310-930d-0357c875c3c5)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/db427f15-907a-4130-b1e6-c6fff51d23f1)

### pfSense Configuration
* Power on your new VMs and open a console to begin configuration

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/13b8b26c-7292-4eb6-b9fb-c20772833e30)

* Begin installing pfSense as shown

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/b4473733-c17d-4404-b75a-d1442101b609)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/6310d60e-065b-4ef0-8b93-2c6edda036d7)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/f90ed259-8756-495f-8b92-7d9e8c5f8d96)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/9e0bcd37-56b4-4944-bf6f-3431fc3fa5bb)

* Before rebooting do the following

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/010f3852-1933-4e89-871a-61212ba00044)

* Edit settings of the 350-fwx and remove the ISO

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/663fd04d-4d25-440f-a486-a09972e09c34)

* Then take a snapshot named base by right clicking 350-fwx and choosing snapshots > take a snapshot


![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/5bee4ed4-1637-4c1b-814e-9bae52d3e679)

* a successful pfSense installation should look as follows

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/c53ecbd0-fc55-4cff-bd5b-c02d2fcf6e95)

* begin configuring your network interface

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/1989a795-084e-462d-ac63-512fd14fd05a)

* The end result should look as follows

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/5c98658a-8d56-4e20-80d7-56d1ef2d2f47)


### Xubuntu Configuration

* Begin the installation of xubuntu

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/d42e7c02-a5d8-48d6-9530-e0ee156deaac)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/ed01549f-cd5d-46e9-bb6a-8b6fd8040667)

* Create a username and password of your choosing and begin installation

* Once complete power off, remove the ISO from the cd rom and take a snapshot called base

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/90467b1d-5419-4873-8bab-a0da46e5aa1d)

* Power mgmt1 on and begin the network configuration


* Configure mgmt1's network as follows

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/ad8ebe17-5715-4b52-9f02-89a63e61ab18)

* Open a web browser and navigate to pfSense 10.0.17.2 where the final configurations will occur (login using the default pfsense password)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/6ca77060-1c3a-46db-bbc1-47da234e8704)

* Configure the setup wizard as shown

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/582bd77c-7a12-46e4-b44f-7c5c783b1071)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/97466567-ae39-498d-9115-bce694828415)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/6b92ce6a-999f-4a44-91cb-ff42c2e74cd1)

* set an admin password and finish the setup 

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/35468669-f18c-4d9c-9812-0d3c6106782f)

## Deliverable 4

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/16f65db0-d8b7-4aad-aa43-e814aeee0a31)


# Reflection
=================================
* I ran into an issue where the created root user could not log into ESXi which was due to an IP mess up that occurred for several people including myself

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/1cdb2801-9f89-4a3d-9749-1de89ab64023)

* There were random disconnections of mgmt1 to the network and I am not exactly sure why but if it continues I will consult my professors on the issue.



