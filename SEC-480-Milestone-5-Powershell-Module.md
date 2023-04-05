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

![image](https://user-images.githubusercontent.com/90061680/230090883-d1f884e1-0982-4bc7-babd-1c6fbc1b9831.png)

* Add the following to 480-utils.psm1
```
function 480Connect([string] $server){
    $conn = $global:DefaultVIServer
    #are we already connected
    if ($conn){
        $msg = 'Already Connected to: {0}' -f $conn

        Write-Host -ForegroundColor Green $msg
    }
    else{
        $conn = Connect-VIServer -Server $server
        #if this fails, let Connect-VIServer handle the encryption
    }
}
```
* Run the following to check for success

```
Import-Module '480-utils' -Force
480Connect -server 'vcenter.adam.local'

480Connect -server 'vcenter.adam.local'
480Banner
```

![image](https://user-images.githubusercontent.com/90061680/230092419-e9c993a8-74a6-49a9-87af-f9950ec962cf.png)

* Make the following files

```
touch 480driver.ps1
touch 480.json
```

* In 480driver.ps1 input the following

```
Import-Module '480-utils' -Force
#Call the banner function
480Banner
```












































