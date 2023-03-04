# Analyse Services Web
Achille Cruquenaire (2TM2-7)

# Fonctionnalités
* gérer plusieurs sites sur un même serveur
* affichage de pages statiques et dynamiques
* gestion d'identifiants pour l'accès à certains sites
* solution en phase avec la démarche de développement durable

# Besoins techniques
* serveur sécurisé utilisant HTTPS
* une sécurisation de certains sites avec BAA(Basic Access Authentication) ou DAA(Digest Access Authentication) pour que seuls les utilisateurs enregistrés puissent accéder à ces sites
* virtual hosting pour héberger les différents sites sur un même serveur
* support pour IPv6 et HTTP2 (et optionnellement HTTP3 et Quic) pour avoir un serveur moderne
* support pour CGI/FCGI ou autre système de gestion dynamique de contenu
* service léger pour être en phase avec la démarche de développement durable

# Options logicielles
## Options Retenues
Sur base des besoins techniques développés plus haut, ces logiciels semblent être les meilleures options:
* Apache
* NGinX
* lighttpd
* Caddy
## Options non-retenues
Ces options sont fréquemment utilisées mais n'ont pas été retenues pour différentes raisons:
* IIS: n'est pas open source et est uniquement disponible pour Windows
* Hiawatha: est plus sécurisé que la plupart des autres options mais ne supporte pas HTTP2
* Apache Tomcat: a moins de fonctionnalités que Apache en échange d'un support pour les applications Java qui ne nous intéresse pas
