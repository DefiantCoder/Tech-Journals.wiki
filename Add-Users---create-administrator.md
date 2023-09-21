### [Home](https://github.com/DefiantCoder/Tech-Journals/wiki)


## CentOS
```
sudo adduser <username>
sudo passwd <username>
sudo usermod -aG wheel <username>

```



## xunbuntu
```
sudo adduser <username>
sudo usermod -aG sudo <username>

# Change password
sudo passwd <username>

```

## Ubuntu

```
adduser <username> 
# adds user to admin group
sudo usermod -aG sudo <username>

# change users password
sudo passwd <username>
```
* to test that you are sudoed
```
su <username>
sudo whoami
```
* If the output is root you have succeeded


