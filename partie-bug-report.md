## 3. Analyse de Sécurité

### 3.1. Identification des Biens

| Bien | Importance |
|---|---|
| Application Web | Service principal utilisé par les clients |
| API Backend | Gestion de la logique métier |
| Base de données | Stockage des données critiques |
| Redis | Cache applicatif et amélioration des performances |
| RabbitMQ | Communication entre microservices |
| Reverse Proxy NGINX | Point d’entrée principal de l’infrastructure |
| VPS | Hébergement des services |
| Docker Swarm | Orchestration des containers |
| DNS | Accessibilité publique du service |
| Secrets / Credentials | Accès aux services internes |
| Certificats TLS | Confidentialité des communications |
| Sauvegardes | Restauration après incident |

---

### 3.2. Analyse de risques

| # | Bien | Vulnérabilité | Menace | Probabilité | Impact | Risque | Contre-mesure |
|---|---|---|---|---|---|---|---|
| 1 | Base de données | Exposition réseau | Accès non autorisé | Faible | Critique | Élevé | Isolation réseau |
| 2 | API | Entrées non filtrées | SQL Injection | Moyen | Critique | Élevé | Validation des inputs |
| 3 | Application Web | Protection XSS insuffisante | Vol de session | Moyen | Élevé | Élevé | Sanitization |
| 4 | VPS | SSH exposé | Brute force | Élevé | Moyen | Élevé | Clés SSH + Fail2Ban |
| 5 | Reverse Proxy | Exposition publique | DDoS | Moyen | Élevé | Élevé | Rate limiting |
| 6 | Docker | Container compromis | Escalade privilèges | Faible | Critique | Moyen | Containers non privilégiés |
| 7 | Redis | Mauvaise configuration | Accès cache non autorisé | Moyen | Moyen | Moyen | Isolation réseau |
| 8 | RabbitMQ | Port exposé | Interception messages | Faible | Élevé | Moyen | Aucun port public |
| 9 | DNS | Défaillance DNS | Indisponibilité | Faible | Élevé | Moyen | DNS secondaire |
| 10 | Secrets | Stockage insecure | Compromission services | Moyen | Critique | Élevé | Docker secrets |
| 11 | Certificats TLS | Expiration certificat | HTTPS indisponible | Moyen | Moyen | Moyen | Renouvellement automatique |
| 12 | Sauvegardes | Backup absent/corrompu | Perte de données | Faible | Critique | Élevé | Sauvegardes externalisées |
| 13 | Docker Swarm | Mauvaise configuration réseau | Mouvement latéral | Moyen | Élevé | Élevé | Segmentation overlay |
| 14 | API | Absence d’authentification | Abus API | Moyen | Élevé | Élevé | JWT / Auth API |
| 15 | Frontend | Dépendances vulnérables | Exécution code malveillant | Moyen | Moyen | Moyen | Mise à jour régulière |

---

### 3.3. Choix des contre-mesures et risques résiduels

#### Sélection des contre-mesures

Dans le contexte d’une PME, plusieurs contre-mesures ont été retenues afin d’obtenir un niveau de sécurité satisfaisant tout en conservant une infrastructure relativement simple à maintenir.

Les contre-mesures implémentées ou recommandées sont :

- segmentation réseau via Docker overlay
- isolation des services critiques
- reverse proxy NGINX
- HTTPS/TLS
- Fail2Ban
- pare-feu UFW
- authentification SSH par clé publique
- limitation des ports exposés
- sauvegardes régulières
- rotation des secrets
- validation des entrées utilisateurs
- limitation des privilèges Docker

L’infrastructure applique également le principe du moindre privilège :

- seuls les services nécessaires sont exposés
- la base de données est inaccessible depuis Internet
- Redis et RabbitMQ ne publient aucun port
- les communications sont limitées aux réseaux nécessaires

Une approche de type “Defense in Depth” est également utilisée grâce à plusieurs couches de protection :

- firewall
- segmentation réseau
- reverse proxy
- TLS
- isolation Docker
- Fail2Ban

---

#### Risques résiduels

Malgré les protections mises en place, certains risques restent présents :

- attaques DDoS importantes
- vulnérabilités zero-day
- erreurs humaines
- mauvaise configuration Docker
- indisponibilité fournisseur VPS
- compromission applicative inconnue

Ces risques sont considérés acceptables dans le contexte d’une PME disposant d’un budget limité.

---

## Security Issues Identified

### 1. Exposed SSH Service

#### Risk

Le service SSH reste exposé publiquement afin de permettre l’administration distante des VPS.

#### Impact

Un attaquant pourrait tenter des attaques par brute force ou exploiter une vulnérabilité SSH.

#### Countermeasures

- authentification par clé publique uniquement
- désactivation des mots de passe
- Fail2Ban
- restriction des utilisateurs autorisés

---

### 2. SQL Injection

#### Risk

Les entrées utilisateurs pourraient être utilisées pour injecter des requêtes SQL malveillantes.

#### Impact

- fuite de données
- corruption base de données
- suppression données

#### Countermeasures

- prepared statements
- validation des inputs
- ORM
- comptes SQL à privilèges limités

---

### 3. DDoS Attacks

#### Risk

Le reverse proxy étant exposé publiquement, il peut être ciblé par des attaques DDoS.

#### Impact

Indisponibilité du service.

#### Countermeasures

- rate limiting
- reverse proxy NGINX
- limitation connexions
- possibilité future d’utiliser Cloudflare

---

### 4. Secret Leakage

#### Risk

Les secrets pourraient être exposés via les fichiers `.env`.

#### Impact

Compromission complète des services.

#### Countermeasures

- Docker secrets
- permissions Linux strictes
- rotation des credentials

---

### 5. Container Compromise

#### Risk

Une compromission d’un container pourrait permettre des mouvements latéraux.

#### Impact

Compromission d’autres services internes.

#### Countermeasures

- isolation réseau
- containers non privilégiés
- limitation capacités Linux
- séparation des réseaux overlay

---

## 4. Monitoring et maintenance

### Monitoring

Le monitoring de l’infrastructure est essentiel afin de détecter rapidement les incidents de sécurité ou les problèmes de disponibilité.

Les outils recommandés sont :

- Prometheus
- Grafana
- Docker logs
- logs système Linux
- logs Fail2Ban

Les métriques importantes à surveiller :

- charge CPU
- utilisation mémoire
- espace disque
- crash containers
- tentatives SSH
- trafic réseau anormal

---

### Alertes

Des alertes doivent être configurées afin de prévenir rapidement les administrateurs :

- surcharge CPU
- indisponibilité service web
- container arrêté
- expiration certificat TLS
- tentative brute force
- espace disque faible

Les notifications peuvent être envoyées :

- par mail
- via Discord
- via Slack

---

### Maintenance

Une maintenance régulière est indispensable afin de maintenir la sécurité de l’infrastructure.

Les opérations principales sont :

- mises à jour Debian
- mises à jour Docker
- mises à jour images containers
- rotation des clés et mots de passe
- audit logs
- scans vulnérabilités

Une attention particulière doit être portée à Docker et UFW, Docker pouvant contourner certaines règles iptables si mal configuré.

---

## 5. Continuité d'Activité et Reprise (BCP / DRP)

### 5.1. Plan de Continuité d'Activité (BCP)

L’infrastructure repose sur plusieurs VPS afin de limiter les interruptions de service.

Docker Swarm permet :

- redémarrage automatique des containers
- meilleure résilience
- répartition des services

Des sauvegardes régulières sont également réalisées afin de limiter les pertes de données.

---

### 5.2. Plan de Reprise après Sinistre (DRP)

#### Objectifs

| Objectif | Valeur |
|---|---|
| RTO | 2 heures |
| RPO | 24 heures |

---

### Stratégie de sauvegarde

Les sauvegardes suivantes sont recommandées :

- backup quotidien base de données
- snapshots VPS hebdomadaires
- sauvegarde externalisée
- rotation des sauvegardes

Les sauvegardes doivent être testées régulièrement afin de vérifier leur validité.

---

### Procédure de reprise

En cas d’incident majeur :

1. isoler la machine compromise
2. analyser les logs
3. supprimer les containers compromis
4. restaurer les sauvegardes
5. redéployer les services Docker
6. changer les mots de passe et secrets
7. vérifier l’intégrité des services
8. remettre progressivement les services en ligne