[SYS-350](https://github.com/DefiantCoder/Tech-Journals/wiki/SYS%E2%80%90350-Enterprise-Virtualization)

# ISO Setup Windows Server 19 & VMware

* First login into mgmt1 and ssh into your super server (super8 for me) and cd into your isos directory then
```
cd /vmfs/volumes/super8-datastore2/isos
```

* Next use a browser to reach `192.168.7.240/isos` (for evens like me .241 for odds)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/ea2b4659-bf9a-4087-91e9-1e3ec05cb185)

* From here copy the links to the two isos and use wget to install the isos on the datastore 2 iso directory

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/f2176e83-6813-4f9a-bab0-a660f3ef5d1a)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/bc85670d-cac8-4dc6-8e61-258c1c6bbca8)

## Deliverable 1

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/abaaee5a-588c-42b0-b417-60def171c78b)


# AD-350

* Begin your AD-350 server setup

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/96319367-b57f-450f-91f7-d0bc23aa4556)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/ad061563-cf98-4ab7-b8be-021e57f09905)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/a6ca2442-99e8-41ef-870e-2747da73eaac)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/1ac67fb6-7170-4bbe-8127-9f0188df58fa)

* Begin your windows setup with booting from the cd/rom to boot the windows server iso

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/0fa259f4-e773-486d-95c5-bb8e28268742)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/6c096e76-eaf7-42bc-ac86-e7e5c06e6289)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/a15af6ba-486b-452c-931c-173f3e1d4c9f)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/391269d0-e7cc-49ec-b5f0-e1c370fa685f)


* Once your VM has finished installing use `ctl + Shift + f3` to login without a password and begin your sysprep

* First go into powershell and use `sconfig` to begin your updates. 

* choose option `6` and install `ALL` updates until there are no more (this might take multiple times)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/29028977-6eec-4a58-9218-02b8e87ea133)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/9293046b-1800-411c-9c3c-5c2beb7295b6)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/9c364b9a-757e-45f7-8f30-43f78aa8426f)

* Next to sysprep the vm we will be running the scripts found at `https://raw.githubusercontent.com/gmcyber/480share/master/ssh-prep.ps1` to do some basic sysprep

* After that step we will navigate to AD-350 in the ESXi host and Actions > guest OS > Install VMware tools

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/31761ab6-e6b5-41bc-9a56-965023986efe)

* We can then navigate to VMware Tools in File explorer and launch `setup64` to install VMware Tools on AD-350 and restart your computer

* Once you restart you will power off AD-350 and then change the network adapter to 350-internal and cd/rom to host device before taking a base snapshot

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/76f84870-c2f8-4671-988d-e354230e9376)


* Now that the sysprep is done we can begin to setup AD-350

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/6611d8ca-0ce3-4bcb-85cf-372d73f18e1f)

###  ADDS Setup

```
Add-WindowsFeature AD-Domain-Services -IncludeManagementTools

Install-ADDSForest -DomainName adam.local -InstallDns
```

* DNS setup

```
Add-DnsServerPrimaryZone -NetworkID "10.0.17.0/24" -ReplicationScope "Domain"

Add-DNSServerResourceRecordA -CreatePtr -Name vcenter -IPv4Address 10.0.17.3 -ZoneName adam.local
```



















# Reflection