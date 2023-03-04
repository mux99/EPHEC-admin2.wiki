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


- **dovecot**, répond a tout les besoins. il fonctionne sans problème avec les clients mails et offre le niveau de sécuritée minimum pour être accesible depuis l'extérieur.
- **postfix**, offre le reste de la sécuritée nécésaire pour une utilisation publique, (filtre des 'spambots' et des 'malwares')

## 3. choix d'architecture

## 4. solutions logicielles

## 5. récap et conclusion

## 6. bibliographie