[440 home](https://github.com/DefiantCoder/Tech-Journals/wiki/SEC%E2%80%90440-Systems-Security)

* First we will navigate to our instance and start the lab, this will take a few minutes and once the AWS light turns green we are ready to proceed. We will then make sure that 

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/63418760-b45d-4c0c-8721-f58e91add6f5)
![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/e2beeeb1-8078-4e21-9dd6-f6c9679aefb2)

* Once you get a green light click on AWS and you should be navigated to a screen that looks like the following:

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/b1783f4c-6027-482f-befd-a3d1c4592526)


* Next we will select EC2 and then key pairs from the left menu and create a key pair (Make sure you are in the right region **THIS MATTERS**
![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/81526cc7-8e43-45b7-974f-6d19829e2d52)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/6273ec96-00c3-451c-9189-2746ee04b1ee)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/06892902-a7c1-4f11-8de4-b3ccd3167ed7)


*To save the private key in a format that can be used with OpenSSH, choose pem. To save the private key in a format that can be used with PuTTY, choose ppk.D

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/61e3703a-8581-4f4a-a051-ff2f6f5969d1)

* Once you create the key it will automatically download and you should save that key as **YOU ONLY GET ONE**.

* If you will use an SSH client on a macOS or Linux computer to connect to your Linux instance, use the following command to set the permissions of your private key file so that only you can read it. 

```
chmod 400 my-key-pair.pem
```

### Submission: Screenshot of your console showing a key pair was created

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/bdbd14e9-c775-4d12-af87-a98ef005adef)


* Next we will create a security group

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/0b28079f-3dd5-4733-be7f-0c65801d1c5e)


![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/a422a49f-c2ef-4a5b-aab0-44452e586d65)


### Submission: Screenshot showing security group created

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/62b8ff20-6ea6-47eb-9a23-59ca455e1955)

* Now we will launch an instance

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/e52aa9b8-e85a-4491-8ac6-0408faae014b)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/b3609d31-c2d0-4d72-baba-144292309c0f)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/897239f2-1273-4d84-bf2a-ab126a86c888)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/7eec6d01-da2e-4fd5-8f55-42a796fcec3d)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/7666be1c-6061-475c-b414-bcf338695b4d)


### Submit Screenshot: Showing instance running in EC2 Console

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/179d7868-a944-41fe-8d03-104b242bdddd)


### Submit: Screenshot showing successful connection

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/d83b0d28-1310-4fcd-928e-41b5e2ea3a84)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/c7a2b096-fb0c-4dcf-aa26-e37b79dd3e05)

### Submit Screenshot showing successful web connection to your AWS server from a system on SEC-440-LAN

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/1ebe0ba1-dcad-4e90-8989-d37f4724f200)

* Getting your windows password

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/c7721531-5390-4ba9-b82b-8ece8bd0f77e)


### Submit Screenshot showing successful RDP connection to your AWS server from a system on SEC-440-LAN

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/22c65bcf-2a79-4a3f-8744-d1f3e56c2c4e)

### Submit: Screenshot showing instance terminated in EC2 console

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/0cb8476c-3e71-455e-9b7e-6ab0af6060f0)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/bcae1ca2-a03c-4326-a0d5-8eab926b8bbd)
