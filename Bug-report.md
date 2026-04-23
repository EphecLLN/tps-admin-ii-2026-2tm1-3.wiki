# Bug Report — TP-05
 
## Titre de l'issue
Impossible de démarrer le conteneur nginx via Docker Compose — Erreur `host not found in upstream "php"` et certificat SSL révoqué
Rédigée par : Gaspard Munguia Coca 
 
---
 
## 1. Description du bug
 
**Contexte**
 
Dans le cadre du TP-05, nous devons déployer une infrastructure web complète composée de trois services : nginx (reverse proxy), PHP-FPM et MariaDB. Lors du déploiement via Docker Compose, le conteneur nginx échoue au démarrage en raison d'une dépendance non résolue vers le service `php`. De plus, le certificat SSL associé au serveur (91.134.137.125) est révoqué, rendant l'accès HTTPS impossible depuis un navigateur.
 
---
 
### Symptômes observés
 
#### Symptôme 1 : Erreur nginx — `host not found in upstream "php"`
 
**Résultat attendu :**
Le conteneur nginx démarre correctement et communique avec le service PHP-FPM via le réseau `dmz`.
 
**Résultat obtenu :**
 
```
nginx-1  | 2026/04/16 03:47:42 [emerg] 1#1: host not found in upstream "php" in /etc/nginx/nginx.conf:27
nginx-1  | nginx: [emerg] host not found in upstream "php" in /etc/nginx/nginx.conf:27
```
 
Le conteneur nginx tente de résoudre le nom d'hôte `php` avant que le conteneur PHP-FPM ne soit pleinement disponible sur le réseau Docker. La résolution DNS interne échoue.
 
---
 
#### Symptôme 2 : Certificat SSL révoqué (`NET::ERR_CERT_REVOKED`)
 
**Résultat attendu :**
L'accès à `https://91.134.137.125` affiche le site web sécurisé.
 
**Résultat obtenu :**
Chrome affiche une erreur bloquante :
 
```
NET::ERR_CERT_REVOKED
Votre connexion n'est pas privée
```
 
Le certificat SSL (Let's Encrypt ou auto-signé) monté dans le conteneur est expiré ou révoqué. L'accès HTTPS est impossible.
 
---
 
#### Symptôme 3 : Absence de droits sudo pour renouveler le certificat
 
**Résultat attendu :**
Pouvoir exécuter `certbot renew` pour renouveler le certificat.
 
**Résultat obtenu :**
 
```
userbasic is not in the sudoers file.
This incident has been reported to the administrator.
```
 
L'utilisateur `userbasic` ne dispose pas des privilèges nécessaires pour accéder à `/etc/letsencrypt/` ou relancer certbot.
 
---
 
## 2. Description du système
 
### Schéma réseau
 
```
                    Internet
                        |
                        v
    ┌───────────────────────────────────────────────┐
    │  VPS Debian 12 (91.134.137.125)               │
    │                                               │
    │  ┌─────────────────┐   ┌──────────────────┐   │
    │  │  Réseau: dmz    │   │  Réseau: db_net  │   │
    │  │  (bridge)       │   │  (bridge)        │   │
    │  └────────┬────────┘   └────────┬─────────┘   │
    │           │                     │             │
    │      ┌────┴─────┐          ┌────┴─────┐       │
    │      │  nginx   │          │  mariadb │       │
    │      │  :80     │          │  :3306   │       │
    │      │  :443    │          └──────────┘       │ 
    │      └────┬─────┘                             │
    │           │                                   │
    │      ┌────┴─────┐                             │
    │      │   php    │─────────────────────────────┤
    │      │(php-fpm) │  (connecté aux 2 réseaux)   │
    │      │  :9000   │                             │
    │      └──────────┘                             │
    └───────────────────────────────────────────────┘
```
 
---
 
### Logiciels et versions
 
| Composant      | Version  | Image               | Statut |
|----------------|----------|---------------------|--------|
| OS             | Debian 12 | —                  | OK     |
| Docker         | 27.x     | —                   | OK     |
| Docker Compose | 2.x      | —                   | OK     |
| Nginx          | latest   | `tp-05-nginx`       | ERREUR |
| PHP-FPM        | custom   | `tp-05-php`         | OK     |
| MariaDB        | 11.1     | `mariadb:11.1`      | OK     |
 
---
 
### Fichier `docker-compose.yaml`
 
```yaml
services:
  nginx:
    build: nginx
    ports:
      - "443:443"
      - "80:80"
    volumes:
      - ./html/:/var/www/html/
      - ./certificate/nginx-selfsigned.crt:/etc/ssl/certs/nginx-selfsigned.crt
      - ./certificate/nginx-selfsigned.key:/etc/ssl/private/nginx-selfsigned.key
      - /etc/letsencrypt:/etc/letsencrypt
    networks:
      - dmz
 
  mariadb:
    image: mariadb:11.1
    env_file:
      - db/root.env
      - db.env
    volumes:
      - ./db/sql/:/docker-entrypoint-initdb.d/
      - ./db/my-resolve.cnf:/etc/mysql/conf.d/my-resolve.cnf
      - ./data/mysql:/var/lib/mysql
    networks:
      - db_net
 
  php:
    build: php
    volumes:
      - ./html/:/var/www/html/
    env_file:
      - db.env
    networks:
      - dmz
      - db_net
 
networks:
  dmz:
  db_net:
```
 
---
 
## 3. Étapes pour reproduire le bug
 
### Prérequis
- VPS Debian 12 avec Docker installé
- Répertoire `~/TP/tp-05` initialisé
### Procédure
 
**1. Lancer l'infrastructure**
 
```bash
cd ~/TP/tp-05
docker compose up -d
```
 
Résultat : nginx démarre puis s'arrête immédiatement.
 
**2. Vérifier les logs nginx**
 
```bash
docker compose logs nginx
```
 
Résultat : ERREUR — `host not found in upstream "php"`
 
**3. Tenter d'accéder au site**
 
```
https://91.134.137.125
```
 
Résultat : ERREUR — `NET::ERR_CERT_REVOKED`
 
---
 
## 4. Observations
 
| Test | Résultat |
|------|----------|
| `docker compose up -d` (mariadb + php) | OK — Démarre correctement |
| `docker compose up -d` (nginx) | ERREUR — host not found |
| Accès HTTP `http://91.134.137.125` | Non testé |
| Accès HTTPS `https://91.134.137.125` | ERREUR — Certificat révoqué |
| `sudo certbot renew` | ERREUR — Pas de droits sudo |
 
---
 
## 5. Cause identifiée
 
**Bug 1 — Ordre de démarrage :** Le service `nginx` démarre avant que `php` soit prêt et enregistré sur le réseau Docker `dmz`. La directive `depends_on` est absente dans le `docker-compose.yaml`, ce qui provoque un échec de résolution DNS interne.
 
**Correction :**
```yaml
nginx:
  depends_on:
    - php
    - mariadb
```
 
**Bug 2 — Certificat SSL :** Le certificat monté dans le conteneur (`/etc/letsencrypt`) est révoqué ou expiré. Un renouvellement via `certbot renew --force-renewal` est nécessaire, mais requiert les droits `sudo` non accordés à l'utilisateur `userbasic`.
 
---
 
## 6. Fréquence
 
- [x] Se reproduit systématiquement (100%)
- [x] Affecte uniquement le service nginx
---
 
## 7. Impact
 
**Bloquant** — Le service web est inaccessible en HTTPS. Le conteneur nginx ne démarre pas de manière fiable sans l'ajout de `depends_on` et le renouvellement du certificat SSL.