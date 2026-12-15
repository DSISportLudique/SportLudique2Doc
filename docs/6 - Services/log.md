# LOG

La solution retenue est rsyslog

## Installation
```
apt install rsyslog rsyslog-gnutls
```

## Serveur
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

## Client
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
