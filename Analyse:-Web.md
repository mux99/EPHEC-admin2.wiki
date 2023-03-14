# Analyse Services Web
Achille Cruquenaire (2TM2-7)

# 1. Fonctionnalités
* gérer plusieurs sites sur un même serveur
* affichage de pages statiques et dynamiques
* connection à des bases de données
* solution en phase avec la démarche de développement durable

# 2. Besoins techniques
* serveur sécurisé utilisant HTTPS
* virtual hosting pour héberger les différents sites sur un même serveur
* support pour FCGI pour la génération dynamique de page avec PHP
* support pour IPv6 et HTTP2 (et optionnellement HTTP3 et Quic) pour avoir une infrastructure moderne
* service léger pour être en phase avec la démarche de développement durable

# 3. Architecture
Le service est composé de de deux serveurs web, un pour la zone publique et un pour l'intranet, avec FCGI pour pouvoir utiliser PHP et des serveurs de bases de données MySQL dans l'intranet et b2b.

# 4. Options logicielles
## 4.1. Options Retenues
Sur base des besoins techniques développés plus haut, ces logiciels semblent être les meilleures options:
* Apache: logiciel le plus utilisé dans ce domaine, il bénéficie d'une très grande communauté de développeur et d'un large éventail de modules additionels
* NGinX: logiciel le plus utilisé après Apache, 
* lighttpd (/lighty/): logiciel conçu pour être utilisé dans des environnements fortement chargés en étant économe en mémoire.
* Caddy: logiciel plus moderne conçu pour être rapide à déployer

## 4.2. Options non-retenues
Ces options sont fréquemment utilisées mais n'ont pas été retenues pour différentes raisons:
* IIS: n'est pas open source et est uniquement disponible pour Windows
* Hiawatha: est plus sécurisé que la plupart des autres options mais ne supporte pas HTTP2
* Apache Tomcat: a moins de fonctionnalités qu'Apache en échange d'un support pour les applications Java qui ne nous intéresse pas

## 4.3. Comparatif
Les données de ce tableau comparatif proviennent de Wikipedia¹ et Linode² (service de location de serveur)
||HTTPS?|HTTP3?|IPv6?|Open Source?|Autre spécification
|---|---|---|---|---|---|
|Apache|Oui|Non|Oui|Oui|large éventail de modules additionnels
|NGinX|Oui|partiellement|Oui|Oui|nécessite un build différent pour utiliser HTTP3
|lighttpd|Oui|Non|Oui|Oui|plus léger et rapide que les autres options
|Caddy|Oui|Oui|Oui|Oui|utilise HTTPS par défaut

## 4.4. Choix du logiciel
Étant donné le comparatif ci-dessus, la meilleure option semble être lighttpd de part sa légèreté et rapidité et le respect des critères nécessaires.

¹https://en.wikipedia.org/wiki/Comparison_of_web_server_software  
²https://www.linode.com/docs/guides/web-servers-list/


