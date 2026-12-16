# VPN

Service: OpenVPN

## Serveur

### Configuration Serveur

Fichier de configuration serveur:

```
#/etc/openvpn/server/server.conf

local 192.168.32.90

port 1194

;proto tcp
proto udp

;dev tap
dev tun

;dev-node MyTap

ca      /etc/openvpn/private/sportludique-root.crt.pem
cert    /etc/openvpn/private/server.pem
key     /etc/openvpn/private/server.key  # This file should be kept secret

dh /etc/openvpn/dh2048.pem

data-ciphers AES-256-GCM:AES-128-GCM:?CHACHA20-POLY1305:AES-256-CBC

topology subnet

server 10.8.0.0 255.255.255.0

ifconfig-pool-persist /var/log/openvpn/ipp.txt

;server-bridge 10.8.0.4 255.255.255.0 10.8.0.50 10.8.0.100

;server-bridge

;push "route 10.8.0.0 255.255.255.0"
;push "route 192.168.10.0 255.255.255.0"
;push "route 192.168.20.0 255.255.255.0"


;client-config-dir ccd
;route 192.168.40.128 255.255.255.248

;client-config-dir ccd
;route 10.9.0.0 255.255.255.252

;learn-address ./script

push "redirect-gateway def1 bypass-dhcp"

push "dhcp-option DNS 121.183.90.205"
;push "dhcp-option DNS 208.67.220.220"

;client-to-client

;duplicate-cn

keepalive 10 120

tls-auth /etc/openvpn/ta.key 0 # This file is secret

;max-clients 100

;user openvpn
;group openvpn

persist-key
persist-tun

status /var/log/openvpn/openvpn-status.log

log         /var/log/openvpn/openvpn.log
;log-append  /var/log/openvpn/openvpn.log

verb 3

;mute 20

explicit-exit-notify 1
```

### IPTables

```
-A FORWARD -s 10.8.0.0/24 -i tun0 -o ens18 -j ACCEPT
-A FORWARD -d 10.8.0.0/24 -i ens18 -o tun0 -m conntrack --ctstate RELATED,ESTABLISHED -j ACCEPT
-A FORWARD -i tun0 -j ACCEPT
sudo iptables -t nat -A POSTROUTING -s 10.8.0.0/24 -o ens18 -j MASQUERADE
```

## Client

### Configuration client

```
#/etc/openvpn/client/{$client}.conf

client

dev tun

proto udp

remote vpn.blois.sportludique.fr 443
remote 183.44.41.2 443
remote 221.87.141.1 443
float

resolv-retry infinite

nobind

persist-key
persist-tun

ca      sportludique-root.crt.pem
cert    {$client}.pem
key     {$client}.key

script-security 2

up /etc/openvpn/dns


remote-cert-tls server

tls-auth ta.key 1

down /etc/openvpn/dns

down-pre

verb 3

log /var/log/openvpn/openvpn.log
```

### DNS

récupérer script [openvpn-update-resolv-conf](https://github.com/alfredopalhares/openvpn-update-resolv-conf/blob/master/update-resolv-conf.sh)
le mettre dans /etc/openvpn/server/

## Preuve Tunnel:

![](../assets/VPN.png)
