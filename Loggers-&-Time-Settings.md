
# Creates a time logger:
```
logger -t test whattimeisit
sudo cat /var/log/syslog | grep whattimeisit
```
to add the timezone comment out the following:
```
sudo vi /etc/rsyslog.conf
```
![image](https://user-images.githubusercontent.com/90061680/214085891-c36165aa-923d-4396-8b6b-e2eb0e9ff7ae.png)

after this run the following commands to refresh your changes:
```
sudo systemctl restart rsyslog
logger -t test whattimeisit


sudo cat /var/log/syslog | grep whattimeisit
```

### The following is for Web01
```
logger -t test time1onweb01
sudo cat /var/log/messages | grep time1onweb01
sudo vi /etc/rsyslog.conf
```
![image](https://user-images.githubusercontent.com/90061680/214089059-568e14f3-ca57-4969-8e8e-5cdd69e5825b.png)

```
sudo systemctl restart rsyslog
logger -t test time2onweb01
sudo cat /var/log/messages | grep time2onweb01
```
![image](https://user-images.githubusercontent.com/90061680/214089737-4c1fec81-4829-40ec-9907-a6a3d19e993b.png)


### The following is for Log01
```
logger -t test time10nlog01
sudo cat /var/log/messages | grep time10
sudo vi /etc/rsyslog.conf
# comment out the RSYSLOG_Traditional_Format


sudo systemctl restart rsyslog
logger -t test time10nlog01
sudo cat /var/log/messages | grep time10
```










