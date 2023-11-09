[440-home](https://github.com/DefiantCoder/Tech-Journals/wiki/SEC%E2%80%90440-Systems-Security)


## Deliverable 1

* Here is the new index page for web01

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/9643bb0e-7238-46f0-9963-7fc3ef850491)

# Web01 setup

* Add the following users: 
   * regularuser
   * switcheduser
   * guestuser
   * restrictedduser

## Deliverable 2
```
ps -efZ | grep sshd
```

* The process domain is as shown: 

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/58b7758e-0ff3-4ee6-a16b-c41f74e83ce0)


## Deliverable 3

* The SELinux type for our index.html is `httpd_sys_content_t`
![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/02f65920-b343-44a9-9f85-85989319e00f)

## Deliverable 4

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/e97fabe2-62fa-4cf0-8fb2-301684d68c0e)


![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/8adc9a93-b673-4214-9ed4-86c48e257893)

## Deliverable 5

* The original context type of redhat-release was : `etc_t` while the copy in /var/www/html is: `httpd_sys_content_t` . Using this we can conclude that the context type changes based on the location of the file as the purpose is different.

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/b64512bb-cdc0-46cb-8b26-6e091e23367b)

----------------------------------------------

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/7fbf370e-a348-4d0d-9f56-2b5b83f944c2)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/66cb7b87-3055-458b-b294-95d7171e955d)

##  Deliverable 6

6a the SELinux type is  `user_home_t`

6b the selinux context remains the same when you move the file

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/d67bef1d-6ed9-4f01-a927-88e1278e4300)











