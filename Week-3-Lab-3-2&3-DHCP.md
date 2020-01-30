in cisco, dchp = ip helper address. add no shutdown after interfacing vlan 1(so it's no longer disabled)

cant delete serverPool, so just use it. create pools based off of vlans, routing table helps with netmask accuracy

ex. dhcp server is 192.168.1.50

(config) interface vlan 100

(config-if) ip helper-address 10.16.1.50


