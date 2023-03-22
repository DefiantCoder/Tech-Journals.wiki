# vCenter Licensing 

* First register an account with VMware IT Academy using your school email & request the vSphere 8.x Enterprise Plus and vCenter Server 8.x Standard licenses

* To apply your license navigate to licenses on the xubuntu-wan vSphere and add your two license codes 

![image](https://user-images.githubusercontent.com/90061680/223602592-ce739a8b-367d-4bd1-a28d-ef0b91778b00.png)

* Next to apply your new licenses navigate to the assets tab and assign the two new license to vcenter.yourname.local through Assign license and select your license

* Repeat this in hosts to assign the enterprise license

![image](https://user-images.githubusercontent.com/90061680/223603531-4ebf944b-79ee-44ff-a132-3185059211c6.png)


### VSCode Install
* On xubuntu-wan enter the powershell cli and run the following install

```
pwsh
sudo snap install code --classic
```

### Install git and create your repo



```
/home/user/Tech-Journals/480/480-utils
```

```
New-ModuleManifest -Path .\480-utils.psd1 -Author 'adam' -CompanyName 'Adam Cyber' -RootModule '480-utils.psm1' -Description 'vsphere automation module for 480-DevSecOps'

touch 480-utils.psm1

code .
```

![image](https://user-images.githubusercontent.com/90061680/226919536-08546768-6162-4985-8c57-e5dcabeb8260.png)


```
cd modules
$profile
code $profile
```

* add the following code

```
$env:PSModulePath = $env:PSModulePath + ":/home/user/Tech-Journals/480/modules"
```

```

```
















































