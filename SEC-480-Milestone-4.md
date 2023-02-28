# Acitve Directory LDAPs SSO Provider
[ADCS installation](https://learn.microsoft.com/en-us/powershell/module/adcsdeployment/install-adcscertificationauthority?view=windowsserver2022-ps)
  & [Credentials](https://learn.microsoft.com/en-us/powershell/module/microsoft.powershell.security/get-credential?view=powershell-7.3)

* First navigate to powershell on dc1 and input the following commands to get LDAPS running

```
Add-WindowsFeature Adcs-Cert-Authority -IncludeManagementTools
$c = Get-Credential
Install-AdcsCertificationAuthority -CAType EnterpriseRootCa -Credential $c -CryptoProviderName "ECDSA_P256#Microsoft Software Key Storage Provider" -KeyLength 256 -HashAlgorithmName SHA256
y
```
![image](https://user-images.githubusercontent.com/90061680/221672730-3f8459ee-728a-4e08-af57-c83729dd89fb.png)

![image](https://user-images.githubusercontent.com/90061680/221676191-a9bb7be2-cfc7-4248-a07a-5888c091315b.png)

* Once that is done check to see that you have Listeners 

![image](https://user-images.githubusercontent.com/90061680/221678931-21c0a986-68c9-4ec2-b443-15d35e5d5705.png)

* Following this Navigate to ADCS in the Server Manager where you will right click and navigate to your Certificate Authority 

![image](https://user-images.githubusercontent.com/90061680/221679596-ab371584-e2e1-4fd7-ab1f-f6459465f261.png)

![image](https://user-images.githubusercontent.com/90061680/221679289-cf828e20-b376-4782-b8cc-b78e6b9bd668.png)



* Navigate to server manager on dc1 then go to `AD DS > (right click)  Active Directory Users and Computers > (right click) adam.local > new > Organizational Unit` & name the OU 480
![image](https://user-images.githubusercontent.com/90061680/221740700-8b5bdb4d-785e-4fee-84d6-dbc03c5db72f.png)


