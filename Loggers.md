
Creates a time logger:
```
logger -t test whattimeisit
sudo cat /var/log/syslog | grep whattimeisit
```
to add the timezone comment out the following:
![image](https://user-images.githubusercontent.com/90061680/214085891-c36165aa-923d-4396-8b6b-e2eb0e9ff7ae.png)

after this run the following commands to refresh your changes:
```
sudo systemctl restart rsyslog
logger -t test whattimeisit


sudo cat /var/log/syslog | grep whattimeisit
```