Turn DHCP on
add the vlans

`interface vlan x` x = the vlan #
`ip helper-address xx.xx.xx.xx` x = the DHCP server IP address

If a subnet is not up do:
`interface vlan x`
`no shutdown`