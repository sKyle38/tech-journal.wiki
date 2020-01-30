-useful commands (navigating router to configure ports)

interface range FastEthernet 0/x-y (let's you configure multiple ports at one time)

switchport access vlan x (defines the vlan for all ports in the range)

enable

copy running-config startup-config

ip routing (turns on routing on multilayer switches)

interface vlan 100 (brings you into vlan interface config mode)

ip address 10.25.100.1 255.255.255.0 (set the ip address of 10.25.100.1 for vlan 100 on a routing switch)

NOTE: This only needs to be set on the router-switch acting as the gateway for the vlan



-cross over cables when >1 network

-core switches need to be trunked for appropriate vlans
