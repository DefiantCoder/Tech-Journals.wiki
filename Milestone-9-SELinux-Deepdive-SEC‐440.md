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

* Permission is denied due to moving the file instead of copying it. This leads to SELinux location and permissions not matching up with the new location which raises flags and is denied by SELinux

## Deliverable 7

[restorecon resource](https://www.oreilly.com/library/view/centos-quick-start/9781789344875/cc8fda7a-4bd6-4f67-9bc9-6abbc65e9c3a.xhtml#:~:text=Using%20the%20restorecon%20command%20is,set%20in%20the%20SELinux%20policy)

* I found the following log showing permission denied when attempting to access userhost.txt

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/8052a276-ab04-4f32-b627-5c93c49fec17)

* By running` ls -Z` and specifying the file we can see the location issue of user_home and using `restorecon -rv` and specifying the file we can update the SELinux context to the new location now allowing it to properly funcion 

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/ee691ae2-d9e3-4e65-8837-33a5b997041c)


![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/aca68b85-51ae-4deb-a265-cfbab1c9c466)

### Deliverable 8
[Enable UserDir](https://www.unixmen.com/linux-basics-enable-apache-userdir-centos-7rhel-7/)

* First navigate to `/etc/httpd/conf.d/userdir.conf` 
  * enable UserDir
  * uncomment `UserDir public_html_`
![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/6db35d13-30af-4431-84b3-36aa9c18fec1)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/5780efd9-55d4-4a44-975a-0eca6f3f188e)

* Proof of home directory index

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/a3456106-7e92-4a31-9d63-60c94baf0abe)

### Deliverable 9

[SSH port change + SELinux allow guide](https://computingforgeeks.com/change-ssh-port-centos-rhel-fedora-with-selinux/?expand_article=1)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/0acc9a04-da01-46d6-b6c2-eb4deea05b74)


![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/05fc249e-f24f-40e2-a15a-1181ad1495de)

### Deliverable 10

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/847bf3d3-7954-45de-af97-800396af1b85)


### Deliverable 11

```
sudo semanage login -a -s guest_u guestuser

sudo semanage login -m -s guest_u guestuser

sudo semanage login -l

```

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/d35b2c61-e5c4-4727-8d0e-00a9dfa0e0e9)


### Deliverable 12
![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/e74f832f-80f9-41ea-b201-3a3c74747641)






