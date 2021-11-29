## Prerequisites

Setup an ubuntu 20.04 server on the AWS console. Note the name and public ipv4 address of the server, then download the keypair to your XUbuntu-LAN server. Change the permissions to read only for the downloaded keypair file with 
`sudo chmod 400 Desktop/aws-sec440-f21.pem`

This will enable you to ssh into the AWS hosted Ubuntu system with the keypair as authentication. SSH with your own IP with- 

`ssh -i Desktop/aws-sec440-f21.pem ubuntu@54.175.20.238` 

## Wireguard installation

On both ubuntu-peer and xubuntu-lan, install wireguard

`sudo apt-get update && sudo apt-get install wireguard`

Create a keypair on both systems in the wireguard folder

`cd /etc/wireguard`

`umask 077; wg genkey | tee privatekey | wgpubkey > publickey`

### aws-ubuntu-peer Configuration

Configured in the terminal, create an ip link named wg0 with it's own address of 10.0.101.1, with the previously created private key. The wireguard connection will occur across port 51900. Then configure the peer information.

`ip link add wg0 type wireguard`

`ip addr add 10.0.101.1/24 dev wg0`

`wg set wg0 private-key privatekey`

`wg set wg0 listen-port 51900`

`ip link set wg0 up`

`wg set wg0 peer 

`wg set wg0 peer Qgym9SXYMleaS9J6I7jtg1m5e16OSLPCKlTCIe9S4xg= allowed-ips 10.0.101.2/32 endpoint 10.0.5.6:51900`


### Xubuntu-LAN Configuration

Configured in the terminal, create an ip link named wg0 with it's own address of 10.0.101.2, with the previously created private key. The wireguard connection will occur across port 51900.


`ip link add wg0 type wireguard`

`ip addr add 10.0.101.2/24 dev wg0`

`wg set wg0 private-key privatekey`

`wg set wg0 listen-port 51900`

`ip link set wg0 up`

`wg set wg0 peer SB+tlsBFZDXeYJopWFMbSfvjo5YZOREw08PyF6sWAhM= allowed-ips 10.0.101.1/32 endpoint 54.175.20.238:51900`

