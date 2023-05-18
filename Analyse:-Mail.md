# Analyse, Services Mails
maxime dourov (2TM2-7)
## 1. fonctionnalités
- format mail: `nom.prenom@woodytoys.be`
- mails génériques `contact@woodytoys.be`
- utilisation de clients mails "classique"
- accès aux mail depuis l'extérieur
- une infrastructure sécurisée

## 2. besoins techniques
- un serveur mail sécurisé à cause de l'exposition a l'extérieur (filtre de spam, malware, etc..)
- il doit fonctionner avec IMAP et POP3
- il doit être capable d'autentifier des utilisateurs
- il doit être capable de réaliser des transfers internes
- il doit être capable de réaliser la résolution des adresses externes
- une redondance des bases de donées est également préférable

## 3. choix d'architecture
il serait envisageable que toutes les fonctionalitées mail soient remplies par un seul serveur. Néanmoins, comme une importance doit être accordée à la sécurité, nous utiliserons trois machines distinctes. Ce qui permet aux différents services de fonctionner 
partiellement si l'un d'eux tombe.  
ex: *si le serveur SMTP est hors service, les mails externes ne marchent plus mais toutes les conversations internes continuent de fonctionner.*

**un sevice "externe"**  
qui s'occupe de tout le trafic mail allant et vennant d'internet, uniquement SMTP. (les acces IMAP et POP3 sont transferés directement aux boites mail)
il transmet les mails entrant au service *interne*. SSL et TLS seront configuré pour plus de sécuritée.

**un service "interne"**  
qui lui s'occupera d'IMAP et POP3. c'est lui qui contient la base de donée mail. c'est ici que sont configurée les adresses individuelles des employés ainsi que les adresses génériques. a nouveau SSL et TLS assurent la sécuritée des échanhges.  
les mails a destination d'un autre domaine sont transmit au service *interne* pour livraison sur le web. les autres sont transmit directement [logique].

**un service "backup"**  
une autre machine sert de bachup et est régulièrement mise a jours avec une copie de la base de donée mail. un niveau de redondance plus élevé serait *overkill*.

**les firewalls**
le choix des firwall ne peut pas être fait complètement ici, mais étant donné la sécuritée des services, une protection DDoS et de simple limitation de ports devrait sufire.

## 4. solutions logicielles
### 4.0 l'avis de chatGPT
ma conversation avec l'IA m'a permit de mieux orienter le choix des différent serveurs qui rentreront en compétition plus bas. Il m'a recomandé les options suivantes: Micosoft exchange, postfix et zimbra (recalé tout de suite par ce que orienté web mail). pour chaqun je lui ait demandé des avantages et inconvégnant mais le manque de détails les randait asser inutile. je lui ait ensuite demander son avis sur dovecot (trouvé en cherchant le web normalement). Dovecot est aparut comme le favorit mais de nouveau pas asser de détails.

en le poussant plus loin il m'a proposer (en deux prompt)  
pour IMAP/POP3:  
- courier  
- hMailServer (recalé, incompatible ubuntu)  
- Scalix (recalé, pas de mises a jours depuis 2018)  
- IceWarp (un clone de microsoft exchange n'est pas utile)  

pour SMTP:
- Postfix (encore)  
- Exim (encore)
- Microsoft Exchange server (encore)
- Zimbra (encore)
- Sendmail

a titre indicatif, j'ai finalement demandé a quoi resemblerait l'architecture en utilisant dovecot et postfix. j'ai été heureux de voir la même séparation des taches que j'ai déja décrit plus haut.

### 4.1 critères de choix
comme le MTA et MDA sont deux services séparé il n'est pas nécésaire de choisir un serveur qui fait les deux. étant donné que les fonctionnalitée demandée sont courantes dans les diférent serveurs sur le marché, la distinction se fera sur le prix et la facilitée de maintenance et de configuration. pour cela, la popularitée d'une option augmente les chance qu'un problème puisse être facilement réglé grace à l'abondance d'informations disponibles.

### 4.2 candidats possibles
| software | MTA | MDA | sécuritée | open-source | note |
| --- |:---:|:---:|:---:|:---:| --- |
|microsoft exchage server[^1] | ![OUI](https://placehold.co/20x20/green/green) | ![OUI](https://placehold.co/20x20/green/green) | oui? | as if | c'est une mauvaise idée |
|postfix[^2] | ![OUI](https://placehold.co/20x20/green/green) | ![NON](https://placehold.co/20x20/red/red) | TLS | oui | très populaire, beaucoup de documentation |
|exim[^3] | ![OUI](https://placehold.co/20x20/green/green) | ![NON](https://placehold.co/20x20/red/red) | TSL/SSL | non | facilement scalable* |
|sendmail[^10] | ![OUI](https://placehold.co/20x20/green/green) | ![NON](https://placehold.co/20x20/red/red) | TSL/SSL | non | sécuritée peu fiable
|courier[^4] | ![OUI](https://placehold.co/20x20/green/green) | ![OUI](https://placehold.co/20x20/orange/orange) | +- TLS/SSL | non | gourmand et plus lent |
|dovecot[^5] | ![NON](https://placehold.co/20x20/red/red) | ![OUI](https://placehold.co/20x20/green/green) | TLS/SSL | oui | rapide et sécurisé |

*d'après eux

la désision finale sera basée sur plusieur facteurs: le comparatif des fonctionalitées[^6][^7] et de popularitée [^8][^9]

### 4.3 choix de software
#### dovecot
répond a tout les besoins et fonctionne sans problème avec les clients mails. Comme il est très populaire et open source, c'est l'option la plus logique dans le cas présent. Il sagira don du MDA.

#### postfix
il répond aux besoins du client. Et est fréquament urilisé avec *dovecot* ce qui en fait un MTA idéal. de plus Exim n'est pas open source, ce qui fait la différance comme les deux ont pratiquement les mêmes fonctionnalitées.

### 4.4 compatibilitée Docker
des docker existent déja pour postfix ([ici](https://hub.docker.com/r/instrumentisto/postfix/#!)) ainsi que des guides ([ici](https://xc2.wb1.xyz/post/how-to-run-a-postfix-mail-server-in-a-docker-container/))

de même pour dovecot: [ici](https://hub.docker.com/r/dovecot/dovecot#!) et [ici](https://doc.dovecot.org/admin_manual/running_dovecot/)


## 5. configuration
Dovecot
```
hostname = mail.woodytoys.be
mail_location = mbox:~/mail:INBOX=/var/mail/%d/%u

ssl = required
ssl_cert = </etc/ssl/certs/mail.woodytoys.be.crt
ssl_key = </etc/ssl/private/mail.example.com.key

auth_mechanisms = plain login
auth_cache_size = 1000
auth_cache_ttl = 3600
auth_socket_path = /var/run/dovecot/auth-userdb
```

postfix
```
inet_interfaces = [public port + internal port]
myhostname = mail.woodytoys.be
mydomain = woodytoys.be

mydestination = $myhostname, localhost.$mydomain, localhost, $mydomain

virtual_mailbox_domains = woodytoys.be
virtual_mailbox_base = /var/mail/vhosts
virtual_mailbox_maps = hash:/etc/postfix/vmailbox
virtual_minimum_uid = 100
virtual_uid_maps = static:1000
virtual_gid_maps = static:1000

smtpd_sasl_auth_enable = yes
smtpd_sasl_type = dovecot
smtpd_sasl_path = private/auth
smtpd_sasl_security_options = noanonymous

smtpd_tls_cert_file = /etc/ssl/certs/mail.woodytoys.be.crt
smtpd_tls_key_file = /etc/ssl/private/mail.woodytoys.be.key
smtpd_use_tls = yes

queue_directory = /var/spool/postfix
mailbox_command = /usr/lib/dovecot/deliver -c /etc/dovecot/dovecot.conf -m "${EXTENSION}"
smtpd_recipient_restrictions = permit_mynetworks, permit_sasl_authenticated, reject_unauth_destination, reject_unlisted_recipient, reject_non_fqdn_recipient
virtual_mailbox_maps = hash:/etc/postfix/vmailbox
```



## 6. récap et conclusion
*postfix* sera en entrée du réseau local de l'entreprise. il sera configuré comme MTA avec toutes les options de sécuritée activée. il foward les mails entrant vers les boites de l'entreprise ver dovecot

*dovecot* e ntent que MUA, est configuré comme serveur mail standard avec le format d'adresse vu plus haut. il doit fowarder les mails allant ves les autres domaines a postfix

## 7. bibliographie
### prompts
> for a self hosted server what are the different softwares i cant use, give me pros and cons

> what about dovecot, do the same analysis

> can you list some other mail softwares for imap and pop3

> do the same for smtp

> describe the server architecture for a small buisness using postfix for external mail and dovecot for company emails

### sources

[1] page des prix micorsoft exchange: https://www.microsoft.com/en-us/microsoft-365/exchange/compare-microsoft-exchange-online-plans  
    c'est un peut un troll, la page de produit srait plus indéquée. microsoft est très opaque sur leurs choix de sécuritée. en général il est difficile de trouver de bonnes sources technique sur la qualitée de leur services.
[2] page de présentation postfix: https://www.postfix.org/TLS_README.html  
    c'est une bonne source d'information sur le fonctionnement de postfix mais n'est pas très transparant sur les limitations de postfix
[3] page d'acceuil d'exim: https://www.exim.org/index.html  
    cette page manque des infos utile, la majoritée des ifos utilisé pour la comparaison vient d'une autre source
[4] page d'acceuil de courier: http://www.courier-mta.org  
    la page offre une bonne explications des capasitées de courier
[5] page d'acceuil de dovecot: https://www.dovecot.org/  
    bonne source pour les fonctions de dovecot
[6] tableau comparatif des serveurs mails (wiki): https://en.wikipedia.org/wiki/Comparison_of_mail_servers
    les sources sont récentes et les infos relativement récantes, utile a titre indicatif
[7] comparatif des services mails (archlinux): https://wiki.archlinux.org/title/Mail_server
    plus utile que celui de wiki, grace aux nombre réduit d'options et les infos plus orientée pratique.
[8] étude des technologie de transfert de mail: http://www.securityspace.com/s_survey/data/man.201801/mxsurvey.html
    très fiable car les chiffrs sont basée sur une mesure directe, permet d'obtenir la pupularitée des MTA
[9] part de marchée des setvices mails: https://openemailsurvey.org/2020.html  
    les donée sont obtenue par scan, elles sont donc fiable, l'étude a scanné 40% a 50% de tout les services estimé. elle permet donc de se faire une bonne idée de la popularitée des services.
[10] page de présentation sendmail (wiki): https://en.wikipedia.org/wiki/Sendmail  
    les infos sont utile a titre indicative
