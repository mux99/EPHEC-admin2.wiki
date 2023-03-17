# Analyse ébergement cloud
Jonas Gendebien (2TM2-7)
## 1. fonctionnalités
- stocker des containers
- migration facile en cas de changement de fournisseurs
- développement durable
- sécurité
## 2. besoins techniques
- la solution doit pouvoir héberger et faire tourner des docker container
- la solution doit tendre vers le cloud agnostic pour facitiliter la portabilité
- prévention des DDoS
- différentiation entre utilisateur standard et administrateurs
- capacité de transfert suffisant pour un site publique et un serveur mail d'une entreprise de taille moyenne
- cloud correctement optimisé et qui tourne sous énergie renouvelable
- datacenter géographiquement proche pour des raisons environnementales
## 3. choix architecturaux
Pour ce qui est du choix d'architecture, il existe deux décisions à prendre : Si nous voulons un CaaS ou un VPS, et choisir si le cloud sera public, privé ou hybride.
Pour la première question, comme le projet consiste pratiquement entièrement en un réseau de containers, un CaaS permet de ne pas avoir à s'occuper de configuration de plus bas niveau, contrairement à un VPS
Ensuite pour ce qui est de choisir entre privé, public et hybride, comme nous ne devons pas gérer des données très sensibles et que la vitesse est plus importante pour nous, nous allons prendre un cloud publique, plus rapide mais moins sécurisé que le cloud privé ou hybride. Le cloud hybride est aussi significativement plus cher.

La solution utiliseras aussi un programme de gestion des containers pour automatiser le déploiement et la gestion des containers.

## 4. solutions d'hébergement

Quand on parle de cloud providers il existe 3 grandes options, AWS, Azure et GCP. Les trois critères principaux pour faire un choix seront leur impacte environnemental, leur capacité a gérer des containers et la facilité de migration. Il est important de noter que Azure pars avec un sérieux désavantage du à son prix substantiellement plus élevé que les autres options.

### 4.1 l'impacte environnemental

Entre les trois options c'est le Google Cloud qui a de loin fait le plus d'effort pour réduire ses émissions, la compagnie a annoncé qu'elle avait atteint 100% d'utilisation d'énergie renouvelable en incluant ses data centers, de plus le data center le plus proche de woody toys est un data center google, ici en Belgique. 
Le facteur environnemental élimine automatiquement AWS d'Amazon qui est de loin la compagnie les moins transparente sur ses émissions. De plus Amazon est souvent vu comme une menace aux petits businesses.

### 4.2 les capacité à gérer des containers

Bien que les trois cloud providers possèdent des options pour gérer des infrastructures sous forme de containers, google reste un leader dans la technologie de la conteneurisation avec le développement de Kubernetes pour gérer de nombreux containers, le système peut être complexe à utiliser mais google possède un outil pour remédier à cela, le Google Kubernetes Engine, le logiciel offre entre autre de l'automatisation des tâches Kubernetes et peut permettre de sécuriser le projet.

### 4.3 la facilité de migration

Le système Azure peut être très intéressant pour des utilisateurs déjà fortement dépendant de technologies Microsoft, mais dans notre cas l'utilisation de ce produit risque plus d'enfermer le client dans l'utilisation de produits Microsoft. C'est pour cela que je ne recommanderais pas Azure.

## 5. récap et conclusion

Pour conclure, notre solution sera l'utilisation de GCP avec GKE pour la gestion de plusieurs containers. Google est l'entreprise ayant fait le plus d'effort sur son impacte environnemental avec le datacenter le plus proche du client. Google est aussi un leader en terme de containers avec le développement du logiciel open source Kubernetes. 
Il est généralement compliqué de rester cloud agnostique mais l'utilisation de GCP ne rendras pas la tâche de migration plus complexe qu'elle ne devrait l'être (contrairement à Azure)

## 6. sources
[1] _Comparison of Public Cloud Container Services_. (20 sept 2021) www.ek.co.  https://www.ek.co/publications/comparison-of-public-cloud-container-services/#:~:text=AWS%2C%20Google%20Cloud%20and%20Azure,a%20different%20focus%20on%20orchestration.  
[2] Dent, K (s. d.). _AWS vs Azure vs Google: The battle for cloud supremacy_. www.jeffersonfrank.com. https://www.jeffersonfrank.com/insights/aws-vs-azure-vs-google-cloud-provider-comparison  
[3] _Cloud migration_. (s. d.). www.accenture.com. https://www.accenture.com/be-en/insights/cloud-migration-index  
[4] A Cloud Guru. (14 juil 2021). _Cloud Provider Comparisons: AWS vs Azure vs GCP_. https://www.youtube.com/watch?v=EgWUVWZR6o4  
[5] _Types de cloud computing_(15 mars 2018). www.redhat.com. https://www.redhat.com/fr/topics/cloud-computing/public-cloud-vs-private-cloud-and-hybrid-cloud#:~:text=Pour%20des%20charges%20de%20travail,dans%20tout%20type%20d'environnement.
[6] Buchanan I. (s. d.) _What is containers as a service?_ www.atlassian.com. https://www.atlassian.com/microservices/cloud-computing/containers-as-a-service  
[7] Antoine. (23 juin 2023) _L’impact environnemental du cloud computing – Aperçu des stratégies des principaux fournisseurs_. holori.com. https://holori.com/fr/limpact-environnemental-du-cloud-computing-apercu-des-strategies-des-principaux-fournisseurs/  