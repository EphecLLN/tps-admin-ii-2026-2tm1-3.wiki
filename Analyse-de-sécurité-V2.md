### Analyse de sécurité

**Groupe :** 2Tm1-3
**Composition du groupe :** Gaspard Munguia Coca et Vanroy Théo
**Date :** 02-05-2026


## Déclaration d'usage de l'IA

Dans le cadre de ce travail, une intelligence artificielle générative (Claude AI) a été utilisée de manière limitée afin de :

- corriger certaines fautes grammaticales
- améliorer la clarté rédactionnelle
- suggérer des reformulations techniques

L’ensemble du contenu technique, des choix d’architecture et des contre-mesures présentés dans ce document ont été relus, validés et adaptés manuellement.

Conversation utilisée :  
https://claude.ai/share/4f545bba-af89-4e21-9a93-b6ffb7b9396c

---

## 1. Présentation de l'infrastructure sécurisée

### 1.1. Schéma réseau

<img width="1137" height="1383" alt="Schéma analyse réseau V2" src="https://github.com/user-attachments/assets/7a480f9d-6207-4ab0-a583-88cb267c5155" />

L’infrastructure repose sur plusieurs VPS hébergeant un cluster Docker Swarm.  
Les services sont segmentés en plusieurs réseaux overlay afin de limiter les communications non nécessaires et réduire la surface d’attaque.

Les services exposés publiquement sont :

- Reverse proxy NGINX
- Frontend Web
- API

Les services critiques sont isolés dans un réseau interne :

- MariaDB
- Redis
- RabbitMQ

Les communications inter-services sont réalisées via des réseaux overlay Docker non exposés publiquement.

---

### 1.2. Justification du schéma

L’infrastructure de WoodyToys a été conçue en appliquant plusieurs principes fondamentaux de sécurité :

- segmentation réseau
- isolation des services critiques
- principe du moindre privilège
- réduction de la surface d’attaque
- limitation des services exposés publiquement

L’objectif est de limiter les impacts d’une compromission en empêchant un attaquant d’accéder directement aux composants critiques de l’infrastructure.

### Internet (zone non fiable)

Internet est considéré comme une zone non fiable.

Tous les flux entrants sont filtrés avant d’atteindre les services internes.  
Seuls les services strictement nécessaires sont exposés publiquement :

- HTTPS (443)
- HTTP (80 → redirection HTTPS)
- SSH restreint (22)

Le domaine public utilisé est :

`woody.m1-3.ephec-ti.be`

### DMZ logique – Réseau overlay "web"

Une DMZ logique a été mise en place à l’aide des réseaux overlay Docker Swarm.

Cette zone contient :

- reverse proxy NGINX
- frontend web
- API publique

Cette séparation permet :

- d’exposer uniquement les composants nécessaires
- d’éviter un accès direct aux services critiques
- de limiter les déplacements latéraux en cas de compromission

Le reverse proxy agit comme point d’entrée unique vers l’application.

### Réseau interne – "dbnet"

Les services critiques sont placés dans un réseau interne non exposé à Internet :

- MariaDB
- Redis
- RabbitMQ

Aucun port de ces services n’est publié publiquement.

Les communications avec ces services sont uniquement autorisées depuis l’API applicative.

Cette isolation réduit fortement les risques :

- accès non autorisé à la base de données
- fuite de données
- exploitation directe de services internes

### Cluster Docker Swarm

L’infrastructure repose sur un cluster Docker Swarm réparti sur plusieurs VPS.

Le cluster permet :

- une meilleure résilience
- le redémarrage automatique des services
- la répartition des charges de travail

Cependant, Docker Swarm n’est pas un mécanisme de sécurité en lui-même.  
La sécurité repose principalement sur :

- la segmentation réseau
- les pare-feux
- le cloisonnement des containers
- les restrictions d’accès

Par ailleurs, l’absence de réplication complète de certains services critiques (notamment la base de données) limite la haute disponibilité réelle de l’infrastructure.

### Sécurisation des VPS

Chaque VPS implémente plusieurs contre-mesures de sécurité.

#### Pare-feu UFW

Seuls les ports nécessaires sont autorisés :

| Port | Usage |
|---|---|
| 80/tcp | HTTP |
| 443/tcp | HTTPS |
| 22/tcp | SSH |
| 2377/tcp | Docker Swarm management |
| 7946/tcp/udp | Communication inter-nœuds |
| 4789/udp | Overlay network VXLAN |

Tout le reste est bloqué par défaut.

#### SSH sécurisé

Les accès administrateurs utilisent :

- authentification par clé publique uniquement
- désactivation de l’authentification par mot de passe
- restriction des utilisateurs autorisés

#### Fail2Ban

Fail2Ban permet de limiter :

- les attaques par brute force SSH
- certaines tentatives répétées sur les services web

### DNS

Le DNS répartit les requêtes entre plusieurs VPS via un mécanisme de round robin.

Cette solution améliore la répartition des connexions mais possède certaines limites :

- absence de vérification native de disponibilité
- dépendance au cache DNS des clients

---

### 2.3. Identification et description des flux

| Source | Destination | Protocole | Port | Sens | Justification |
|---|---|---|---|---|---|
| Client Internet | Reverse Proxy | HTTPS | 443/tcp | Entrant | Accès utilisateur |
| Reverse Proxy | Frontend | HTTP | 8080/tcp | Entrant/Sortant | Service web interne |
| Frontend | API | HTTP | 8080/tcp | Entrant/Sortant | Logique métier |
| API | MariaDB | TCP | 3306/tcp | Entrant/Sortant | Requêtes SQL |
| API | Redis | TCP | 6379/tcp | Entrant/Sortant | Cache |
| API | RabbitMQ | TCP | 5672/tcp | Entrant/Sortant | Messaging |
| Administrateur | VPS | SSH | 22/tcp | Entrant | Administration |
| Nœuds Swarm | Nœuds Swarm | TCP/UDP | 2377/7946/4789 | Entrant/Sortant | Orchestration Docker |
| VPS | DNS | UDP/TCP | 53 | Sortant | Résolution DNS |

---

### 2.4. Analyse des Flux

Tous les flux présents dans l’infrastructure sont nécessaires au fonctionnement de l’application.

Plusieurs mesures permettent de réduire la surface d’attaque :

- aucun accès direct Internet → base de données
- aucun accès public à Redis ou RabbitMQ
- API utilisée comme point de contrôle unique
- segmentation stricte des réseaux Docker

Les communications externes sont protégées par TLS via HTTPS.

Les flux internes entre containers utilisent des réseaux overlay Docker isolés non exposés publiquement.  
Dans un contexte PME et VPS privés, le chiffrement interne n’a pas été retenu afin de limiter la complexité opérationnelle.

---

## 3. Analyse de Sécurité

### 3.1. Identification des Biens

| Bien | Importance |
|---|---|
| Application web | Service principal |
| Base de données | Données critiques |
| VPS | Infrastructure d’hébergement |
| Code source | Logique applicative |
| Secrets et mots de passe | Accès aux services |
| Certificats TLS | Confidentialité des communications |
| Sauvegardes | Reprise après incident |
| DNS | Accessibilité du service |

---

### 3.2. Analyse de risques

| # | Bien | Vulnérabilité | Menace | Probabilité | Impact | Estimation du risque | Contre-mesure |
|---|---|---|---|---|---|---|---|
| 1 | Base de données | Exposition réseau | Accès non autorisé | Faible | Critique | Élevé | Isolation réseau |
| 2 | Application | Entrées non filtrées | SQL Injection | Moyen | Critique | Élevé | Validation des inputs |
| 3 | Application | Absence protections XSS | Vol session utilisateur | Moyen | Élevé | Élevé | Sanitization |
| 4 | VPS | SSH exposé | Brute force | Élevé | Moyen | Élevé | Clés SSH + Fail2Ban |
| 5 | Reverse proxy | Saturation réseau | DDoS | Moyen | Élevé | Élevé | Rate limiting |
| 6 | Secrets | Mauvais stockage | Compromission services | Moyen | Critique | Élevé | Docker secrets |
| 7 | Docker | Container compromis | Escalade privilèges | Faible | Critique | Moyen | Containers non privilégiés |
| 8 | DNS | Panne DNS | Indisponibilité | Faible | Élevé | Moyen | DNS secondaire |
| 9 | Certificats TLS | Expiration certificat | Interruption HTTPS | Moyen | Moyen | Moyen | Renouvellement automatique |
| 10 | Sauvegardes | Absence backup | Perte données | Faible | Critique | Élevé | Sauvegardes externalisées |

---

### 3.3. Choix des contre-mesures et risques résiduels

#### Sélection des contre-mesures

Les contre-mesures retenues dans le contexte d’une PME sont :

- segmentation réseau
- HTTPS/TLS
- reverse proxy
- UFW
- Fail2Ban
- isolation Docker
- sauvegardes régulières
- authentification SSH par clé
- limitation des ports exposés

#### Risques résiduels

Malgré les protections mises en place, certains risques subsistent :

- attaques DDoS importantes
- vulnérabilités zero-day
- erreurs humaines d’administration
- indisponibilité d’un fournisseur VPS
- compromission applicative inconnue

Ces risques sont considérés acceptables au regard du budget et des contraintes d’une PME.

---

## 4. Monitoring et maintenance

Le monitoring repose sur :

- logs Docker
- logs système Linux
- Fail2Ban
- supervision des ressources VPS
- surveillance des certificats TLS

Des outils comme Prometheus et Grafana pourraient être ajoutés afin d’améliorer la supervision.

Les mises à jour de sécurité doivent être appliquées régulièrement :

- système Debian
- images Docker
- dépendances applicatives
- certificats TLS

Une attention particulière doit être portée à l’interaction entre Docker et UFW, Docker pouvant contourner certaines règles iptables si mal configuré.

---

## 5. Continuité d'Activité et Reprise (BCP / DRP)

### 5.1. Plan de Continuité d'Activité (BCP)

L’infrastructure repose sur plusieurs VPS afin de limiter les interruptions de service.

Docker Swarm permet :

- le redémarrage automatique des containers
- une meilleure résilience des services

Des sauvegardes régulières sont effectuées afin de limiter les pertes de données.

---

### 5.2. Plan de Reprise après Sinistre (DRP)

#### Objectifs

| Objectif | Valeur |
|---|---|
| RTO | 2 heures |
| RPO | 24 heures |

#### Stratégie de sauvegarde

- sauvegarde quotidienne de la base de données
- stockage externe des backups
- rotation des sauvegardes
- vérification régulière de restauration

#### Procédure de reprise

En cas d’incident majeur :

1. isolation de la machine compromise
2. analyse des logs
3. suppression des containers compromis
4. restauration des sauvegardes
5. redéploiement des services Docker
6. rotation des mots de passe et secrets
7. validation du bon fonctionnement des services