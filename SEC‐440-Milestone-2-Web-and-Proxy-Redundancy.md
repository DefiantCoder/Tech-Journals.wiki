[440 Home](https://github.com/DefiantCoder/Tech-Journals/wiki/SEC%E2%80%90440-Systems-Security)

## Milestone 2 project plan

1. OPT Network (VyOS)
*  10.0.6
*  NAT, DNS
*  VRRP
2. Web02 setup
*  HTTPD
All other config stuff
3. HAProxy
*  To load balance web01 + web02
    * https://www.howtogeek.com/devops/how-to-set-up-an-haproxy-load-balancer-and-why-youd-want-to/
    * https://www.digitalocean.com/community/tutorials/how-to-use-haproxy-to-set-up-http-load-balancing-on-an-ubuntu-vps
    * https://www.haproxy.com/blog/haproxy-configuration-basics-load-balance-your-servers
*  Curl is helpful for testing
4. Keep alive (make sure its redundant)
    * https://kifarunix.com/configure-highly-available-haproxy-with-keepalived-on-ubuntu/
    * https://tecadmin.net/setup-ip-failover-on-ubuntu-with-keepalived/
5. Update NAT, etc to point to HA Proxy VRRP IP

# Basic Setup

* First we will set web02's network adapter to your LAN network
* Next we will add another network adapter to vyos1 & vyos2 which will be the OPT Network
* Finally ha1 & ha2 will be added to the OPT network 

# OPT Setup


## VyOS Firewall Rule change

# Web02 Setup

# HAProxy


# Reflection
