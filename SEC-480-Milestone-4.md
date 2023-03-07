# Acitve Directory LDAPs SSO Provider
 [ADCS Installation & Cert Authority](https://learn.microsoft.com/en-us/powershell/module/adcsdeployment/install-adcscertificationauthority?view=windowsserver2022-ps)

* First navigate to powershell on dc1 and input the following commands to get LDAPS running

```
Install-WindowsFeature Adcs-Cert-Authority -IncludeManagementTools
Install-AdcsCertificationAuthority -CAType EnterpriseRootCa -CryptoProviderName "RSA#Microsoft Software Key Storage Provider" -KeyLength 2048 -HashAlgorithmName SHA1
```
![image](https://user-images.githubusercontent.com/90061680/222180583-4a5e0f6a-1776-4ee6-a07c-030a09f2cf1e.png)


* Once that is done check to see that you have Listeners 

![image](https://user-images.githubusercontent.com/90061680/222180923-7d5444ef-adb0-4246-b907-b335048b9347.png)


* Following this Navigate to ADCS in the Server Manager where you will right click and navigate to your Certificate Authority to check for success

![image](https://user-images.githubusercontent.com/90061680/221679596-ab371584-e2e1-4fd7-ab1f-f6459465f261.png)

![image](https://user-images.githubusercontent.com/90061680/221679289-cf828e20-b376-4782-b8cc-b78e6b9bd668.png)

# vCenter AD Domain Join/ Integration

Navigate to the `Setting Bar > Administration > Configuration > Active Directory Domain > Join AD`

![image](https://user-images.githubusercontent.com/90061680/222164605-823d4cfe-f70d-472c-b693-f035fca9570f.png)

![image](https://user-images.githubusercontent.com/90061680/222164989-c82da3dc-020e-491a-82d2-c9f1e58a5e30.png)

![image](https://user-images.githubusercontent.com/90061680/222165683-53312337-4aba-49e3-850e-c8a847e71ff2.png)

* Input your dc1 domain admin & passwd and join

![image](https://user-images.githubusercontent.com/90061680/222169413-d2b28433-0789-424c-babc-b08dfcebc4c2.png)

![image](https://user-images.githubusercontent.com/90061680/222169042-4251b758-be21-48ea-9f61-b449010db353.png)

### Reboot vCenter

* To reboot vCenter navigate to `Settings > System Configuration (under Deployment)` select your vcenter node and select reboot

![image](https://user-images.githubusercontent.com/90061680/222170650-50047906-834e-4be8-8ab3-4d42b7ebfb21.png)

* A successful reboot should look like the image below

![image](https://user-images.githubusercontent.com/90061680/222173427-e62cf322-9a80-4aaa-9d3e-f7cadf1fdda2.png)


* Navigate to server manager on dc1 then go to `AD DS > (right click)  Active Directory Users and Computers > (right click) adam.local > new > Organizational Unit` & name the OU 480
![image](https://user-images.githubusercontent.com/90061680/221740700-8b5bdb4d-785e-4fee-84d6-dbc03c5db72f.png)

* Make two more nested OU's as shown below inside 480

![image](https://user-images.githubusercontent.com/90061680/222172809-d18aedd3-1bef-4f42-86d9-1d06b1e6b4c8.png)

* In your `ServiceAccounts `OU create a new user called `vcenterldap`
  * Add a description as shown below for your new `vcenterldap `user

![image](https://user-images.githubusercontent.com/90061680/222174683-9da6e608-d7a8-463c-af9f-e9b8f3fb873c.png)

![image](https://user-images.githubusercontent.com/90061680/222175547-8bf2a8fe-2677-46be-be9e-33f2f654c8a2.png)

```
openssl s_client -connect dc1-adam:636 -showcerts
```
![image](https://user-images.githubusercontent.com/90061680/222933633-9238efba-705c-4a7c-ba57-51ab42d9b43d.png)

* Copy the certificate and past it into a file called cert.pem

* The final result in `dc1 > Certificate Authority` should look as shown

![image](https://user-images.githubusercontent.com/90061680/222192014-4be0b52b-9808-48a7-833f-fcbc2a0f56ab.png)

## Moving Users to new OU

* select your domain admin and choose the move option to nest the user in `480 > Accounts`

![image](https://user-images.githubusercontent.com/90061680/222933667-7f46e213-2079-4970-b0e1-527327bb16f7.png)

* Once that is complete add a new group into the 480 > Accounts OU called vcenter-admins and add your domain admin to this group
  * Make sure to add your Domain Admin to this group which can be done through the users properties or the groups properties

![image](https://user-images.githubusercontent.com/90061680/222933697-b172ab05-b121-4492-bec2-6763997aa11c.png)

## Secondary SSO provider Configuration

Navigate to `Settings > Administration > Configuration` and  `Add` and input as shown

![image](https://user-images.githubusercontent.com/90061680/222942403-79849c2a-aafc-4ca4-9879-994b185b4f73.png)

* Next navigate to `Users & Groups > Groups > Admins`  and add members and configure the user as follows

![image](https://user-images.githubusercontent.com/90061680/222942455-3a183a8c-e2bc-486c-88ae-d63d0115d865.png)

* Log out of vSphere and then login as your **Domain User**

![image](https://user-images.githubusercontent.com/90061680/222942554-82a37ddd-8bc3-4c79-8df9-43e0cb268e1d.png)


# Milestone 4.2: Powershell, PowerCLI and Our First Clone

## Xubuntu dependencies for powercli and ansible

### Ansible

```
sudo apt install sshpass python3-paramiko git
sudo apt-add-repository ppa:ansible/ansible
sudo apt update
sudo apt install ansible
ansible --version

cat >> ~/.ansible.cfg << EOF                                                               
[defaults]
host_key_checking = false
EOF
```

### PowerCLI & Powershell Install

```
sudo snap install powershell --classic
pwsh
Write-Host $PSVersionTable
```
![image](https://user-images.githubusercontent.com/90061680/222939146-311dbe4b-f923-471e-a808-ddc4fa506c6f.png)


```
Install-Module VMware.PowerCLI -Scope CurrentUser
Get-Module VMware.PowerCLI -ListAvailable
Set-PowerCLIConfiguration -InvalidCertificateAction Ignore
Set-PowerCLIConfiguration -Scope User -ParticipateInCEIP $false
```

* Test Connectivity With either method
```
Connect-VIServer -Server 192.168.7.29
Get-VM
```
```
$vcenter="vcenter.adam.local"
Connect-VIServer -Server $vcenter
```

![image](https://user-images.githubusercontent.com/90061680/222939321-9bd8830c-787d-404c-be51-02fbdee61cd1.png)

![image](https://user-images.githubusercontent.com/90061680/222992485-4eab4e5f-2939-45b6-86e3-4198aa2dc5e9.png)


```
Get-VM
$vm = Get-VM -Name dc1
$vm
```
![image](https://user-images.githubusercontent.com/90061680/222992580-c1bd6359-5dd2-4c5a-b290-4b72d3767d2e.png)

### Make a Base Snapshot from VM using CLI & make Standalone VM

```
$snapshot = Get-Snapshot -VM $vm -Name "Base"
Get-VMHost
$vmhost = Get-VMHost -Name "192.168.7.29"
$vmhost
Get-DataStore
$ds = Get-DataStore -Name "datastore1-super1"
$ds
```
![image](https://user-images.githubusercontent.com/90061680/222992881-40ad6732-3f0a-4822-9aa0-8b747eb4a3be.png)

* Creates Linked Clone

```
$linkedClone = "{0}.linked" -f $vm.name
$linkedClone
$linkedVM = New-VM -LinkedClone -Name $linkedClone -VM $vm -ReferenceSnapshot $snapshot -VMHost $vmhost -Datastore $ds
```
![image](https://user-images.githubusercontent.com/90061680/222994096-e7c9651f-5696-43e3-b43f-c7248b7a8952.png)

* Creates New Independent vm from the Linked Clone

```
$newvm = New-VM -Name "server.2019.gui.base" -VM $linkedVM -VMHost $vmhost -Datastore $ds
$newvm
$newvm | New-Snapshot -Name "Base"
```
![image](https://user-images.githubusercontent.com/90061680/222994440-5bc4671d-9f7f-4ec8-983e-4ecee258eecf.png)

```
Get-VM
$linkedvm | Remove-VM
Get-VM
```

![image](https://user-images.githubusercontent.com/90061680/222994488-ef2b8950-8561-42d0-bfe4-71aef0f80fb2.png)

[cloner.ps1](https://github.com/DefiantCoder/Tech-Journals/blob/main/480/cloner.ps1)

* Cloner.ps1 in action
![image](https://user-images.githubusercontent.com/90061680/222999719-6289ae72-ccb5-4177-8d61-b6b9a94a08eb.png)

# Milestone 4.3 Ubuntu Server Base VN & Linked Clone

* In vSphere

* In your 480-Devops create two VM & Template Folders `PROD `& `BASEVM`
![image](https://user-images.githubusercontent.com/90061680/223001980-17e849d5-85a9-4e60-8aed-9e8684e6eec3.png)

* Organize your VM's as shown

![image](https://user-images.githubusercontent.com/90061680/223002262-a36db291-29fd-4ca3-8c80-546c973353d2.png)


## Create Ubuntu Server

https://greenmountaincyber.com/docs/topics/vmware/base-vms/ubuntu-server/

### Download ISO

![image](https://user-images.githubusercontent.com/90061680/223013310-70fd6a66-bddb-419f-8a29-b54ed21ab844.png)

### Create Xubuntu base
* virtual machines > Create VM 
  * Configure as shown 

![image](https://user-images.githubusercontent.com/90061680/223014063-6a3ecd6f-fdfb-4c08-80ab-1f590edabb9e.png)

![image](https://user-images.githubusercontent.com/90061680/223014475-0868de15-b3e5-49b1-a818-9b4edbb54256.png)

![image](https://user-images.githubusercontent.com/90061680/223014511-17c6e1dc-729f-41ac-9759-44d99fff8e2f.png)


* Power on your xubuntu server and launch it
  * Choose defaults for setup 

* Creat a rangeuser

![image](https://user-images.githubusercontent.com/90061680/223015302-c820046a-744a-44cf-96c2-9705186594d0.png)

* install OpenSSH

![image](https://user-images.githubusercontent.com/90061680/223015407-a9e2e08d-1430-4b30-aae5-0d24cdfd1934.png)

![image](https://user-images.githubusercontent.com/90061680/223015500-ff0199b6-b504-42d9-a7b4-17912fc8790a.png)

* Reboot once install is complete

![image](https://user-images.githubusercontent.com/90061680/223015567-9533eb03-a2f2-44b6-b0e7-0c61b77e219a.png)

* Once you are in make sure to disable IPv6 using the following
```
sudo sysctl -w net.ipv6.conf.all.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.default.disable_ipv6=1
sudo sysctl -w net.ipv6.conf.lo.disable_ipv6=1
```

![image](https://user-images.githubusercontent.com/90061680/223300862-a5dfc759-0743-4470-b499-5ccae9004c7e.png)


* Next Run the following script 
```
sudo -i
wget https://raw.githubusercontent.com/gmcyber/RangeControl/main/src/scripts/base-vms/ubuntu-server.sh

chmod +x ./ubuntu-server.sh
sudo ./ubuntu-server.sh
```
* Restart your host and remove the iso from the cd port, Take a snapshot, and move the vm to the base folder

* On xubuntu-wan

```
pwsh
$vcenter="vcenter.adam.local"
Connect-VIServer -server $vcenter
Get-VM
```
use * ./cloner.ps1 to create awx from your xubuntu-base


![image](https://user-images.githubusercontent.com/90061680/223302886-2fa68357-530e-4c33-a50b-1b4cd0935486.png)

* Set awx to 480-WAN
```
Get-NetworkAdapter awx
```

![image](https://user-images.githubusercontent.com/90061680/223303706-24d699bf-476e-481e-adf6-e124b06dbbd6.png)











# Reflection:

I ran into a huge difficulty trying to add the second SSO which I now know to be due to a misnamed cert file .perm instead of .pem which caused hours of struggle for a very simple issue. Shout out to Reed Simon for helping me realize the issue. This lab took me 10+ hours and was frustrating for me but we did learn some very cool things especially on cloning vms.


