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
* unfortunately I was unable to get a successful result from this output so after trying several different methods I relented and decided to use the GUI to install my certificate.

![image](https://user-images.githubusercontent.com/90061680/222187283-757ac9f8-8685-4d9d-aeca-91f2d57b36e1.png)

## Redoing AD CS
### Step 1 Removing current Creds

* Navigate to remove Roles & Features From the Manage bar and select `Active Directory Certificate Services` and select remove

![image](https://user-images.githubusercontent.com/90061680/222188945-6c2abdda-3e4b-4ee1-8f83-e8bc9758aff0.png)


### Step 2 GUI AD CS installation

* To re-add the AD CS go through `Manage > Add Roles & features < Active Directory Certificate Services`

![image](https://user-images.githubusercontent.com/90061680/222189791-8fdec135-aec0-4c36-8e1b-dc4d517204f1.png)

* Once the installation is finished you can configure your AD CS

### AD CS GUI configuration

* Set the CA settings as shown

![image](https://user-images.githubusercontent.com/90061680/222191208-c9f1dafc-1220-42e8-a6ff-62060dee533a.png)

![image](https://user-images.githubusercontent.com/90061680/222191305-5d8ff35f-d592-44c7-915a-4a867be3a74c.png)

![image](https://user-images.githubusercontent.com/90061680/222191351-7d78e0fd-59e4-4f4d-9a3b-ff33bd904382.png)

![image](https://user-images.githubusercontent.com/90061680/222191395-cafdf2fc-ba4b-425f-a3d6-0e6f0acebecf.png)

![image](https://user-images.githubusercontent.com/90061680/222191453-fc1f253d-8b24-4d95-a39b-d8d311a00dd0.png)

![image](https://user-images.githubusercontent.com/90061680/222191632-6cac0c42-4eed-4602-b91f-ef247ceeca6e.png)

![image](https://user-images.githubusercontent.com/90061680/222191705-db31bdc8-fc11-4bfd-8803-94346b7e8bb7.png)

![image](https://user-images.githubusercontent.com/90061680/222191773-e620666a-8e01-48c5-b125-a831a1707f7a.png)

* The final result in `dc1 > Certificate Authority` should look as shown

![image](https://user-images.githubusercontent.com/90061680/222192014-4be0b52b-9808-48a7-833f-fcbc2a0f56ab.png)


































