# Analyse de sécurité

**Groupe :** 2Tm1-3
**Composition du groupe :** Gaspard Munguia Coca et Théo Vanroy
**Date :** 02-05-2026

### Déclaration d'usage de l'IA

Important : Décrivez ici précisément l'usage que vous avez fait d'outils IA (nom de l'outil et type d'usage).  Si un outil a été utilisé pour généré du texte, ce texte doit être explicitement identifié, et le prompt/conversation doit être référencé (ex : lien vers une page wiki contentant les échénages avec le chatbot).

_Dans le cadre de ce devoir l'ia a été utilisée de façon modérée-faible : pour la correction grammatical et pour apporter un point de vue extérieur à la documentation._

Voici la conversation : https://claude.ai/share/4f545bba-af89-4e21-9a93-b6ffb7b9396c 

---

## 1.  Présentation de l'infrastructure sécurisée

### 1.1. Schéma réseau

<img width="700" height="800" alt="Schém drawio" src="https://github.com/user-attachments/assets/cb3aa232-b2b2-42a8-9a96-33abc7c25b96" />


### 1.2. Justification du schéma
 
Dans le cadre de la sécurisation de l'infrastructure de Woody Toys.lab, voici la documentation et son explication qui justifie les choix faits par l'administration système Linux. Nous allons décortiquer le réseau, analyser et justifier chacun des choix menés par l'entreprise et l'équipe d'administration réseau systèmes.
 
Le réseau a été segmenté en plusieurs couches distinctes, afin de clarifier le rôle de chaque système. Ici, le but d'une segmentation du réseau est d'appliquer le principe du moindre privilège ; chaque composante du réseau aura donc accès au strict minimum des ressources dont elle a besoin pour fonctionner.
 
Passons maintenant à la décortication de la segmentation elle-même. Je vais passer en revue chaque couche, la détailler et justifier le choix de l'équipe d'administration système.
 
### **Internet -- (Non fiable) :**
Ici nous avons notre première couche : Internet. Pour ce qui est d'Internet en général, on peut retrouver 2 composants dans cette couche, parfois plus, parfois moins. Dans notre schéma, nous avons une adresse publique et notre DNS public. Quand je dis DNS public, je ne parle pas du serveur en lui-même, mais plutôt du site dans notre exemple : woody.m1-3.ephec-ti.be. Pourquoi n'avoir que ces composants et pourquoi cette position dans le schéma ? Car on considère que tout le trafic entrant d'Internet est non fiable, il nécessite d'être filtré par le pare-feu, et on part du postulat que tout trafic entrant d'Internet est potentiellement malveillant.
 
***
 
### **VPS 1 :**
Dans mon schéma réseau, une chose pourrait porter à confusion : le manager 1 (qui est un nœud dans mon cluster Swarm) se trouve au-dessus de worker 1 et de worker 2. Je justifie ce choix par la présence de mon serveur DNS sur mon manager 1. Considérons qu'il a la même position que le reste de mes nœuds présents dans mon cluster Swarm.
 
### **Cluster Swarm -- (Workers avec leur pare-feu) :**
Après avoir fait cet aparté sur le worker 1, je vais tout regrouper ici afin d'expliquer plusieurs choses. Dans un premier temps, expliquer pourquoi mon infrastructure ne possède ni DMZ publique, ni pare-feu dédié (Cloudflare, etc.). Ce choix s'explique par la simplicité de mon infrastructure ; n'étant pas une infrastructure gigantesque, il était plus simple et plus rapide de mettre en place un Swarm, donc un cluster avec différents nœuds. Chaque nœud assure sa propre sécurité : chaque VPS possède un pare-feu UFW dédié, ainsi que deux prisons Fail2ban, et est uniquement accessible par clé publique SSH avec un port dédié. De plus, la mise en place d'un cluster à plusieurs nœuds assure une haute disponibilité. J'ai aussi pris soin de faire varier les opérateurs de mes VPS ; ainsi, si OVH ou Océan Bleu rencontre un problème et que les machines de l'infrastructure tombent, il y aura toujours au minimum 1 VPS opérationnel pour assurer le bon fonctionnement des services.
 
Notons qu'un reverse proxy est également présent ; celui-ci me permet de mettre en place des microservices et une API gateway, afin de limiter le nombre de requêtes vers la base de données et ainsi protéger une composante vitale de l'infrastructure.
 
Les adresses IP sur mes machines sont les adresses IP publiques fournies par les opérateurs (OVH & Océan Bleu). Le manager 1 (91.134.137.125) héberge le serveur DNS qui résout vers woody.m1-3.ephec-ti.be. La particularité est que le serveur DNS possède un round robin, ainsi la charge est répartie équitablement entre les VPS, couplé à un health check bien sûr. Ce sujet sera davantage développé plus tard dans cette documentation.
 
***
 
### **Réseau overlay Web :**
Ici, nous avons fait le choix de créer des réseaux afin d'isoler et de protéger correctement les services. Dans notre infrastructure, nous voyons la présence d'un réseau « WEB » ; celui-ci sert de DMZ virtuelle. Pour éviter que le front-end ou une personne mal intentionnée ne communique avec la base de données, nous allons mettre en place une DMZ, donc une zone démilitarisée, qui servira de tampon. Seul le front-end sera accessible depuis Internet, et c'est l'API qui s'occupera de communiquer avec la base de données, car le front-end n'étant pas dans le même réseau n'y aura jamais accès directement. J'en viens donc à mon second point.
 
### **Réseau overlay dbnet :**
Ce réseau est un réseau isolé, inaccessible depuis Internet. Aucun port n'étant publié, la communication entre le front-end et la base de données n'est possible qu'à travers l'API. On évite ainsi que n'importe qui communique avec la base de données de n'importe quelle façon, et on isole les composants vitaux de notre infrastructure.
 
### 2.3. Identification et description des flux
 
| Source | Destination | Protocole | Port | Sens | Justification |
| :--- | :--- | :--- | :--- | :--- | :--- |
| Client | DNS — VPS1 | UDP | 53 | Entrant | Résolution du nom de domaine woody.m1-3.ephec-ti.be vers l'une des trois IP publiques (round robin) |
| Client | UFW — VPS (n'importe lequel) | TCP | 8081 | Entrant | Accès à l'application via le réseau overlay web en mode ingress Docker Swarm |
| UFW | Nginx — woody_reverse | TCP | 8081 | Entrant | Trafic filtré transmis au reverse proxy pour distribution vers les services |
| Nginx | woody_front | HTTP | 80 | Entrant/Sortant | Nginx redirige les requêtes de pages statiques vers le service front-end |
| Nginx | woody_api_* | HTTP | 5000 | Entrant/Sortant | Nginx redirige les requêtes API vers les microservices correspondants |
| woody_front | Client | HTTP | 80 | Sortant | Retour des fichiers statiques (HTML, CSS, JS) au navigateur client |
| woody_api_* | woody_redis | TCP | 6379 | Entrant/Sortant | Consultation du cache Redis avant toute requête base de données (réduction de charge) |
| woody_api_* | woody_db | TCP | 3306 | Entrant/Sortant | Requêtes SQL vers MySQL uniquement en cas de cache miss, via le réseau dbnet isolé |
| woody_api_* | woody_rabbitmq | TCP | 5672 | Sortant | Publication de messages dans la queue orders lors de la création d'une commande (AMQP) |
| woody_consumer | woody_rabbitmq | TCP | 5672 | Entrant | Consommation des messages de la queue orders pour traitement asynchrone |
| woody_consumer | woody_db | TCP | 3306 | Sortant | Mise à jour du statut de commande après traitement par le consumer |
| Administrateur | VPS (n'importe lequel) | SSH | 49153 | Entrant | Accès administrateur sécurisé par clé publique sur port non standard |
| Internet | woody_db | TCP | 3306 | Bloqué | Aucun port publié sur dbnet, UFW bloque tout accès direct à MySQL depuis l'extérieur |
| Internet | woody_redis | TCP | 6379 | Bloqué | Aucun port publié sur dbnet, Redis inaccessible depuis Internet |
| woody_front | woody_db | TCP | 3306 | Bloqué | Le front-end n'est pas rattaché au réseau dbnet, communication directe impossible |
 
### 2.4. Analyse des Flux
 
**Flux nécessaires et leur justification :**
 
Le flux DNS sur le port 53 est indispensable pour la résolution de noms. Sans lui, aucun client ne peut atteindre l'infrastructure par son nom de domaine. Le round robin associé répartit la charge entre les trois VPS.
 
Le flux entrant sur le port 8081 est le point d'entrée unique de l'application. Docker Swarm distribue ce trafic entre les nœuds disponibles via son mécanisme d'ingress, ce qui assure la répartition de charge au niveau conteneur.
 
Les flux entre les APIs et les services de données (Redis, MySQL, RabbitMQ) sont nécessaires au fonctionnement des microservices. Ils sont tous confinés au réseau dbnet, ce qui les rend invisibles depuis Internet.
 
Le flux SSH sur le port 49153 est nécessaire à l'administration des serveurs. L'utilisation d'un port non standard réduit l'exposition aux scans automatisés.
 
**Flux bloqués pour réduire la surface d'attaque :**
 
Tout accès direct à MySQL depuis Internet est bloqué par l'absence de publication de port et par les règles UFW. Un attaquant ayant connaissance de l'adresse IP d'un VPS ne peut pas tenter de connexion sur le port 3306.
 
La communication directe entre le front-end et la base de données est rendue impossible par la séparation en deux réseaux Docker distincts. Même si le conteneur woody_front est compromis, l'attaquant ne peut pas atteindre les données sans passer par l'API.
 
Le port de management RabbitMQ (15672) est actuellement publié, ce qui constitue un flux non justifié en production. Ce point est identifié comme une vulnérabilité dans l'analyse des risques.
 
**Intégrité et confidentialité des flux :**
 
Les accès SSH sont protégés par authentification par clé publique uniquement, sans possibilité de connexion par mot de passe. Le port utilisé est non standard pour limiter l'exposition.
 
Fail2ban surveille les tentatives de connexion répétées et bannit automatiquement les adresses IP suspectes sur l'ensemble des ports exposés.
 
---
 
## 3. Analyse de Sécurité
 
### 3.1. Identification des Biens
 
- **Base de données MySQL :** contient l'ensemble des produits et commandes de l'application. Sa perte ou sa compromission impacte directement l'activité de l'entreprise.
- **Serveur DNS :** assure la résolution des noms de domaine. Son indisponibilité rend l'ensemble de l'infrastructure inaccessible pour les clients.
- **Clés SSH :** permettent l'accès administrateur à chaque VPS. Leur compromission donnerait un accès complet aux serveurs.
- **Code source des services Docker :** contient la logique applicative, les configurations et potentiellement des informations sensibles. Une fuite permettrait de connaître les vulnérabilités de l'application.
- **Certificats TLS :** assurent le chiffrement des échanges entre le client et le reverse proxy. Leur compromission permettrait des attaques de type man-in-the-middle.
- **Images Docker (registry):** contiennent les services applicatifs déployés. Une image corrompue ou remplacée entraînerait un déploiement malveillant sur l'ensemble du cluster.
- **Nœuds VPS :** constituent le support physique de l'infrastructure. La perte d'un ou plusieurs nœuds impacte la disponibilité des services selon les replicas configurés.
### 3.2. Analyse de risques
 
| # | Bien | Vulnérabilité | Menace | Probabilité | Impact | Estimation du risque | Contre-mesure |
| --- | --- | --- | --- | --- | --- | --- | --- |
| 1 | Base de données | Défaillance du système de stockage | Perte de données | Moyenne | Fort | Elevé | Backup hors site |
| 2 | Base de données | Entrées utilisateurs non validées | Injections SQL | Moyen | Faible (pas d'information critique dans la DB) | Moyen | Sécurisation des champs d'input |
| 3 | Serveur | Accès non limité depuis le réseau interne | Intrusion dans le système | Moyenne | Fort | Elevé | Sécurisation des accès administrateur et ségrégation en VLANs |
| 4 | Port RabbitMQ 15672 | Port de management exposé publiquement | Accès non autorisé à l'interface d'administration | Moyenne | Fort | Elevé | Supprimer la publication du port 15672 ou restreindre l'accès par règle UFW à une IP d'administration uniquement |
| 5 | Serveur DNS | Point de défaillance unique sur VPS1 | Indisponibilité totale de l'infrastructure en cas de panne VPS1 | Faible | Fort | Elevé | Mettre en place un DNS secondaire sur un autre VPS |
| 6 | Accès SSH | Tentatives de connexion par force brute | Compromission des accès administrateur | Moyenne | Fort | Elevé | Fail2ban actif, authentification par clé publique uniquement, port non standard |
| 7 | Round robin DNS | Absence de health check au niveau DNS | Envoi de trafic vers un VPS hors service | Moyenne | Moyen | Moyen | Mettre en place un load balancer avec health check (HAProxy, Cloudflare) |
| 8 | Images Docker | Image corrompue ou remplacée dans le registry | Déploiement d'un service malveillant sur le cluster | Faible | Fort | Moyen | Vérification des signatures d'images, accès restreint au registry |
| 9 | Base de données | Instance unique sans réplication | Indisponibilité complète des données en cas de panne VPS3 | Moyenne | Fort | Elevé | Réplication MySQL sur un second nœud ou backup automatisé régulier |
 
### 3.3. Choix des contre-mesures et risques résiduels
 
**Sélection des contre-mesures :**
 
Dans le cadre d'une PME avec un budget limité, les contre-mesures suivantes ont été retenues comme prioritaires et réalisables sans coût supplémentaire significatif :
 
La fermeture du port 15672 de RabbitMQ est une mesure immédiate, sans coût, qui supprime une exposition inutile. Il suffit de retirer la publication du port dans le fichier docker-compose.yml ou d'ajouter une règle UFW restrictive.
 
Fail2ban avec deux prisons actives et l'authentification SSH par clé publique sont déjà en place. Ces mesures couvrent le risque de force brute sans coût supplémentaire.
 
La variation des opérateurs (OVH et Ocean Blue) est une contre-mesure contre les pannes d'infrastructure au niveau hébergeur, déjà mise en place.
 
Un backup de la base de données vers un emplacement hors site peut être mis en place via un simple script cron et un stockage externe (S3, FTP distant), ce qui reste accessible financièrement.
 
**Risques résiduels :**
 
Le round robin DNS sans health check reste un risque résiduel acceptable pour une PME. La mise en place d'un vrai load balancer avec health check représente un coût ou une complexité supplémentaire non justifiée à ce stade. En cas de panne d'un VPS, un tiers des utilisateurs sera impacté temporairement, mais le service reste disponible pour les deux tiers restants.
 
L'absence de réplication MySQL est un risque résiduel important mais accepté compte tenu de la nature du projet. Un backup régulier limite la perte de données sans nécessiter une architecture plus complexe.
 
L'absence de DNS secondaire est un risque résiduel lié à la simplicité de l'infrastructure. En cas de panne de VPS1, l'infrastructure reste opérationnelle mais inaccessible par nom de domaine.
 
---
 
## 4. Monitoring et maintenance
 
L'infrastructure utilise les outils suivants pour assurer la surveillance et la détection d'incidents :
 
**Fail2ban** surveille en temps réel les logs SSH et les logs applicatifs. En cas de tentatives répétées de connexion suspectes, l'adresse IP source est automatiquement bannie. Les règles sont configurées avec deux prisons actives couvrant SSH et les accès web.
 
**Docker Swarm health checks** sont configurés sur les services API. Chaque conteneur est interrogé toutes les 10 secondes sur l'endpoint `/api/ping`. Après 3 échecs consécutifs, Docker retire automatiquement le conteneur de la rotation et en redémarre un nouveau. Cela assure une auto-réparation sans intervention humaine.
 
**UFW** journalise les tentatives de connexion bloquées, ce qui permet de détecter des scans de ports ou des tentatives d'intrusion en consultant les logs système (`/var/log/ufw.log`).
 
Pour être alerté en cas de problème, un script de monitoring peut être mis en place via cron pour vérifier la disponibilité des endpoints exposés et envoyer un email en cas d'anomalie. Des outils comme UptimeRobot (gratuit) peuvent également surveiller la disponibilité externe de l'application.
 
Pour s'assurer que les contre-mesures restent fonctionnelles, un audit régulier des règles UFW, des prisons Fail2ban actives et des replicas Docker Swarm est nécessaire. La commande `docker service ls` permet de vérifier que tous les services tournent avec le bon nombre de replicas.
 
---
 
## 5. Continuité d'Activité et Reprise (BCP / DRP)
 
### 5.1. Plan de Continuité d'Activité (BCP)
 
La continuité d'activité repose principalement sur l'architecture multi-nœuds Docker Swarm. En cas de perte d'un ou deux workers, les services configurés avec plusieurs replicas continuent de fonctionner sur les nœuds restants. Docker Swarm détecte automatiquement les nœuds indisponibles et redistribue les conteneurs.
 
La variation des opérateurs hébergeurs (OVH pour VPS1 et VPS2, Ocean Blue pour VPS3) garantit qu'une panne d'infrastructure côté hébergeur n'affecte pas simultanément l'ensemble des nœuds. Au minimum un VPS restera opérationnel.
 
En cas de panne du VPS1 (manager), les workers continuent de faire tourner les services déjà déployés. En revanche, aucun nouveau déploiement ne peut être effectué sans manager actif. Il est recommandé de promouvoir un worker en manager de secours si VPS1 reste indisponible plus de quelques heures.
 
En cas de panne du VPS3, la base de données devient indisponible car elle est contrainte à ce nœud par une règle de placement. Les services front-end et reverse proxy continuent de fonctionner mais les requêtes API renvoient des erreurs. La priorité est alors de restaurer le nœud ou de relancer la base de données sur un autre nœud à partir du dernier backup.
 
### 5.2. Plan de Reprise après Sinistre (DRP)
 
- **Objectifs :**
  - **RTO (Recovery Time Objective) :** 4 heures. Ce délai correspond au temps nécessaire pour identifier l'incident, restaurer le ou les VPS impactés, redéployer la stack Docker Swarm et vérifier le bon fonctionnement des services. Ce délai est acceptable pour une PME dont l'activité n'est pas en temps réel critique.
  - **RPO (Recovery Point Objective) :** 24 heures. Les backups de la base de données sont effectués quotidiennement. En cas de sinistre, la perte maximale de données correspond à une journée d'activité. Ce seuil est jugé acceptable compte tenu de la nature des données (commandes, produits) et du volume d'activité de la PME.
- **Stratégie de sauvegarde :**
  Les backups de la base de données MySQL sont réalisés via un dump quotidien (`mysqldump`) déclenché par une tâche cron sur VPS3. Le fichier généré est chiffré et transféré vers un stockage externe hors site. Les images Docker sont versionnées sur le registry distant et ne nécessitent pas de backup local.
- **Procédure de reprise :**
  En cas d'attaque sur l'infrastructure (compromission d'un VPS, ransomware, déni de service) :
  1. Isoler immédiatement le ou les VPS compromis en révoquant les règles UFW ou en les éteignant depuis l'interface de l'hébergeur.
  2. Identifier la nature de l'attaque en consultant les logs UFW, Fail2ban et les logs Docker.
  3. Réinitialiser le VPS compromis depuis une image propre fournie par l'hébergeur.
  4. Réinstaller les dépendances (Docker, UFW, Fail2ban) et réappliquer les configurations de sécurité.
  5. Rejoindre le VPS au cluster Swarm via la commande `docker swarm join` avec le token du manager.
  6. Si la base de données est impactée, restaurer le dernier backup disponible via `mysql < backup.sql`.
  7. Vérifier que tous les services sont opérationnels avec `docker service ls` et tester les endpoints exposés.
  8. Changer toutes les clés SSH et mots de passe potentiellement compromis.
  9. Identifier la faille exploitée et appliquer les correctifs nécessaires avant de remettre le service en production.