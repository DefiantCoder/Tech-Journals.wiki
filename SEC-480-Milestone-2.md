# SysPrep

* First we will download the iso onto the server by ssh ing into your server
```
ssh root@super19

cd /vmfs/volumes/datastore1-super1/iso
wget http://192.168.3.120:8000/SW_DVD9_Win_Server_STD_CORE_2019_1909.4_64Bit_English_DC_STD_MLF_X22-29333.ISO
```
* You should see the iso here

![image](https://user-images.githubusercontent.com/90061680/216083460-9f925dfd-de60-41d7-8358-038b93e2be5a.png)

* Using the iso we will create a new image and configure as follows

![image](https://user-images.githubusercontent.com/90061680/216083970-a94b9e1a-fe7f-4b82-ba1e-85c99f07ec8c.png)


![image](https://user-images.githubusercontent.com/90061680/216084337-e1fbb7e7-ac05-4255-8518-590687caba20.png)

![image](https://user-images.githubusercontent.com/90061680/216084560-5221ae37-e58a-4032-a241-a7de0574e766.png)

![image](https://user-images.githubusercontent.com/90061680/216084647-e6e96be6-630f-45d1-b47d-07c48bd0af26.png)

* When you boot up make sure to press `any key` to launch from cd

* make sure to choose the following during setup

![image](https://user-images.githubusercontent.com/90061680/216085179-1ebeb694-6074-45c0-b062-a8326cd331a0.png)


![image](https://user-images.githubusercontent.com/90061680/216085802-e18af5aa-0985-431e-8de1-227441847932.png)

* once setup is finished use the command `Ctl + Shift + F3` to enter Audit mode

* From powershell enter `sconfig`
  * Press 5 to edit updates and choose `M` for manual
  * Press 9 to edit date & time and change timzone to ETC -5
  * Press 6 and Apply all updates
     * you many need to run this multiple times

* Next on dc1 you will install vmware tools and run setup

![image](https://user-images.githubusercontent.com/90061680/216100859-2310f37f-8f61-447d-be1c-4c4363488ce8.png)

![image](https://user-images.githubusercontent.com/90061680/216101207-e207b6d4-fef2-4020-9786-12230bd8d8ed.png)

*After that setup is complete we will install Open ssh through the following

[https://tinyurl.com/480sysprep](https://tinyurl.com/480sysprep)

```
wget https://tinyurl.com/480sysprep -OutFile windows-prep.ps1
notepad .\windows-prep.ps1
```

* You will need to uncomment and comment as shown below

```
Add-WindowsCapability -Online -Name OpenSSH.Server~~~~0.0.1.0
Start-Service sshd
# a good time to complete via remote ssh
Set-Service -Name sshd -StartupType 'Automatic'
Set-ItemProperty "HKLM:\Software\Microsoft\Powershell\1\ShellIds" -Name ConsolePrompting -Value $true
New-ItemProperty -Path HKLM:\SOFTWARE\OpenSSH -Name DefaultShell -Value "C:\Windows\System32\WindowsPowerShell\v1.0\powershell.exe" -PropertyType String -Force
Write-Host "Create a deployer user: Enter Password"
$pw = Read-Host -AsSecureString
New-LocalUser -Name deployer -Password $pw -AccountNeverExpires -PasswordNeverExpires:$true
Add-LocalGroupMember -Group Administrators -Member deployer
Write-Host "Pull down unattend.xml and then sysprep the box"
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/windows/unattend.xml -Outfile C:\Unattend.xml
C:\Windows\System32\Sysprep\sysprep.exe /oobe /generalize /unattend:C:\unattend.xml
#Write-Host "Set Power to High Performance"
#powercfg -setactive 8c5e7fda-e8bf-4a96-9a85-a6e23a8c635c
```
* Save the file and then run the following commands

```
Unblock-File .\windows-prep.ps1
Set-ExecutionPolicy RemoteSigned
.\windows-prep.ps1
```

# DC1 Configuration

![image](https://user-images.githubusercontent.com/90061680/217560299-b401f129-0b32-4d2e-a04b-3432b47f34ea.png)

![image](https://user-images.githubusercontent.com/90061680/221381961-8c9b9c50-393d-4db4-989a-a53006239c0f.png)


## ADDS Setup

* Using a Powershell instance run as Administrator execute the following lines 
```
Install-WindowsFeature AD-Domain-Services -IncludeManagementTools
```

![image](https://user-images.githubusercontent.com/90061680/221382216-fc26c33a-2f31-41c9-a427-cb20ef85fd7d.png)

```
Install-ADDSForest -DomainName adam.local -InstallDNS
```
![image](https://user-images.githubusercontent.com/90061680/221383181-f2f32ff1-58c3-46ca-88c6-c990445a11a5.png)

```
New-ADUser -Name adam-adm -AccountPassword(Read-Host -AsSecureString "InputPassword") | Enable-ADAccount
Add-ADGroupMember -Identity "Domain Admins" -Members adam-adm.lamb.local
```

![image](https://user-images.githubusercontent.com/90061680/221383166-b1bac2d3-d9e3-49be-a4ae-94ac05f96a57.png)

### Reverse Zone & PTR creation

```
Add-DnsServerPrimaryZone -NetworkId 10.0.17.0/24 -ReplicationScope Domain

Add-DnsServerResourceRecordA -Name vcenter01 -IPv4Address 10.0.17.3 -ZoneName adam.local 
Add-DNSServerResourceRecordPTR -ZoneName 17.0.10.in-addr.arpa -Name vcenter01 -PTRDomainName vcenter01.cyber.local

Add-DnsServerResourceRecordA -Name 480-fw -IPv4Address 10.0.17.2 -ZoneName adam.local 
Add-DNSServerResourceRecordPTR -ZoneName 17.0.10.in-addr.arpa -Name 480-fw -PTRDomainName 480-fw.cyber.local

Add-DnsServerResourceRecordA -Name xubuntu-wan -IPv4Address 10.0.17.100 -ZoneName adam.local 
Add-DNSServerResourceRecordPTR -ZoneName 17.0.10.in-addr.arpa -Name xubuntu-wan -PTRDomainName xubuntu-wan.cyber.local

Add-DNSServerResourceRecordPTR -ZoneName 17.0.10.in-addr.arpa -Name dc1 -PTRDomainName dc1.cyber.local
```
![image](https://user-images.githubusercontent.com/90061680/221384823-50bce9b3-1a59-42f2-9eed-13a768111ecf.png)

![image](https://user-images.githubusercontent.com/90061680/221384771-d5c2db05-e761-4d92-8ef4-e01b8aa199b4.png)

```
Add-DnsServerForwarder -IPAddress 8.8.8.8 -PassThru
Test-DnsServer -IPAddress 10.0.17.4 -ZoneName "adam.local"
```

![image](https://user-images.githubusercontent.com/90061680/221384901-668da1b1-abd2-4ecd-a341-cb87e8b769db.png)


### Enable RDP via Powershell

```
Set-ItemProperty -Path 'HKLM:\System\CurrentControlSet\Control\Terminal Server'-name "fDenyTSConnections" -Value 0
Enable-NetFirewallRule -DisplayGroup "Remote Desktop"
```

## DHCP Installation and Setup

* Switch to your 

```
Install-WindowsFeature DHCP -IncludeManagementTools
netsh dhcp add securitygroups
Restart-Service dhcpserver
Add-DHCPServerv4Scope -Name “Scope” -StartRange 10.0.17.101 -EndRange 10.0.17.150 -SubnetMask 255.255.255.0 -State Active
Set-DHCPServerv4OptionValue -ScopeID 10.0.17.0 -DnsDomain adam.local -DnsServer 10.0.17.4 -Router 10.0.17.2
Add-DhcpServerInDC -DnsName adam.local -IPAddress 10.0.17.4

Restart-Service dhcpserver

Get-DhcpServerv4Scope
Get-DhcpServerInDC
```

![image](https://user-images.githubusercontent.com/90061680/221385308-3b52a1cb-ed08-4561-86e1-8deca8998d2a.png)





### Demo Commands
```
# On xubuntu-wan
ip a
nslookup adam.local
ping -c 1 480-fw
nslookup 10.0.17.3
nslookup dc1-adam

```
* dc1
```
# on dc1
ssh adam-adm.lamb.local@10.0.17.4
whoami
Get-DnsServerResourceRecord -ZoneName adam.local -RRType A | Format-Table
Get-DnsServerResourceRecord -ZoneName 17.0.10.in-addr.arpa -RRType PTR | Format-Table
Get-DhcpServerv4Scope
```


[Proof](https://drive.google.com/file/d/1uD6ahrx_aJKvMMDj09I8iHtp8StFsYh0/view?usp=share_link)










































