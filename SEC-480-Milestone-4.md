# Acitve Directory LDAPs SSO Provider
 [ADCS Installation & Cert Authority](https://learn.microsoft.com/en-us/powershell/module/adcsdeployment/install-adcscertificationauthority?view=windowsserver2022-ps)

* First navigate to powershell on dc1 and input the following commands to get LDAPS running

```
Install-WindowsFeature Adcs-Cert-Authority -IncludeManagementTools
Install-AdcsCertificationAuthority -CAType EnterpriseRootCa -CryptoProviderName "RSA#Microsoft Software Key Storage Provider" -KeyLength 2048 -HashAlgorithmName SHA1
```
![image](https://user-images.githubusercontent.com/90061680/221672730-3f8459ee-728a-4e08-af57-c83729dd89fb.png)

![image](https://user-images.githubusercontent.com/90061680/221676191-a9bb7be2-cfc7-4248-a07a-5888c091315b.png)

* Once that is done check to see that you have Listeners 

![image](https://user-images.githubusercontent.com/90061680/221678931-21c0a986-68c9-4ec2-b443-15d35e5d5705.png)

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











































