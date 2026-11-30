# Résolveur DNS

## unbound configuration

**En premier temps installer le package unbound**
`sudo apt install -y unbound`

fichier de configuration: /etc/unbound/unbound.conf

```
# Unbound configuration file for Debian.
#
# See the unbound.conf(5) man page.
#
# See /usr/share/doc/unbound/examples/unbound.conf for a commented
# reference config file.
#
# The following line includes additional configuration files from the
# /etc/unbound/unbound.conf.d directory.
server:

	do-ip4: yes
	do-ip6: no

	do-udp: yes
	do-tcp: yes

	port: 53

	interface: 127.0.0.1
	interface: 172.28.34.53
	interface: 10.5.150.52

	access-control: 127.0.0.1 allow
	access-control: 172.28.32.0/19 allow
	access-control: 10.5.150.0/24 allow
	access-control: 192.168.64.0/22 allow
	access-control: 192.168.32.0/24 allow

	#outgoing-interface: 10.5.150.52
	#outgoing-interface: 172.28.34.53

	chroot: ""
	logfile: /var/log/unbound.log
	verbosity: 1

local-zone: 41.44.183.in-addr.arpa. transparent
domain-insecure: 41.44.183.in-addr.arpa

local-zone: 141.87.221.in-addr.arpa. transparent
domain-insecure: 141.87.221.in-addr.arpa

local-zone: 150.5.10.in-addr.arpa. transparent
domain-insecure: 150.5.10.in-addr.arpa

stub-zone:
	name: blo.blois.sportludique.fr
		stub-addr: 172.28.34.50

stub-zone:
	name: blois.sportludique.fr
		stub-addr: 192.168.32.53

stub-zone:
	name: 41.44.183.in-addr.arpa
		stub-addr: 192.168.32.53

stub-zone:
	name: 141.87.221.in-addr.arpa
		stub-addr: 192.168.32.53

stub-zone:
	name: 150.5.10.in-addr.arpa
		stub-addr: 10.5.150.53

forward-zone:
	name: "."
		forward-addr: 121.183.90.205

include-toplevel: "/etc/unbound/unbound.conf.d/*.conf"
```

Pour tester la configuration: `unbound-checkconf`

## Preuves


## Local
```
nslookup cheese.com
Server:         127.0.0.1
Address:        127.0.0.1#53

Non-authoritative answer:
Name:   cheese.com
Address: 195.149.84.43
Name:   cheese.com
Address: 2001:67c:38c::2b
```

### Externe au Serveur
```
nslookup cheese.com
Server:         172.28.34.53
Address:        172.28.34.53#53

Non-authoritative answer:
Name:   cheese.com
Address: 195.149.84.43
Name:   cheese.com
Address: 2001:67c:38c::2b
```
