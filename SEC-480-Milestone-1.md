# ESXi Setup
Using the ip address for your server (192.168.7.29 in my case) use the login: ADMIN and the PWD password on the server
![image](https://user-images.githubusercontent.com/90061680/213236891-48bac207-f565-4096-83e6-9ad5b567c18e.png)

From here go to Remote Control > IKVVM/HTML5 and launch the console
![image](https://user-images.githubusercontent.com/90061680/213238668-4d0801ea-269f-4061-b443-61d0df5eae13.png)

During the boot press F11 on the second SuperMicro screen to enter boot setup
![image](https://user-images.githubusercontent.com/90061680/213239101-2603f746-59af-4326-9c7c-1407b07dc603.png)

select the UEFI boot device 
![image](https://user-images.githubusercontent.com/90061680/213242276-ed5c5eb5-dcab-4fc3-8b0b-c275c5176c1d.png)

Once you reach the following screen select the first hard drive for the setup, you will have to confirm
![image](https://user-images.githubusercontent.com/90061680/213242680-04b3a41f-a44f-499f-9a62-84923a24c347.png)

select your preferred language

![image](https://user-images.githubusercontent.com/90061680/213242884-f7f15cfc-6c37-45b3-8726-79b969bdb9cd.png)

At this point you need to set your root password and make sure to record it for future use
![image](https://user-images.githubusercontent.com/90061680/213242955-67c45246-3682-4ef6-97c5-cc1ae356cfd2.png)

Make sure to confirm the install, once this is complete you will reboot the server
![image](https://user-images.githubusercontent.com/90061680/213243396-bf418645-9730-4fc0-b973-885d2b048fcb.png)

from here press F2 to customize your settings, you will need to login using root and your password
![image](https://user-images.githubusercontent.com/90061680/213243779-6281c579-17dc-459f-b8e1-b9d85b42ec45.png)

select network adapters and from there unselect the first option and select the second option that states connected, exit and save the config
![image](https://user-images.githubusercontent.com/90061680/213244017-6f73ff7a-b1f2-4de1-93be-e0ddfa2d81d2.png)
![image](https://user-images.githubusercontent.com/90061680/213244122-7b01c7d9-2be2-458a-abba-05aa9c95bdd4.png)

* At this point set your IP address to your number plus 10 (192.168.7.29) with a mask of /24 and a gateway of 192.168.7.250 set the name to 
  super19.cyber.local
* in DNS Configuration set the primary to 192.168.4.4 and the secondary to  192.168.4.5 and under Custom DNS suffixes set it to cyber.local
![image](https://user-images.githubusercontent.com/90061680/213244897-1ad92ad7-a415-462d-b07e-b83d2fb724af.png)

once that is saved go to your IP address and login using root and your password
![image](https://user-images.githubusercontent.com/90061680/213245783-9be9774e-8087-4bdb-9cc3-efc043e1c3b5.png)
![image](https://user-images.githubusercontent.com/90061680/213245806-01366be9-a35b-4328-b462-0c7baa9a9515.png)

From here you have successfully setup ESXi
![image](https://user-images.githubusercontent.com/90061680/213245875-de460b45-d720-4962-8b7d-ff65c6ceb7bd.png)

# ISOs & Networking




