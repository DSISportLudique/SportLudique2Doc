# LOG

La solution retenue est rsyslog

## Installation
```
apt install rsyslog rsyslog-gnutls
```

## RSYSLOG
### Serveur
/etc/rsyslog.conf:
```
# /etc/rsyslog.conf configuration file for rsyslog
#
# For more information install rsyslog-doc and see
# /usr/share/doc/rsyslog-doc/html/configuration/index.html


#################
#### MODULES ####
#################

module(load="imuxsock") # provides support for local system logging
module(load="imklog")   # provides kernel logging support
#module(load="immark")  # provides --MARK-- message capability

# provides UDP syslog reception
#module(load="imudp")
#input(type="imudp" port="514")

# provides TCP syslog reception
#module(load="imtcp")
#input(type="imtcp" port="514")


###########################
#### GLOBAL DIRECTIVES ####
###########################

#
# Set the default permissions for all log files.
#
$FileOwner root
$FileGroup adm
$FileCreateMode 0644
$DirCreateMode 0755
$Umask 0022

#
# Where to place spool and state files
#
$WorkDirectory /var/spool/rsyslog

#
# Include all config files in /etc/rsyslog.d/
#
#$IncludeConfig /etc/rsyslog.d/*.conf


###############
#### RULES ####
###############

#
# Log anything besides private authentication messages to a single log file
#
*.*;auth,authpriv.none		-/var/log/syslog

#
# Log commonly used facilities to their own log file
#
auth,authpriv.*			/var/log/auth.log
cron.*				-/var/log/cron.log
kern.*				-/var/log/kern.log
mail.*				-/var/log/mail.log
user.*				-/var/log/user.log

#
# Emergencies are sent to everybody logged in.
#
*.emerg				:omusrmsg:*


module(
	load="imtcp"
	StreamDriver.Name="gtls"
	StreamDriver.Mode="1"
	StreamDriver.Authmode="x509/name"
	PermittedPeer=["*.blois.sportludique.fr"]
)

# /var/log/remote/HOSTNAME/PROGRAM.log
template(name="dynaFileTemp" type="string" string="/var/log/remote/%HOSTNAME:::secpath-replace%/%programname:::secpath-replace%.log")

ruleset(name="rs-from-tcp") {
	action(
		type="omfile" 
		dynaFile="dynaFileTemp"
	)

	action(
		type="omfwd"
		protocol="tcp"
		target="127.0.0.1"
		port="6969"

		TCP_Framing="octet-counted"
		queue.type="linkedList"
		queue.size="200000"
		queue.filename="remoteq"
	)
}

input(type="imtcp" port="5514" ruleset="rs-from-tcp")

*.* action(
	type="omfwd"
	protocol="tcp"
	target="127.0.0.1"
	port="6969"
	TCP_Framing="octet-counted"
	queue.type="linkedList"
	queue.filename="mainq"

)

# SSL
global(
	DefaultNetstreamDriver="gtls"
	DefaultNetstreamDriverCAFile="/usr/share/ca-certificates/sportludique-root.crt.pem"
	DefaultNetstreamDriverCertFile="/etc/ssl/certs/fullchain.pem"
	DefaultNetstreamDriverKeyFile="/etc/rsyslog.d/BLO-LOG.key"
)
```

### Client
/etc/rsyslog.conf:
```
#################
#### MODULES ####
#################

module(load="imuxsock") # provides support for local system logging
module(load="imklog")   # provides kernel logging support

###########################
#### GLOBAL DIRECTIVES ####
###########################

#
# Set the default permissions for all log files.
#
$FileOwner root
$FileGroup adm
$FileCreateMode 0640
$DirCreateMode 0755
$Umask 0022

#
# Where to place spool and state files
#
$WorkDirectory /var/spool/rsyslog

#
# Include all config files in /etc/rsyslog.d/
#
$IncludeConfig /etc/rsyslog.d/*.conf


###############
#### RULES ####
###############

#
# Log anything besides private authentication messages to a single log file
#
*.*;auth,authpriv.none		-/var/log/syslog

#
# Log commonly used facilities to their own log file
#
auth,authpriv.*			/var/log/auth.log
cron.*				-/var/log/cron.log
kern.*				-/var/log/kern.log
mail.*				-/var/log/mail.log
user.*				-/var/log/user.log

#
# Emergencies are sent to everybody logged in.
#
*.emerg				:omusrmsg:*


##############
#### SEND ####
##############

global(
    DefaultNetstreamDriverCAFile="/usr/share/ca-certificates/sportludique-root.crt.pem"
    DefaultNetstreamDriverCertFile="/chemin/vers/cert.pem"
    DefaultNetstreamDriverKeyFile="/chemin/vers/key.key"
)

action(
	type="omfwd"
	protocol="tcp"
	target="log.blois.sportludique.fr"
	port="514"
	queue.type="linkedList"
    TCP_Framing="octet-counted"

	StreamDriver="gtls"
	StreamDriverMode="1"
	StreamDriverAuthMode="anon"
)
```

## OpenObserve
OpenObserve permet d'observer les logs et potentiellement de les trier ou autre.  

### Installation
Il faut en amont préparer un mail pour openobserve (qui n'est pas utilisé par l'app).  
Pour avoir de l'https il faudra évidemment aussi certificat et clé.  
Récuperer le binaire sur [le site d'OpenObserve](https://openobserve.ai/downloads/) et le déplacer, par exemple dans `/usr/bin` (ne pas oublier de le rendre executable)   


#### Création du service
/etc/sv/openobserve/run:
```
#!/bin/sh

NAME="openobserve"

exec /usr/bin/env ZO_HTTP_TLS_ENABLED=true ZO_HTTP_TLS_CERT_PATH=/etc/ssl/certs/fullchain.pem ZO_HTTP_TLS_KEY_PATH=/etc/openobserve/BLO-LOG.key ZO_ROOT_USER_EMAIL="openobserve@blois.sportludique.fr" ZO_ROOT_USER_PASSWORD="MOTDEPASSE" ZO_TELEMETRY="false" /usr/bin/openobserve &
```

/etc/systemd/system/openobserve.service:
```
[Unit]
Description=OpenObserve
After=network.target nss-user-lookup.target auditd.service

[Service]
EnvironmentFile=-/etc/default/openobserve
ExecStart=/etc/sv/openobserve/run
ExecReload=/etc/sv/openobserve/run
ExecReload=/bin/kill -HUP $MAINPID
KillMode=process
Restart=on-failure
RestartPreventExitStatus=255
Type=notify
RuntimeDirectory=openobserve
RuntimeDirectoryMode=0755
StandardOutput=null
StandardError=null

[Install]
WantedBy=multi-user.target
Alias=openobserve.service
```

/etc/default/openobserve:
```
# openobserve settings

ZO_HTTP_TLS_ENABLED=true
ZO_HTTP_TLS_CERT_PATH=/etc/ssl/certs/fullchain.pem
ZO_HTTP_TLS_KEY_PATH=/etc/openobserve/BLO-LOG.key
ZO_ROOT_EMAIL_USER="openobserve@blois.sportludique.fr"
ZO_ROOT_EMAIL_PASSWORD="MOTDEPASSE"
```

### Traduction depuis rsyslog
OpenObserve ne prends pas en charge rsyslog, il faut donc traduire les message de rsyslog pour qu'il soit compatible avec OpenObserve.
Pour ça, on utilisera le proxy codé à cet effet dont voici le [repo](https://codeberg.org/Dracaurusse-dev/rsyslog-to-http).  

#### Installation
```
git clone https://codeberg.org/Dracaurusse-dev/rsyslog-to-http
cd rsyslog-to-http
```

Le proxy ne supporte pas encore le changement du host:port, il faut donc le changer dans `src/main.go`.
Ensuite, installer:
```
go build src/main.go && mv main /usr/bin/syslog-proxy
```

#### Récupération de l'authentifiant
Il faudra récupérer une valeur grâce à openoberve pour s'authentifier:  
Dans openobserve, dans données -> sources -> personnalisé -> copier la commande curl  
ouvir avec netcat un port: `nc -lp 1234` et lancer la commande (en changeant host et port (et en enlevant le s de https))  
récupérer le champ Authentication  
Par exemple, l'output doit etre:
```
POST /api/default/default/_json HTTP/1.1
Host: 10.5.150.5:1234
Authorization: Basic unesuitedecharactere
User-Agent: curl/8.14.1
Accept: */*
Content-Length: 68
Content-Type: application/x-www-form-urlencoded
Via: 1.1 BLO-PROXY (squid/6.13)
X-Forwarded-For: 10.5.150.3, 10.5.150.9
Cache-Control: max-age=604800
Connection: keep-alive

[{"level":"info","job":"test","log":"test message for openobserve"}]
```
Il faut donc récupérer `Basic unesuitedecharactere`


#### Création du service
/etc/sv/syslog-proxy/run:
```
#!/bin/sh

exec /usr/bin/syslog-proxy --auth="Basic unesuitedecharactere" --ca="/usr/share/ca-certificates/sportludique-root.crt.pem" &
```

/etc/systemd/system/syslog-proxy.service:
```
[Unit]
Description=Syslog proxy rsyslog > json on http
After=network.target nss-user-lookup.target auditd.service

[Service]
ExecStart=/etc/sv/syslog-proxy/run
ExecReload=/etc/sv/syslog-proxy/run
ExecReload=/bin/kill -HUP $MAINPID
KillMode=process
Restart=on-failure
RestartPreventExitStatus=255
Type=notify
RuntimeDirectory=syslog-proxy
RuntimeDirectoryMode=0755

[Install]
WantedBy=multi-user.target
Alias=syslog-proxy.service
```

