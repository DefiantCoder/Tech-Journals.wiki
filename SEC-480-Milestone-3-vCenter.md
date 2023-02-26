# vCenter Installation & Setup

## Install vCenter
* using the previously downloaded iso install vCenter

![image](https://user-images.githubusercontent.com/90061680/221387263-6b7546a4-bf73-44f5-ab97-94a094437cc0.png)

![image](https://user-images.githubusercontent.com/90061680/221387390-90dd150b-eee2-40f7-b57d-ecb1c308a12f.png)

* Mount your the VCSA And navigate to the following to run `./installer`

![image](https://user-images.githubusercontent.com/90061680/221388273-df1bfafe-2103-4714-afc0-23a45ed08a40.png)

## Deploy vCenter

![image](https://user-images.githubusercontent.com/90061680/221388317-ce8d3e4e-cf78-4c6f-9612-8534c802717d.png)

![image](https://user-images.githubusercontent.com/90061680/221388347-20365fe4-c0f6-4408-b983-39ef3eb2f109.png)

* Answer yes to the certificate warning

![image](https://user-images.githubusercontent.com/90061680/221388718-7f382e3b-2ac1-4cc5-8d68-38ac5c1a7c94.png)

* Leave the default _Tiny_ values

![image](https://user-images.githubusercontent.com/90061680/221388725-dacc8299-24aa-4365-9bb0-037a93c74648.png)

* Again Leave the defaults but enable Thin Disk Mode

![image](https://user-images.githubusercontent.com/90061680/221388758-5bcff262-2537-4bd2-bfc2-df108137a8e4.png)

* Configure the Network settings as follows

![image](https://user-images.githubusercontent.com/90061680/221388789-c2a126d6-7df8-4e4a-8323-2b4cdca3da5a.png)

* Once this is done you will select Finish & wait for installation/setup 

## Deploy vCenter part 2

![image](https://user-images.githubusercontent.com/90061680/221389169-168a6cfc-ebdf-4361-a2d8-88b178d44540.png)

* Set to use NTP server

![image](https://user-images.githubusercontent.com/90061680/221389287-9771e0bf-0a03-47c3-ba8c-e8e55c0a3ac8.png)

* Set the SSO domain to vsphere.local and make a admin password

* Click through until you begin installation setup

## vCenter Setup

* after the install is finished follow the link to your vSphere client
![image](https://user-images.githubusercontent.com/90061680/221390236-d4e1ec72-dac1-4dee-9544-915006b3ace7.png)

* Create a new Datacenter called 480-adam-Devops

![image](https://user-images.githubusercontent.com/90061680/221390289-d93d4f59-f994-4129-b8ba-28158aad0289.png)

![image](https://user-images.githubusercontent.com/90061680/221390278-18b1193d-6aa2-48bd-a889-40c88222a53f.png)

* Add a new Host

![image](https://user-images.githubusercontent.com/90061680/221390322-c9629626-273b-4d0f-be5d-7bd97d49ac56.png)

* Input your ESXI IP  Then Login

![image](https://user-images.githubusercontent.com/90061680/221390344-636e0b54-ac6f-4732-9fe0-a1a96b46cf8a.png)

![image](https://user-images.githubusercontent.com/90061680/221390388-e339f3b2-d443-4a12-bfe7-5b07ad25a504.png)


* Keep defaults and click through

### Successful Host connection

![image](https://user-images.githubusercontent.com/90061680/221390441-3d553d52-54d4-497a-8d1b-cc6aa3ba773b.png)































