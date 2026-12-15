# Proxy

## Squid

### But

Squid permet l'authentification au proxy afin d'avoir un accès à internet
Celui-ci se base sur des ACLs et des règles d'authentification.

### Configuration

```
#/etc/squid/conf.d/debian.conf

#
# Squid configuration settings for Debian
#

# DNS
dns_nameservers 172.28.34.53

# Blocked
acl blocked dst "/etc/squid/proxy-block-list.acl"
http_access deny blocked

# Networks
acl mana src 10.5.150.0/24
acl SSL_ports port 443
acl Safe_ports port 80 21 443 70 210 1025-65535 280 488 591 777
acl CONNECT method CONNECT

# Authentication
auth_param basic program /usr/lib/squid/basic_ncsa_auth /etc/squid/passwd
auth_param basic children 5
auth_param basic realm Squid proxy-caching web server
auth_param basic credentialsttl 2 hours
auth_param basic casesensitive off

# ACLs
acl auth_users proxy_auth REQUIRED

# Caching
cache allow all

# Memory and Disk
cache_mem 128 MB
maximum_object_size_in_memory 512 KB
maximum_object_size 256 MB
cache_dir ufs /var/spool/squid 10000 16 64

# Memory and Disk cache replacement
## retire des objets du cache quand plein
memory_replacement_policy heap GDSF # Greedy-Dual Size Frequency
cache_replacement_policy heap LFUDA # Least Frequently Used with Dynamic Aging

# Static Content - cache agressively
refresh_pattern -i \.(git|png|jpg|jpeg|ico|webp)$       10080 90% 43200 override-expire ignore-reload
refresh_pattern -i \.(css|js)$                          1440 90% 10080 override-expire
refresh_pattern -i \.(html|htm)$                        1440 50% 10080

# Specific Domains
refresh_pattern -i ^http://.*/google\.com/              1440 80% 10080

# Protocol patterns
refresh_pattern ^ftp:                                   1440 20% 10080
refresh_pattern ^https://                               1440 70% 10080
refresh_pattern ^http://                                1440 70% 10080

# Default cache-all (must be last)
refresh_pattern .                                       0    20% 4320

# Use single worker for stability
workers 1
client_lifetime 1 day

# Connection management
client_persistent_connections on
server_persistent_connections on
half_closed_clients on

# Conservative timeout settings
connect_timeout 60 seconds
request_timeout 3 minutes
persistent_request_timeout 1 minute
read_timeout 3 minutes
write_timeout 3 minutes

# Connection limits
client_db off
connect_retries 3

# Log
access_log /var/log/squid/access.log combined
cache_log /var/log/squid/cache.log
logfile_rotate 10

# Log settings
log_mime_hdrs off
strip_query_terms off

# HTTP Interface Access
http_access allow mana
http_access deny !auth_users
http_access allow auth_users
http_access deny all

# HTTP Port
http_port 10.5.150.9:3128

# Logs
access_log /var/log/squid/access_log
cache_log /var/log/squid/cache.log
logfile_rotate 10
```

## E2Guardian

### But

E2Guardian permet de filtrer les urls, les ips et les domaines afin de garantir des recherches sûres sur internet de tous les utilisateurs.

### Configuration

#### Main Configuration File

```
#/etc/e2guardian/e2guardian.conf

language = 'french'

checkip = 127.0.0.1
checkip = 10.5.150.9

extracheckports = 3128

proxyip = 10.5.150.9

proxyport = 3128

filtergroups = 2

defaultfiltergroup = 1;

enablessl = on

languagedir = '/usr/share/e2guardian/languages'

filterip = 10.5.150.9

filterports = 8080

tlsfilterports = 8443

tlsproxycn = proxy.blois.sportludique.fr

sslcertificatepath = ''

cacertificatepath = '/etc/e2guardian/private/ca-blois-proxy.crt'

caprivatekeypath = '/etc/e2guardian/private/ca-blois-proxy.key'

certprivatekeypath = '/etc/e2guardian/private/proxy.key'

generatedcertpath = '/etc/e2guardian/private/generatedcerts'

generatedcertstart = auto

generatedcertend = 1 year

useopensslconf = on

opensslconffile = '/etc/e2guardian/openssl.conf'

sitelist = 'name=nomitm,path=__LISTDIR__/nomitmsitelist'
ipsitelist = 'name=nomitm,path=__LISTDIR__/nomitmsiteiplist'

authplugin = '/etc/e2guardian/authplugins/ip.conf'
maplist = 'name=defaultusermap, path=__LISTDIR__/../authplugins/filtergroupslist'

ipmaplist = 'name=ipmap, path=__LISTDIR__/../authplugins/ipgroups'

maplist = 'name=portmap, path=__LISTDIR__/../authplugins/portgroups'
iplist = 'name=bannedclient,messageno=100,logmessageno=103,path=__LISTDIR__/bannediplist'
iplist = 'name=exceptionclient,messageno=600,path=__LISTDIR__/exceptioniplist'

reverseclientiplookups = off

ipsitelist = 'name=authexception,messageno=602,path=__LISTDIR__/authexceptioniplist'
sitelist = 'name=authexception,messageno=602,path=__LISTDIR__/authexceptionsitelist'
urllist = 'name=authexception,messageno=603,path=__LISTDIR__/authexceptionurllist'

regexpboollist = 'name=browser,path=__LISTDIR__/browserregexplist'

set_accesslog = 'file:/var/log/e2guardian/access.log'
loglocation = '/var/log/e2guardian/access.log'

dstatlocation = '/var/log/e2guardian/dstats.log'

reverseaddresslookups = off

addforwardedfor = on
usexforwardedfor = on

downloadmanager = '/etc/e2guardian/downloadmanagers/default.conf'
weightedphrasemode = 2

logsslerrors = on
logconnectionhandlingerrors = on

originalip = off
```

#### Group Configuration File

```
#/etc/e2guardian/e2guardianf1.conf

groupname = 'Default_Group'

storyboard = '/etc/e2guardian/examplef1.story'   # comment out for production

.Define LISTDIR </etc/e2guardian/lists/group1>  # comment out for production

sslmitm = on

mitmcheckcert = on

sitelist = 'name=nocheckcert,path=__LISTDIR__/nocheckcertsitelist'
ipsitelist = 'name=nocheckcert,path=__LISTDIR__/nocheckcertsiteiplist'

automitm = off

sitelist = 'name=greyssl,path=__LISTDIR__/greysslsitelist'
ipsitelist = 'name=greyssl,path=__LISTDIR__/greysslsiteiplist'

sitelist = 'name=localgreyssl,path=__LISTDIR__/localgreysslsitelist'
ipsitelist = 'name=localgreyssl,path=__LISTDIR__/localgreysslsiteiplist'

sitelist = 'name=semiexception,messageno=602,path=__LISTDIR__/semiexceptionsitelist'
ipsitelist = 'name=semiexception,messageno=602,path=__LISTDIR__/semiexceptionsiteiplist'

sitelist = 'name=exception,messageno=602,path=__LISTDIR__/exceptionsitelist'
ipsitelist = 'name=exception,messageno=602,path=__LISTDIR__/exceptionsiteiplist'
urllist = 'name=exception,messageno=603,path=__LISTDIR__/exceptionurllist'

regexpboollist = 'name=exception,messageno=609,path=__LISTDIR__/exceptionregexpurllist'

sitelist = 'name=grey,path=__LISTDIR__/greysitelist'
ipsitelist = 'name=grey,path=__LISTDIR__/greysiteiplist'
urllist = 'name=grey,path=__LISTDIR__/greyurllist'

sitelist = 'name=banned,messageno=500,path=__LISTDIR__/bannedsitelist'
ipsitelist = 'name=banned,messageno=510,path=__LISTDIR__/bannedsiteiplist'
urllist = 'name=banned,messageno=501,path=__LISTDIR__/bannedurllist'

regexpboollist = 'name=banned,messageno=503,path=__LISTDIR__/bannedregexpurllist'

sitelist = 'name=bannedssl,messageno=520,path=__LISTDIR__/bannedsslsitelist'
ipsitelist = 'name=bannedssl,messageno=520,path=__LISTDIR__/bannedsslsiteiplist'

sitelist = 'name=localsemiexception,messageno=602,path=__LISTDIR__/localsemiexceptionsitelist'
ipsitelist = 'name=localsemiexception,messageno=602,path=__LISTDIR__/localsemiexceptionsiteiplist'

sitelist = 'name=localexception,messageno=662,path=__LISTDIR__/localexceptionsitelist'
ipsitelist = 'name=localexception,messageno=662,path=__LISTDIR__/localexceptionsiteiplist'
urllist = 'name=localexception,messageno=663,path=__LISTDIR__/localexceptionurllist'

sitelist = 'name=localgrey,path=__LISTDIR__/localgreysitelist'
ipsitelist = 'name=localgrey,path=__LISTDIR__/localgreysiteiplist'
urllist = 'name=localgrey,path=__LISTDIR__/localgreyurllist'

sitelist = 'name=localbanned,messageno=560,path=__LISTDIR__/localbannedsitelist'
ipsitelist = 'name=localbanned,messageno=560,path=__LISTDIR__/localbannedsiteiplist'
urllist = 'name=localbanned,messageno=561,path=__LISTDIR__/localbannedurllist'

sitelist = 'name=localbannedssl,messageno=580,path=__LISTDIR__/localbannedsslsitelist'
ipsitelist = 'name=localbannedssl,messageno=580,path=__LISTDIR__/localbannedsslsiteiplist'

fileextlist = 'name=bannedextension,messageno=900,path=__LISTDIR__/bannedextensionlist'
mimelist = 'name=bannedmime,messageno=800,path=__LISTDIR__/bannedmimetypelist'

sitelist = 'name=exceptionfile,path=__LISTDIR__/exceptionfilesitelist'
ipsitelist = 'name=exceptionfile,path=__LISTDIR__/exceptionfilesiteiplist'
urllist = 'name=exceptionfile,path=__LISTDIR__/exceptionfileurllist'

regexpboollist = 'name=banneduseragent,messageno=522,path=__LISTDIR__/bannedregexpuseragentlist'

regexpboollist = 'name=exceptionuseragent,messageno=610,path=__LISTDIR__/exceptionregexpuseragentlist'

sitelist = 'name=refererexception,messageno=620,path=__LISTDIR__/refererexceptionsitelist'
ipsitelist = 'name=refererexception,messageno=620,path=__LISTDIR__/refererexceptionsiteiplist'
urllist = 'name=refererexception,messageno=620,path=__LISTDIR__/refererexceptionurllist'

sitelist = 'name=embededreferer,path=__LISTDIR__/../common/embededreferersitelist'
ipsitelist = 'name=embededreferer,path=__LISTDIR__/../common/embededreferersiteiplist'
urllist = 'name=embededreferer,path=__LISTDIR__/../common/embededrefererurllist'

regexpreplacelist = 'name=redirect,path=__LISTDIR__/urlredirectregexplist'

sitelist = 'name=nolog,path=__LISTDIR__//../common/nologsitelist'
ipsitelist = 'name=nolog,path=__LISTDIR__//../common/nologsiteiplist'
urllist = 'name=nolog,path=__LISTDIR__//../common/nologurllist'

regexpboollist = 'name=nolog,path=__LISTDIR__//../common/nologregexpurllist'
fileextlist = 'name=nolog,path=__LISTDIR__//../common/nologextensionlist'

categorylist = 'name=alert,path=__LISTDIR__/alertcategorylist'

bannedphraselist = '__LISTDIR__/bannedphraselist'
weightedphraselist = '__LISTDIR__/weightedphraselist'
exceptionphraselist = '__LISTDIR__/exceptionphraselist'

regexpreplacelist = 'name=searchterms,path=__LISTDIR__/../common/searchregexplist'

regexpboollist = 'name=searchtermexceptions, path=__LISTDIR__/../common/searchexceptionregexplist'

searchlist = 'name=banned,path=__LISTDIR__/bannedsearchlist'
searchlist = 'name=override,path=__LISTDIR__/bannedsearchoveridelist'

searchlist = 'name=localbanned,messageno=581,path=__LISTDIR__/localbannedsearchlist'

regexpreplacelist = 'name=headermods,path=__LISTDIR__/headerregexplist'
regexpboollist = 'name=bannedheader,path=__LISTDIR__/bannedregexpheaderlist'
regexpboollist = 'name=exceptionheader,path=__LISTDIR__/exceptionregexpheaderlist'

regexpreplacelist = 'name=addheader,path=__LISTDIR__/addheaderregexplist'

regexpreplacelist = 'name=responseheadermods,path=__LISTDIR__/responseheaderregexplist'

bypassversion = 2

cgikey = 'you must change this text in order to be secure'

sitelist = 'name=bannedbypass,messageno=500,path=__LISTDIR__/domainsnobypass'
```

#### Authentification File

```
#/etc/e2guardian/authplugins/ip.conf

story_function = 'auth_ip'
ports = 8080,8443
10.5.150.0-10.5.150.254 = 2
```

#### Filtrage des sites

Ajouter des lignes dans les fichiers disponibles dans `/etc/e2guardian/lists`.
[BlackList](https://dsi.ut-capitole.fr/blacklists/); ajout dans e2guardian:

```
#/etc/e2guardian/lists/bannedurllist

.Include</etc/e2guardian/lists/blacklists/adult/urls>
.Include</etc/e2guardian/lists/blacklists/aggressive/urls>
.Include</etc/e2guardian/lists/blacklists/chat/urls>
.Include</etc/e2guardian/lists/blacklists/child/urls>
.Include</etc/e2guardian/lists/blacklists/cleaning/urls>
.Include</etc/e2guardian/lists/blacklists/social_networks/urls>
.Include</etc/e2guardian/lists/blacklists/special/urls>
```

#### Preuve

![](../assets/Proxy.png)
