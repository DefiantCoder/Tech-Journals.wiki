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
* In the 480.json file add the following

```
{
    "vcenter_server" : "vcenter.adam.local"
}
```

* Next in the 480-utils.psm1 add the new function bellow the existing code

```
function Get-480Config([string] $config_path){
    Write-Host "Reading " $config_path
    $conf = $null
    if (Test-Path $config_path){
        $conf = (Get-Content -Raw -Path $config_path | ConvertFrom-Json)
        $msg = "Using configuration at {0}" -f $config_path
        Write-Host -ForegroundColor Green $msg
    }
    else{
        Write-Host -ForegroundColor "Yellow" "No Configurtion"
    }
    return $conf
}
```

* Execute the following to check for success

```
Import-Module '480-utils' -Force
$conf=Get-480Config -config_path "./480.json
$conf
```

* Add the following to the 480driver.ps1 file and execute as shown below
```
$conf = Get-480Config -config_path "/home/user/Tech-Journals/480/480.json"
480Connect -server $conf.vcenter_server
```
![image](https://user-images.githubusercontent.com/90061680/230119718-a80b98aa-b15b-4d7d-b818-a1273000fecc.png)


* Under the existing 480-utils.psm1 script add the following
```
function Select-VM([string] $folder){
    $selected_vm=$null
    try{
        $vms = Get-VM -Location $folder
        $index =1
        foreach($vm in $vms){
            Write-Host [$index] $vm.name
            $index+=1
        }
        $pick_index = Read-Host "Which index number [x] do you wish to pick?"
        #480-TODO need to deal with an invalid index (consider making this check a function)
        $selected_vm = $vms[$pick_index -1]
        Write-Host "You picked " $selected_vm.name
        #note this is a full on vm object that we can interact with
        return $selected_vm
    }

    catch{
        Write-Host "Invalid Folder: $folder" -ForegroundColor "Red"
    }
}
```

* Run the following to check for success the output should look similar to the example below
``
Import-Module '480-utils' -Force
select-vm -folder "BASEVM"
``
![image](https://user-images.githubusercontent.com/90061680/230120458-08c4b19e-8329-43fa-a8bf-56a9834fc8b0.png)


* add this line to the 480.json file

```
"vm_folder: "BASEVM"
```
* add to the 480driver.ps1 file
```
Write-Host "Selecting your VM"
Select-VM -folder "BASEVM"
```

* json file should look as shown
```
{
    "vcenter_server" : "vcenter.adam.local",
    "vm_folder" : "BASEVM",
    "esxi_host" : "192.168.7.29",
    "default_network" : "480-WAN",
    "default_datastore" : "datstore1-super1",
    "snapshot" : "Base"

}
```


























