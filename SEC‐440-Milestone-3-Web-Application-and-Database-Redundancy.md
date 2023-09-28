[440 home](https://github.com/DefiantCoder/Tech-Journals/wiki/SEC%E2%80%90440-Systems-Security)

# u1, u2, and u3 Setup

* In vSphere set u1 u2 & u3 to the LAN network

* Then we will add a new root user and change the champuser password

* Next we will configure the network for each box

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/6cfb75f3-1bb8-418c-a438-733e24736a29)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/e2b6b2bb-b6f2-4744-8b08-46afe0689c0c)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/d89abcea-99d6-4e43-99bc-303d09d04db6)

# MariaDB Installation and Setup

[MariaDB guide](https://cloudinfrastructureservices.co.uk/how-to-setup-mariadb-clustering-on-ubuntu-20-04/)

* First we must install MariaDB

```
sudo apt update
sudo apt install mariadb-server -y

systemctl status mariadb
```

```
sudo mysql_secure_installation

Enter current password for root (enter for none):
Switch to unix_socket authentication [Y/n] n
Change the root password? [Y/n] Y
New password:
Re-enter new password:
Remove anonymous users? [Y/n] Y
Disallow root login remotely? [Y/n] Y
Remove test database and access to it? [Y/n] Y
Reload privilege tables now? [Y/n] Y

```

























# Reflection: 