 # Accessing Paloalto Firewalls

Management Access through 

1. GUI
2. CLI
3. Console
4. REST API

Default IP Address:- 

All Hardware Models :- 

IP Address - 192.168.1.1/24 with DHCP Server enabled - Just plug in the system which will receive the IP. then we can access the paloalto GUI or CLI.

VM Firewalls:- 

By default it will be configured as DHCP Client on the management port, this can be changed through Console using the following commands. 

configure
set deviceconfig system type static
set deviceconfig system ip-address 192.168.1.1 netmask 255.255.255.0
commit 



![image](https://github.com/user-attachments/assets/05cff99a-1acb-4388-a2ec-fc91dab6d507)

