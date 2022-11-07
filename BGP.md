1. Defines Router instance
`router bgp _AS-NUMBER-FOR-ROUTER_`

2. Identify/Sets Neighbors
`(config-router)neighbor "ip-of-peer" remote-as "as-number-of-peer"`

3. Advertise Network
`(config-router) network "network-address" mask "network-mask"`

**Example:**

`(config)# router bgp 1010`

`(config-router) neighbor 192.168.2.2 remote-as 3033`

`(config-router) neighbor 192.168.1.2 remote-as 2054`

`(config-router) network 192.168.1.0 mask 255.255.255.252`

`(config-router) network 192.168.2.0 mask 255.255.255.252`
