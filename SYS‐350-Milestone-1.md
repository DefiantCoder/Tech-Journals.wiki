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

* Next we will add a directory in **datastore2** called `isos` which will contain the pfsense & xubuntu isos we will upload to the **isos **directory

## Deliverable 2




# VSwitch Creation

# pFsense Firewall & LAN Management workstation Creation


# Reflection
=================================
* I ran into an issue where the created root user could not log into ESXi which was due to an IP mess up that occurred for several people including myself

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/1cdb2801-9f89-4a3d-9749-1de89ab64023)





