* First we will download the iso onto the server by ssh ing into your server
```
ssh root@super19

cd /vmfs/volumes/datastore1-super1/iso
wget http://192.168.3.120:8000/SW_DVD9_Win_Server_STD_CORE_2019_1909.4_64Bit_English_DC_STD_MLF_X22-29333.ISO
```
* You should see the iso here

![image](https://user-images.githubusercontent.com/90061680/216083460-9f925dfd-de60-41d7-8358-038b93e2be5a.png)

* Using the iso we will create a new image and configure as follows

![image](https://user-images.githubusercontent.com/90061680/216083970-a94b9e1a-fe7f-4b82-ba1e-85c99f07ec8c.png)


![image](https://user-images.githubusercontent.com/90061680/216084337-e1fbb7e7-ac05-4255-8518-590687caba20.png)

![image](https://user-images.githubusercontent.com/90061680/216084560-5221ae37-e58a-4032-a241-a7de0574e766.png)

![image](https://user-images.githubusercontent.com/90061680/216084647-e6e96be6-630f-45d1-b47d-07c48bd0af26.png)
* When you boot up make sure to press `any key` to launch from cd

* make sure to choose the following during setup
![image](https://user-images.githubusercontent.com/90061680/216085179-1ebeb694-6074-45c0-b062-a8326cd331a0.png)


![image](https://user-images.githubusercontent.com/90061680/216085802-e18af5aa-0985-431e-8de1-227441847932.png)

* once setup is finished use the command `Ctl + Shift + F3` to enter Audit mode

* From powershell enter `sconfig`
  * Press 5 to edit updates and choose `M` for manual
  * Press 9 to edit date & time and change timzone to ETC -5






























