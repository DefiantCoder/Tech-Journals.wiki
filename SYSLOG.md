## on the logger
Add ports 514/udp & 514/tcp to the firewall

at /etc/rsyslogconf uncomment the following
![image](https://user-images.githubusercontent.com/90061680/212738181-0e3cbe26-c9a9-4df8-8d1f-b2a5255f7d8c.png)
sudo systemctl restart rsyslog

## clientside

create `/etc/rsyslog.d/sec350.conf` and add the following
```
usernotice @172.16.50.5
```
the line in sec350.conf means:
user=syslog facility
notice=syslog priority
@=UDP, @@ means TCP, so we are only going to send UDP
172.16.50.5=Remote Syslog Server

### Syslog test
```
sudo systemctl restart rsyslog
logger -t test TESTFROMWEB01TOLOG01
```
use the following to check for success
```
sudo tail /var/log/messages
```