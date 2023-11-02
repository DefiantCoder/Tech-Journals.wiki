[440-home](https://github.com/DefiantCoder/Tech-Journals/wiki/SEC%E2%80%90440-Systems-Security)


# Windows Admin Center Setup

* By opening server manager on fs01 we see a popup for windows admin center, by clicking on the `get more info` we can download and install windows admin center and reach it as shown:

## Proof 1
![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/c5f3bbbf-93c9-4e16-84d4-bd03834322ad)

# Adding extensions

* to add our desired extensions we will navigate to `settings > Gateway > extensions` select active directory and install, repeat this for DNS


## Proof 2

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/8452c1ea-17a9-4370-8ca4-37705d6fc80f)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/0765bb5f-5bda-490f-9e2c-7213cc20c8d0)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/2a88a3ad-2330-4f10-8b7a-cfb6120b7975)


# Proof 3
* select ad01 and choose the powershell option on the left hand menu, from there input your password and you can now access ad01's powershell console
![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/01c45b0d-0f00-40b9-bd58-be5bddece2ea)


# Proof 4

* Using the following guides you can fix WinRM and RDP into wks1

----------- Important Note login as ADAM/adam-adm for success -------------------

https://server-essentials.com/support/windows-admin-center-connection-error-winrm-cannot-complete-the-operation

https://woshub.com/enable-winrm-management-gpo/


![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/e460846a-7200-4005-856d-d9308b5e4332)







