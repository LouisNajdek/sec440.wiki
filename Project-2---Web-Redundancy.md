## Vyos 1 + 2

Configured to add new interface eth2 for opt subnet, nat translation, and added vrrp group VyosOPT

## ha1

<pre> 
edited 00-installer-config.yaml
  networking:
    ethernets:
      ens160:
        dhcp4: false
        addresses:
        - IP_ADDRESS/SUBNET
        gateway4: VIRTUAL_IP_OPT
        nameservers:
                addresses:
                - VIRTUAL_IP_OPT
    version: 2
</pre>

use haproxy, uses tabs for config instead spaces

https://kifarunix.com/install-and-setup-haproxy-on-ubuntu-20-04/

if you need to open port, sudo iptables -A INPUT p- tcp --dport 80 -j ACCEPT