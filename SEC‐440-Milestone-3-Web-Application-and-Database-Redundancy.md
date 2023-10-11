![](https://drive.google.com/file/d/1nw1yw5jBI7SB7Q9_ROrmvEfOnYlTCwUh/view?usp=drive_link)[440 home](https://github.com/DefiantCoder/Tech-Journals/wiki/SEC%E2%80%90440-Systems-Security)

# database: 440db  user: adam

*` ss -tlpn` to show listening sockets (whether 3306 is listening on 0.0.0.0)
* `nc -zv  ip_address port` (can be used to determine whether a host can connect to another host on a particular port)
* Use the logs in `/var/logs` for troubleshooting!

# u1, u2, and u3 Setup

* In vSphere set u1 u2 & u3 to the LAN network

* Then we will add a new root user and change the champuser password

* Next we will configure the network for each box

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/6cfb75f3-1bb8-418c-a438-733e24736a29)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/e2b6b2bb-b6f2-4744-8b08-46afe0689c0c)

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/d89abcea-99d6-4e43-99bc-303d09d04db6)

# MariaDB Installation and Setup

[MariaDB guide](https://cloudinfrastructureservices.co.uk/how-to-setup-mariadb-clustering-on-ubuntu-20-04/)

* First we must install MariaDB on all three boxes

```
sudo apt update
sudo apt install mariadb-server -y

systemctl status mariadb
```
## Galera Cluster Config

* next navigate to  /etc/mysql/mariadb.conf.d/60-galera.cnf

```
[galera]
# Mandatory settings
wsrep_on                 = ON
wsrep_provider           = /usr/lib/galera/libgalera_smm.so
# The node name & node address changes to reflect each node: u2 .202 , u3 .203 
wsrep_node_name          ='u1-adam'
wsrep_node_address       ="10.0.5.201"
# The cluster name & address stays the same for all nodes
wsrep_cluster_name       = "AdamDB Galera Cluster"
wsrep_cluster_address    = "gcomm://10.0.5.201,10.0.5.202,10.0.5.203"
binlog_format            = row
default_storage_engine   = InnoDB
innodb_autoinc_lock_mode = 2

# Allow server to accept connections on all interfaces.
bind-address = 0.0.0.0

# Optional settings
wsrep_slave_threads            = 4
wsrep_sst_method=rsync
innodb_flush_log_at_trx_commit = 0

# By default, MariaDB error logs are sent to journald, which can be hard to digest sometimes.
# The following line will save error messages to a plain file.
log_error = /var/log/mysql/error.log

```

* To test for success run the following

```
sudo mysql -u root
```
* in MariaDB run this command you are looking for your cluster size to be 3

```
show status like 'wsrep_cluster_size';

```

* Next we will install mysql

```
sudo mysql_secure_installation

#####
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
## HAproxy update

* Our next step is updating haproxy to facilitate our new database and will be done by adding the following lines to the bottom of `/etc/haproxy/haproxy.cfg`

```
frontend db
	bind *:3306
	mode tcp
	default_backend dbpool
backend dbpool
	balance roundrobin
	mode tcp
	server db01 10.0.5.201:3306 check
	server db02 10.0.5.202:3306 check
	server db03 10.0.5.203:3306 check

```

# New Database Creation

* On u1 run the following:
```
mysql -u root -p
```
```
# This is run in mariadb

# Create the database
CREATE DATABASE <dbName> CHARACTER SET UTF8;
# Create a wildcard user in the database 
CREATE USER '<username>'@'%' IDENTIFIED BY '<passwd>';
# Give all privileges on your chosen database to the specified wildcard user
GRANT ALL PRIVILEGES ON <dbName>.* TO <username>@'%';
FLUSH PRIVILEGES;

exit
```
* On ha1 install mariadb-client and run the following command to test that you can access your database

```
sudo apt install mariadb-client


mysql -h <db_address> -u <db_user> -p
```

![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/1468aff3-fe8c-4987-ae1c-0de83b1cb80b)


![image](https://github.com/DefiantCoder/Tech-Journals/assets/90061680/72f1f957-8ace-49bc-bfa1-5e2794e6a2ef)








https://drive.google.com/file/d/1nw1yw5jBI7SB7Q9_ROrmvEfOnYlTCwUh/view?usp=drive_link



# Reflection: 

One issue I ran into was I stopped mariadb at the wrong time breaking it and after troubleshooting I had to restore my base snapshot and go through configuration again to fix this issue. This did remind me to snapshot often to prevent long rollbacks due to issues. I ran into many issues around php, the strangest one was it was outputting a random number instead of my database, no troubleshooting fixed the issue so at a classmate's recommendation I ran my code through chat GPT to fix it. This new code was tried to no avail so I went back to trying my old php file which all of the sudden worked. Throughout this time I had restarted my httpd many times and even cleared my chrome cache but for some reason switching to this new php file then returning to my old file fixed my issue. 


