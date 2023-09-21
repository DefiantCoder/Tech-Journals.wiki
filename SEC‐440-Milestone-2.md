
1. OPT Network (VyOS)
*  10.0.6
*  NAT, DNS
*  VRRP
2. Web02 setup
*  HTTPD
All other config stuff
3. HAProxy
*  To load balance web01 + web02
*  Curl is helpful for testing
4. Keep alive (make sure its redundant)
5. Update NAT, etc to point to HA Proxy VRRP IP




https://tecadmin.net/setup-ip-failover-on-ubuntu-with-keepalived/