# LOG

La solution retenue est rsyslog

## Installation
```
apt install rsyslog rsyslog-gnutls
```

## Serveur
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

module(
	load="imtcp"
	StreamDriver.Name="gtls"
	StreamDriver.Mode="1"
	StreamDriver.Authmode="anon"
)

# /var/log/remote/HOSTNAME/PROGRAM.log
template(name="dynaFileTemp" type="string" string="/var/log/remote/%HOSTNAME:::secpath-replace%/%programname:::secpath-replace%.log")

ruleset(name="rs-from-tcp") {
    action(
	type="omfile"
	dynaFile="dynaFileTemp"
    )
}

input(type="imtcp" port="514" ruleset="rs-from-tcp")

# SSL
global(
	DefaultNetstreamDriver="gtls"
	DefaultNetstreamDriverCAFile="/usr/share/ca-certificates/sportludique-root.crt.pem"
	DefaultNetstreamDriverCertFile="/etc/ssl/certs/fullchain.pem"
	DefaultNetstreamDriverKeyFile="/etc/ssl/private/BLO-LOG.key"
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

global(DefaultNetstreamDriverCAFile="/usr/share/ca-certificates/sportludique-root.crt.pem")

action(
	type="omfwd"
	protocol="tcp"
	target="log.blois.sportludique.fr"
	port="514"
	queue.type="linkedList"
	StreamDriver="gtls"
	StreamDriverMode="1"
	StreamDriverAuthMode="anon"
)
```
