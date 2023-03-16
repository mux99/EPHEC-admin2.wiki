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
* support pour FCGI (ou autre interface similaire) pour la génération dynamique de page avec PHP
* support pour IPv6 et HTTP2 (et optionnellement HTTP3 et Quic) pour avoir une infrastructure moderne
* service léger pour être en phase avec la démarche de développement durable

# 3. Architecture
Le service est composé de de deux serveurs web, un pour la zone publique et un pour l'intranet, avec FCGI pour pouvoir utiliser PHP et des serveurs de bases de données MySQL dans l'intranet et b2b.

# 4. Options logicielles
## 4.1. Options Retenues
Sur base des besoins techniques développés plus haut, ces logiciels semblent être les meilleures options:
* Apache: logiciel le plus utilisé dans ce domaine, il bénéficie d'une très grande communauté de développeur et d'un large éventail de modules additionels
* NGinX: logiciel le plus utilisé après Apache, il est conçu pour gérer un grand nombre de requêtes simultanées en consommant beaucoup moins de mémoire qu'Apache
* lighttpd (/lighty/): logiciel conçu pour être utilisé dans des environnements fortement chargés en étant économe en mémoire.
* Caddy: logiciel plus moderne conçu pour être rapide à déployer

## 4.2. Options non-retenues
Ces options sont fréquemment utilisées mais n'ont pas été retenues pour différentes raisons:
* IIS: n'est pas open source et est uniquement disponible pour Windows
* Hiawatha: est plus sécurisé que la plupart des autres options mais ne supporte pas HTTP2
* Apache Tomcat: a moins de fonctionnalités qu'Apache en échange d'un support pour les applications Java qui ne nous intéresse pas

## 4.3. Comparatif
### Tableau comparatif
Les données de ce tableau comparatif proviennent de Wikipedia¹ et Linode² (service de location de serveur).  
La gestion des requêtes simultanées se fait généralement via des threads ou des events, les events sont en général plus préférables car plus rapide et léger que des threads.
||HTTPS?|HTTP3?|IPv6?|Threads ou Events?|Open Source?|
|---|---|---|---|---|---|
|Apache|Oui|Non|Oui|les deux|Oui|
|NGinX|Oui|partiellement|Oui|Events|Oui|
|lighttpd|Oui|Non|Oui|Events|Oui|
|Caddy|Oui|Oui|Oui|Threads\*|Oui|

\* Caddy utilise les goroutines de Go pour gérer les requêtes multiples, c'est un procédé similaire aux threads mais plus léger

### Autres spécification
#### Apache:
* Large communauté et éventail de modules additionnels
* Peut limiter le nombre de connection simultanées et la bande passante
* très évolutif
#### NGinX:
* Supporte HTTP3 mais avec un build séparé
* Propose du monitoring de performances très avancé (mais les statistiques plus avancées sont payantes)
* Très économe en mémoire avec beaucoup de connection simultanées (2.5MB de RAM pour 10k connections simultanées)
#### lighttpd:
* Reste très rapide avec beaucoup de requêtes simultanées, tant pour servir des pages statiques que des pages PHP
* Supporte l'utilisation de scripts Lua pour étendre la configuration
* supporte plus de mécanismes de cryptographies pour TLS
#### Caddy:
* Utilise HTTPS par défaut
* Utilise JSON pour la configuration
* Peut être étendu avec des modules Go
* Peut limiter la taille des requêtes


## 4.4. Choix du logiciel
Étant donné le comparatif ci-dessus, la meilleure option semble être lighttpd de part sa légèreté et rapidité, ainsi que son extensibilité.

# 5. Bibliographie
* Auteurs divers, *Comparison of web server software*, https://en.wikipedia.org/wiki/Comparison_of_web_server_software, dernière mise à jour le 10 Février 2023, consulté le 7 Mars 2023  
* Rash, Wayne, *The Ultimate Web Servers List: 11 Popular Web Servers To Use Today*, https://www.linode.com/docs/guides/web-servers-list/, 3 Décembre 2021 (dernière mise à jour le 9 Mars 2023), consulté le 8 Mars 2023  
* Kerneis, Gabriel, & Chroboczek, Juliusz, *Are events fast?*, https://www.pps.jussieu.fr/~jch/research/cpc-bench.pdf, 12 Juin 2009, consulté le 8 Mars 2023  
* Auteurs divers, *Caddy (web server)* , https://en.wikipedia.org/wiki/Caddy_(web_server), dernière mise à jour le 9 Février 2023, consulté le 15 Mars 2023  
* Auteurs divers, *lighttpd*, https://en.wikipedia.org/wiki/Lighttpd, dernière mise à jour le 30 Octobre 2022, consulté le 15 Mars 2023  
* Auteurs divers, *Apache HTTP Server*, https://en.wikipedia.org/wiki/Apache_HTTP_Server, dernière mise à jour le 26 Février 2023, consulté le 15 Mars 2023  
* Auteurs divers, *lighttpd request manipulation using Lua*, https://redmine.lighttpd.net/projects/lighttpd/wiki/Mod_magnet, dernière mise à jour le 2 Mars 2023, consulté le 15 Mars 2023
* Auteurs divers, *Nginx*, https://en.wikipedia.org/wiki/Nginx, dernière mise à jour le 4 Mars 2023, consulté le 15 Mars 2023
* Morgan, Jeremy, *The Raspberry Pi Web Server Test*, https://www.jeremymorgan.com/tutorials/raspberry-pi/raspberry-pi-web-server-comparison/, 8 Décembre 2012, consulté le 13 Mars 2023
* Dastmalchi-Round, Mark, *LigHTTPd and Apache - Symfony benchmarks*, dernière mise à jour le 4 aout 2006, http://www.markround.com/archives/30-LigHTTPd-and-Apache-Symfony-benchmarks.html, consulté le 15 Mars 2023