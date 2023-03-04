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

--TBD--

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
--TBD--

## 4. solutions logicielles
### 4.1 critères de choix
comme le MTA et MDA sont deux services séparé il n'est pas nécésaire de choisir un serveur qui fait les deux. étant donné que les fonctionnalitée demandée sont courantes dans les diférent serveurs sur le marché, la distinction se fera sur le prix et la facilitée de maintenance et de configuration. pour cela, la popularitée d'une option augmente les chance qu'un problème puisse être facilement réglé grace à l'abondance d'informations disponibles.

### 4.2 candidats possibles
| software | MTA | MDA | sécuritée | open-source | 
| --- |:---:|:---:|:---:|:---:|
|microsoft exchage server| ![OUI](https://placehold.co/20x20/green/green) | ![OUI](https://placehold.co/20x20/green/green) | ?? | as if |
|postfix| ![OUI](https://placehold.co/20x20/green/green) | ![NON](https://placehold.co/20x20/red/red) | TLS | oui |
|exim| ![OUI](https://placehold.co/20x20/green/green) | ![NON](https://placehold.co/20x20/red/red) | TSL/SSL | non |
|courier| ![OUI](https://placehold.co/20x20/green/green) | ![OUI](https://placehold.co/20x20/orange/orange) | +- TLS/SSL | non |
|dovecot| ![NON](https://placehold.co/20x20/red/red) | ![OUI](https://placehold.co/20x20/green/green) | TLS/SSL | oui |

### 4.3 choix de software
**dovecot**, répond a tout les besoins et fonctionne sans problème avec les clients mails. Comme il est très populaire et open source, c'est l'option la plus logique dans le cas présent.

**postfix**, répond aux besoins du client. Et est fréquament urilisé avec *dovecot* ce qui en fait un choix idéal.

## 5. récap et conclusion



## 6. bibliographie