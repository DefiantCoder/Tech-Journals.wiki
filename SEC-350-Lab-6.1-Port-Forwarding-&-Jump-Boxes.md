## Netplan Configuration
[Netplan Config](https://github.com/DefiantCoder/Tech-Journals/wiki/Static-ip-with-netplan)

## Port Forwarding & firewall adjustments

![image](https://user-images.githubusercontent.com/90061680/221446383-8cdc4c83-7b34-4c4c-bac3-62ab4f275c94.png)

![image](https://user-images.githubusercontent.com/90061680/221446515-c20324d7-1837-4dd4-94af-7c06a2f8f859.png)

## Jump Passwordless user

```
sudo adduser --disabled-password adam-jump
```

## Key based ssh to jump box
![image](https://user-images.githubusercontent.com/90061680/221635914-a3c60602-97d8-492b-988a-c0ce796fd02d.png)

* By running `ssh-keygen` on rw01 you create your key, you then must transfer this to the desired box for passwordless ssh, this can be done through scp or copy and paste. Next make sure there is ~/.ssh directory with 700 permissions. Make sure to run the command `chown -R jump-adam:jump-adam /home/jump-adam.ssh` to have your jump user own the directory and the file you will make. Next create an authorized_keys file where you will input your public key. It should be given 600 permissions. Now you can cat or copy and paste your pub key into authorized_keys and run the command, `echo "PubkeyAuthentication yes" >> /etc/ssh/sshd_config` before using `systemctl restart sshd` to ready yourself for paswordless sshing

## Agent installation

* To grab the latest version of Wazuh run the following commands on mgmt01 and use scp to transfer it to jump

```
curl -so wazuh-agent-4.3.10.deb https://packages.wazuh.com/4.x/apt/pool/main/w/wazuh-agent/wazuh-agent_4.3.10-1_amd64.deb
scp -i .ssh/jump-key wazuh-agent-4.3.10.deb jump@10.0.17.112
```
![image](https://user-images.githubusercontent.com/90061680/221640514-98113c99-a1e8-41b2-b159-076dc07cb097.png)

* On jump as your named sudo user run the following to install and start wazuh

```
sudo WAZUH_MANAGER='172.16.200.10' WAZUH_AGENT_GROUP='linux' dpkg -i ./wazuh_installer.deb
sudo systemctl daemon-reload
sudo systemctl enable wazuh-agent
sudo systemctl start wazuh-agent
```


## Reflection:
Most of this lab was great and intuitive, though I encountered Major difficulties surrounding the ssh enabling from rw01 to jump, I spent hours trying to find what caused the issue but to no avail. The key securely made it's way into the correct file with permissions but I cannot seem to resolve the issue. It most likey stems from a simple problem but It has caused me great difficulty. When this issue is resolve I will append this but currently I have tried multiple different methods to get passwordless ssh and checked both my nat and firewall rules to see if the issue is there but have found nothing

![image](https://user-images.githubusercontent.com/90061680/221445821-9b46e15d-6122-401c-a360-287596d16c2c.png)
