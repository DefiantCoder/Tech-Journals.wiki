## Install

```
curl -sO https://packages.wazuh.com/4.3/wazuh-install.sh && sudo bash ./wazuh-install.sh -a
```
* Make sure to save your password. if you miss it it is in the `wazuh-install-files.tar` file. You will need the login `wazuh `and that password to access your Wazuh

On log01-adam

```
firewall-cmd --add-port 1515/tcp --permanent
firewall-cmd --add-port 1514/tcp --permanent
firewall-cmd --add-port 514/tcp --permanent
firewall-cmd --add-port 514/udp --permanent
firewall-cmd --add-port 55000/tcp --permanent
firewall-cmd --add-port 443/tcp --permanent
```

## web01 Wazuh setup

Access Wazuh at 172.16.200.10 using the credentials stated above.

Redhat/CentoS

CentOS 6 or higher (Note, it will work on rocky 8)

x86_64

172.16.200.10

linux

Run this command on your web01 server

![image](https://user-images.githubusercontent.com/90061680/216890401-c5608467-8e4c-4bce-b3ef-327bbeb90560.png)


Start the Wazuh agent on web01

```
sudo systmectl deamon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```

* Wazuh config files information is in `/var/ossec`. 
  * The main config is `/var/ossec/etc/shared/agent.conf`

![image](https://user-images.githubusercontent.com/90061680/216887087-695cf238-ebb6-4852-b462-99216ce50eac.png)





