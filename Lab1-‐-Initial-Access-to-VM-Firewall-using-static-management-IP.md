# Firewall Models Overview

Hardware:- 

![image](https://github.com/user-attachments/assets/6bb37971-8113-4aeb-9eee-b28e9304f8cd)
 
Software:- Supports KVM, VMWare esxi, All Major Cloud Platforms and Containers.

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

***

configure

set deviceconfig system type static

set deviceconfig system ip-address 192.168.1.1 netmask 255.255.255.0

commit 

***
Configure Network Interface Ethernet1/1 through console to assign ip address and enable management access.

***

configure

set network profiles interface-management-profile Management-Access allow-ssh yes

set network profiles interface-management-profile Management-Access allow-https yes

set network interface ethernet ethernet1/1 layer3 ip 10.0.0.1/24

set network interface ethernet ethernet1/1 layer3 interface-management-profile Management-Access

commit

***


## Other Initial configuration

* Hostname
* Admin services on a port
* Allowed networks
* DNS and NTP Servers
* Service Routes - management traffic out to a service port,

#LAB

1. Configure the Paloalto VM Firewall with a Static management IP through console
2. Configure the ethernet1/1 interface for inside access with IP 10.0.0.1/24 and allow https and ssh access on this ip and allow management access only from local subnets
3. Configure the basic configs like hostname, DNS, NTP servers and Service Routes.




