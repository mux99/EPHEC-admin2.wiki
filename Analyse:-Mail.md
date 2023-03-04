# Analyse, Services Mails
maxime dourov (2TM2-7)
## 1. fonctionnalités
- format mail: `nom.prenom@woodytoys.be`
- mails génériques `contact@woodytoys.be`
- utilisation de clients mails "classique"
- accès aux mail depuis l'extérieur
- une infrastructure sécurisée

## 2. besoins techniques
- un serveur mails sécurisé, a cause de l'exposition a l'extérieur (filtre de spam, malware, etc..)
- il doit fonctionner avec IMAP et POP3
- il doit être capable de l'autentification des utilisateurs
- il doit être capable des transfer interne
- il doit être capable de la résolution des adresse externe
- une redondance des base de donée est également préférable

## 3. choix d'architecture
### 3.1 les possibilitées
il existe un très grand nombre de manières de configurer une service de mail pour une entreprise

### 3.2 proposition
**un sevice "externe"**  
qui s'occupe de tout le trafic mail alant et vennant d'internet, uniquement SMTP.
il fera donc la résolution des adresses externes et l'envois des mails sur internet. il transmet les mails entrant au service *interne*. SSL et TLS seront configuré pour plus de sécuritée

**un service "interne"**  
qui lui s'occupera d'IMAP et POP3. c'est lui qui contient la base de donée mail. c'est ici que sont configurée les adresse individuelle des employés ainsi que les adresses génériques. a nouveau SSL et TLS assurent la sécuritée des échanhges.  
les mails a destination d'un autre domaine sont transmit au service *interne* pour livraison sur le web. les autres sont transmit directement [logique].

**un service "backup"**  
une autre machine sert de bachup et est régulièrement mise a jours avec une copie de la base de donée mail. un niveau de redondance plus élevé serait *overkill*.

### 3.3 le shéma
TBD

## 4. solutions logicielles
### 4.1 critères de choix

### 4.2 candidats possibles
- **microsoft exchage server**
- **postfix**
- **sendmail**

- **courier**
- **exchange**
- **dovecot**
### 4.3 proposition
- **dovecot**, répond a tout les besoins. il fonctionne sans problème avec les clients mails et offre le niveau de sécuritée minimum pour être accesible depuis l'extérieur.

- **postfix**, offre le reste de la sécuritée nécésaire pour une utilisation publique, (filtre des 'spambots' et des 'malwares')

## 5. récap et conclusion

## 6. bibliographie