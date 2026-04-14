# 📚 Wiki — Services Web, Sécurisation & Mail
> Documentation complète couvrant les TP5, TP6 et TP7  
> Pré-requis : VPS sécurisé (auth SSH), zone DNS configurée avec délégation
 
---
 
## 🔑 Avant de commencer — Configuration SSH pour l'interro
 
> **⚠️ À faire en tout premier dès le début de l'interro.**  
> Un compte dédié vous est fourni avec des accès limités à certaines commandes. Vous recevrez la clé privée correspondante en début d'épreuve.
 
### Contexte
 
Vous allez vous connecter au VPS via un **compte spécifique à l'interro**, configuré par les enseignants. Ce compte utilise une **authentification par clé SSH** (pas de mot de passe). Vous devez donc placer la clé privée reçue sur le PC EPHEC avant de pouvoir vous connecter.
 
---
 
### Étape 1 — Récupérer la clé privée
 
La clé privée vous sera transmise en début d'interro (fichier texte, clé USB, ou autre). Elle ressemble à ceci :
 
```
-----BEGIN OPENSSH PRIVATE KEY-----
b3BlbnNzaC1rZXktdjEAAAAA...
-----END OPENSSH PRIVATE KEY-----
```
 
Enregistrez-la dans un fichier, par exemple `interro_key`.
 
---
 
### Étape 2 — Placer la clé dans le bon répertoire
 
Ouvrez un terminal sur le PC EPHEC (PowerShell ou Git Bash sous Windows, terminal sous Linux/macOS).
 
```bash
# Créer le dossier .ssh s'il n'existe pas
mkdir -p ~/.ssh
 
# Copier la clé privée dans le dossier .ssh
cp /chemin/vers/interro_key ~/.ssh/interro_key
```
 
---
 
### Étape 3 — Corriger les permissions de la clé
 
SSH **refuse d'utiliser une clé privée** si ses permissions sont trop ouvertes. Il faut la rendre lisible uniquement par votre utilisateur.
 
**Sur Linux / macOS :**
```bash
chmod 600 ~/.ssh/interro_key
```
 
**Sur Windows (PowerShell) :**
```powershell
# Supprimer les permissions héritées et n'autoriser que l'utilisateur courant
icacls "$env:USERPROFILE\.ssh\interro_key" /inheritance:r /grant:r "$env:USERNAME:R"
```
 
---
 
### Étape 4 — Se connecter au VPS
 
```bash
ssh -i ~/.ssh/interro_key <nom_du_compte>@<IP_DU_VPS>
```
 
Remplacez :
- `<nom_du_compte>` par le nom du compte fourni (ex: `etudiant`, `interro`, etc.)
- `<IP_DU_VPS>` par l'adresse IP communiquée
 
Exemple :
```bash
ssh -i ~/.ssh/interro_key interro@51.178.xx.xx
```
 
> **💡** Si c'est la première connexion, SSH demande de confirmer l'empreinte du serveur. Tapez `yes` et appuyez sur Entrée.
 
---
 
### Étape 5 (optionnel) — Simplifier via `~/.ssh/config`
 
Pour éviter de retaper les options à chaque fois, créez ou éditez le fichier `~/.ssh/config` :
 
```
Host vps-interro
    HostName <IP_DU_VPS>
    User <nom_du_compte>
    IdentityFile ~/.ssh/interro_key
```
 
Vous pouvez ensuite vous connecter simplement avec :
 
```bash
ssh vps-interro
```
 
---
 
### Résumé rapide (checklist de début d'interro)
 
```
[ ] Récupérer la clé privée transmise par l'enseignant
[ ] Copier la clé dans ~/.ssh/interro_key
[ ] chmod 600 ~/.ssh/interro_key  (Linux/macOS)
    ou icacls ... (Windows PowerShell)
[ ] ssh -i ~/.ssh/interro_key <compte>@<IP_VPS>
[ ] Vérifier que la connexion fonctionne
```
 
---
 
## 📋 Table des matières
 
- [TP5 — Configuration du service web public](#tp5--configuration-du-service-web-public)
  - [1.1 Site web statique avec Nginx](#11-site-web-statique-avec-nginx)
  - [1.2 Virtual Hosting](#12-virtual-hosting)
  - [1.3 Logging personnalisé](#13-logging-personnalisé)
  - [2.1 Installation de MariaDB](#21-installation-de-mariadb)
  - [2.2 Premier script PHP](#22-premier-script-php)
  - [2.3 Connexion PHP ↔ Base de données](#23-connexion-php--base-de-données)
  - [2.4 Docker Compose](#24-docker-compose)
- [TP6 — Sécurisation du service web](#tp6--sécurisation-du-service-web)
  - [1. Infrastructure rappel TP5](#1-infrastructure--rappel-tp5)
  - [2. Sécurisation serveur (Hardening)](#2-sécurisation-serveur-hardening)
  - [3. Sécurisation des données](#3-sécurisation-des-données)
  - [4. HTTPS & Certificats TLS](#4-https--certificats-tls)
- [TP7 — Sécurisation du service mail](#tp7--sécurisation-du-service-mail)
  - [1. Mise en place du serveur mail](#1-mise-en-place-du-serveur-mail)
  - [2. Sécurisation du service mail](#2-sécurisation-du-service-mail)
 
---
 
# TP5 — Configuration du service web public
 
## Objectifs
- Configurer un ou plusieurs sites web sur un serveur Nginx
- Mettre en place une base de données pour un site web dynamique
- Relier une application PHP à une base de données MariaDB
- Orchestrer les containers avec Docker Compose
 
---
 
## 1.1 Site web statique avec Nginx
 
### Contexte
Nginx est un serveur web alternatif à Apache. Sa configuration est similaire mais utilise une syntaxe légèrement différente. Dans ce TP, on l'utilise via Docker.
 
### Étape 1 — Lancer un container Nginx de base
 
```bash
docker run --name web -p 80:80 -d nginx
```
 
Vérifiez que le site est accessible via `http://www.lx-y.ephec-ti.be` dans votre navigateur.  
Assurez-vous qu'un **record A** dans votre zone DNS pointe vers l'IP de votre VPS.
 
---
 
### Étape 2 — Créer un Dockerfile personnalisé
 
Dans un répertoire de travail (ex: `~/web/nginx/`), créez le fichier `Dockerfile` :
 
```dockerfile
FROM nginx:latest
 
# Copie de la configuration personnalisée
COPY nginx.conf /etc/nginx/nginx.conf
```
 
Créez ensuite le fichier de configuration `nginx.conf` :
 
```nginx
events {}
 
http {
    server {
        listen      80;
        server_name www.lx-y.ephec-ti.be;
        index       index.html;
        root        /var/www/html/www/;
    }
}
```
 
> **💡 Explication :**
> - `listen 80` → le serveur écoute sur le port 80 (HTTP)
> - `server_name` → nom de domaine associé à ce virtual host
> - `root` → chemin vers les fichiers HTML à servir
> - `index` → fichier à charger par défaut
 
---
 
### Étape 3 — Créer la page d'accueil
 
```bash
mkdir -p ~/web/html/www
```
 
Créez `~/web/html/www/index.html` :
 
```html
<!DOCTYPE html>
<html>
<head><title>Groupe LX-Y</title></head>
<body>
  <h1>Bienvenue sur le site du groupe LX-Y</h1>
  <p>Site web statique — TP5</p>
</body>
</html>
```
 
---
 
### Étape 4 — Construire et lancer le container
 
```bash
# Construire l'image
docker build -t web ./nginx/
 
# Lancer le container avec un bind mount sur le dossier HTML
docker run -p 80:80 --name web --rm \
  --mount type=bind,source=~/web/html,target=/var/www/html/ \
  -d web
```
 
> **💡 Bind mount :** le dossier `html` de votre VPS est monté dans le container. Toute modification locale est immédiatement visible sans reconstruire l'image.
 
---
 
## 1.2 Virtual Hosting
 
### Contexte
Le **Virtual Hosting** permet à un seul serveur Nginx de répondre à plusieurs noms de domaine différents. Nginx lit le champ `Host` de chaque requête HTTP pour décider quel `server {}` utiliser.
 
### Étape 1 — Ajouter un second virtual host dans nginx.conf
 
```nginx
events {}
 
http {
    # Virtual Host 1 : www
    server {
        listen      80;
        server_name www.lx-y.ephec-ti.be;
        index       index.html;
        root        /var/www/html/www/;
    }
 
    # Virtual Host 2 : blog
    server {
        listen      80;
        server_name blog.lx-y.ephec-ti.be;
        index       index.html;
        root        /var/www/html/blog/;
    }
}
```
 
---
 
### Étape 2 — Créer les fichiers du blog
 
```bash
mkdir -p ~/web/html/blog
```
 
Créez `~/web/html/blog/index.html` :
 
```html
<!DOCTYPE html>
<html>
<head><title>Blog — Groupe LX-Y</title></head>
<body>
  <h1>Blog du groupe LX-Y</h1>
</body>
</html>
```
 
---
 
### Étape 3 — Configurer le DNS
 
Dans votre zone DNS, ajoutez un **record CNAME** pour le blog :
 
```
blog.lx-y.ephec-ti.be.  IN  CNAME  www.lx-y.ephec-ti.be.
```
 
> **💡 CNAME vs A :** Un CNAME est un alias vers un autre nom de domaine. On l'utilise ici car le blog tourne sur le même VPS que www — si l'IP change, il suffit de modifier le record A de `www`.
 
---
 
### Vérification
 
Testez les deux URL dans votre navigateur :
- `http://www.lx-y.ephec-ti.be` → page d'accueil
- `http://blog.lx-y.ephec-ti.be` → page du blog
 
---
 
## 1.3 Logging personnalisé
 
### Contexte
Dans les containers Docker, les logs doivent être écrits sur `stdout`/`stderr` pour être centralisés par Docker. L'image Nginx officielle est déjà configurée pour cela.
 
Problème : par défaut, les logs ne précisent pas quel virtual host a reçu la requête.
 
### Solution — Définir un format de log personnalisé
 
Dans `nginx.conf`, ajoutez dans le contexte `http` :
 
```nginx
http {
    # Format de log personnalisé incluant le virtual host
    log_format log_per_virtualhost '[$host] $remote_addr [$time_local] $status '
                                   '"$request" $body_bytes_sent';
 
    # Utilisation du format personnalisé sur stdout
    access_log /dev/stdout log_per_virtualhost;
 
    server { ... }
    server { ... }
}
```
 
> **💡 Variables Nginx :**
> - `$host` → nom du virtual host ciblé
> - `$remote_addr` → IP du client
> - `$time_local` → timestamp de la requête
> - `$status` → code HTTP de la réponse (200, 404, etc.)
> - `$request` → ligne de la requête HTTP
> - `$body_bytes_sent` → taille de la réponse
 
### Vérification
 
```bash
docker logs -f web
```
 
Vous devriez voir des lignes du type :
```
[www.lx-y.ephec-ti.be] 1.2.3.4 [01/Jan/2025:10:00:00 +0000] 200 "GET / HTTP/1.1" 512
```
 
---
 
## 2.1 Installation de MariaDB
 
### Contexte
Un site dynamique nécessite une base de données. Nous utilisons **MariaDB** (fork communautaire de MySQL) via Docker.
 
### Étape 1 — Lancer un container MariaDB de test
 
```bash
docker run --name mariadbtest \
  -e MYSQL_ROOT_PASSWORD=mypass \
  --rm -d mariadb
```
 
> **💡 `-e` :** définit une variable d'environnement dans le container. Ici, c'est le mot de passe root de la base de données.
 
---
 
### Étape 2 — Installer le client MariaDB sur le VPS
 
```bash
sudo apt install mariadb-client
```
 
---
 
### Étape 3 — Se connecter à la base de données
 
Récupérez l'IP du container :
 
```bash
docker inspect mariadbtest | grep '"IPAddress"'
```
 
Connectez-vous :
 
```bash
mysql -h <IP_DU_CONTAINER> -u root -p
```
 
Entrez le mot de passe `mypass`. Vous devriez voir l'invite `MariaDB [(none)]>`.
 
Vérification rapide :
```sql
SHOW DATABASES;
```
 
---
 
### Étape 4 — Créer la base de données et insérer des données
 
Depuis le client MariaDB, créez la base :
 
```sql
CREATE DATABASE woodytoys;
```
 
Puis quittez (`exit`) et créez un fichier `woodytoys.sql` sur votre VPS :
 
```sql
USE woodytoys;
 
CREATE TABLE products (
  id           mediumint(8) unsigned NOT NULL AUTO_INCREMENT,
  product_name varchar(255) DEFAULT NULL,
  product_price varchar(255) DEFAULT NULL,
  PRIMARY KEY (id)
) AUTO_INCREMENT=1;
 
INSERT INTO products (product_name, product_price) VALUES
  ('Set de 100 cubes multicolores', '50'),
  ('Yoyo', '10'),
  ('Circuit de billes', '75'),
  ('Arc à flèches', '20'),
  ('Maison de poupées', '150');
```
 
Exécutez ce script :
 
```bash
mysql -h <IP_DU_CONTAINER> -u root -pmypass < woodytoys.sql
```
 
---
 
### Étape 5 — Vérifier les données
 
```bash
mysql -h <IP_DU_CONTAINER> -u root -p
```
 
```sql
USE woodytoys;
SHOW TABLES;
SELECT * FROM products;
```
 
---
 
## 2.2 Premier script PHP
 
### Contexte
Nginx ne peut pas exécuter PHP directement. Il délègue cette tâche à **PHP-FPM** (FastCGI Process Manager) via le protocole **FastCGI**. On utilise deux containers séparés :
- `web` → Nginx (reçoit les requêtes HTTP)
- `php` → PHP-FPM (exécute les scripts PHP)
 
```
Client → [Nginx:80] --FastCGI--> [PHP-FPM:9000]
```
 
---
 
### Étape 1 — Créer le Dockerfile PHP
 
Dans `~/web/php/Dockerfile` :
 
```dockerfile
FROM php:8.3-fpm
RUN docker-php-ext-install mysqli
```
 
> **💡 `mysqli`** est l'extension PHP nécessaire pour se connecter à MariaDB/MySQL.
 
Construire l'image :
 
```bash
docker build -t php ./php/
```
 
---
 
### Étape 2 — Créer un script PHP de test
 
Dans `~/web/html/www/products.php` :
 
```php
<?php phpinfo(); ?>
```
 
Ce script affiche simplement les informations de la configuration PHP.
 
---
 
### Étape 3 — Lancer le container PHP
 
```bash
docker run --name php --rm -d \
  --mount type=bind,source=~/web/html/www,target=/var/www/html/www \
  php
```
 
Récupérez son IP :
 
```bash
docker inspect php | grep '"IPAddress"'
```
 
---
 
### Étape 4 — Modifier la configuration Nginx
 
Dans `nginx.conf`, ajoutez un bloc `location` dans le virtual host `www` :
 
```nginx
server {
    listen      80;
    server_name www.lx-y.ephec-ti.be;
    index       index.html;
    root        /var/www/html/www/;
 
    # Transmission des fichiers .php à PHP-FPM
    location ~* \.php$ {
        fastcgi_pass            <IP_DU_CONTAINER_PHP>:9000;
        include                 fastcgi_params;
        fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
    }
}
```
 
---
 
### Étape 5 — Lancer le container Nginx
 
```bash
docker run -p 80:80 --name web --rm \
  --mount type=bind,source=~/web/html,target=/var/www/html/ \
  -d web
```
 
Testez en accédant à `http://www.lx-y.ephec-ti.be/products.php` → vous devriez voir la page `phpinfo()`.
 
> **🔍 Troubleshooting :** si ça ne fonctionne pas, consultez `docker logs web` et `docker logs php`.
 
---
 
## 2.3 Connexion PHP ↔ Base de données
 
### Remplacez le contenu de `products.php` :
 
```php
<html>
<style>
  table, th, td { padding: 10px; border: 1px solid black; border-collapse: collapse; }
</style>
<head><title>Catalogue WoodyToys</title></head>
<body>
<h1>Catalogue WoodyToys</h1>
 
<?php
$dbname = 'woodytoys';
$dbuser = 'root';
$dbpass = 'mypass';
$dbhost = '<IP_DU_CONTAINER_MARIADB>';
 
$connect = mysqli_connect($dbhost, $dbuser, $dbpass)
    or die("Impossible de se connecter à '$dbhost'");
 
mysqli_select_db($connect, $dbname)
    or die("Impossible d'ouvrir la base '$dbname'");
 
$result = mysqli_query($connect, "SELECT id, product_name, product_price FROM products");
?>
 
<table>
<tr>
  <th>Numéro de produit</th>
  <th>Descriptif</th>
  <th>Prix</th>
</tr>
<?php while ($row = mysqli_fetch_array($result)) { ?>
  <tr>
    <td><?= $row[0] ?></td>
    <td><?= $row[1] ?></td>
    <td><?= $row[2] ?> €</td>
  </tr>
<?php } ?>
</table>
</body>
</html>
```
 
Accédez à `http://www.lx-y.ephec-ti.be/products.php` → vous devriez voir le tableau des produits.
 
---
 
## 2.4 Docker Compose
 
### Contexte
**Docker Compose** permet de :
1. Démarrer tous les containers en une seule commande
2. Utiliser les **noms des services** comme noms DNS (plus besoin d'adresses IP codées en dur)
 
### Structure des fichiers
 
```
~/web/
├── docker-compose.yaml
├── nginx/
│   ├── Dockerfile
│   └── nginx.conf
├── php/
│   └── Dockerfile
├── html/
│   ├── www/
│   │   ├── index.html
│   │   └── products.php
│   └── blog/
│       └── index.html
└── db/
    └── woodytoys.sql
```
 
---
 
### Fichier `docker-compose.yaml`
 
```yaml
services:
  nginx:
    build: nginx
    ports:
      - "80:80"
    volumes:
      - ./html/:/var/www/html/
 
  mariadb:
    image: mariadb:11.1
    environment:
      MYSQL_ROOT_PASSWORD: mypass
    volumes:
      - ./db/:/docker-entrypoint-initdb.d/
 
  php:
    build: php
    volumes:
      - ./html/:/var/www/html/
```
 
> **💡 `docker-entrypoint-initdb.d/`** : MariaDB exécute automatiquement tous les fichiers `.sql` de ce répertoire au premier démarrage.
 
---
 
### Mettre à jour nginx.conf
 
Remplacez les IPs par les noms de services :
 
```nginx
# Dans le bloc location php :
fastcgi_pass php:9000;
```
 
### Mettre à jour products.php
 
```php
$dbhost = 'mariadb';  // nom du service Docker Compose
```
 
---
 
### Commandes Docker Compose
 
```bash
# Démarrer tous les services
docker compose up -d
 
# Voir les logs
docker compose logs -f
 
# Arrêter et supprimer les containers
docker compose down
 
# Reconstruire les images
docker compose build
```
 
---
 
# TP6 — Sécurisation du service web
 
## Objectifs
- Appliquer le hardening sur le serveur et les containers
- Isoler les composants réseau (DB, PHP, Nginx)
- Configurer un utilisateur DB avec le moindre privilège
- Mettre en place HTTPS avec un certificat auto-signé puis Let's Encrypt
 
---
 
## 1. Infrastructure — Rappel TP5
 
Architecture cible à la fin du TP5 :
 
```
Internet
    │
   [80]
    │
┌───▼────┐    FastCGI     ┌─────────┐
│  Nginx │ ─────────────► │  PHP    │
└────────┘                └────┬────┘
                               │ SQL
                          ┌────▼────┐
                          │ MariaDB │
                          └─────────┘
```
 
Référence de `compose.yaml` complet pour bien démarrer le TP6 :
 
```yaml
services:
  nginx:
    build: nginx
    ports:
      - "80:80"
    volumes:
      - ./html/:/var/www/html/
 
  mariadb:
    image: mariadb:11.1
    env_file:
      - db/root.env
      - db.env
    volumes:
      - ./db/sql/:/docker-entrypoint-initdb.d/
 
  php:
    build: php
    volumes:
      - ./html/:/var/www/html/
    env_file:
      - db.env
```
 
Fichiers d'environnement :
 
**`db/root.env`** :
```env
MARIADB_ROOT_PASSWORD=VotreMotDePasseRoot
```
 
**`db.env`** :
```env
MARIADB_HOST=mariadb
MARIADB_DATABASE=woodytoys
```
 
---
 
## 2. Sécurisation serveur (Hardening)
 
### Checklist
 
| Élément | Action |
|---|---|
| VPS | Authentification SSH par clé, fail2ban actif (cf. TP3) |
| Docker Engine | Vérifier la version avec `docker --version`, mettre à jour si nécessaire |
| Images Docker | Utiliser des images officielles, éviter le tag `latest` |
| Ports exposés | Seul le port 80 (et plus tard 443) doit être public |
 
### Vérifier les ports ouverts
 
```bash
# Sur le VPS
sudo netstat -tlnp
# ou
sudo nmap -sT localhost
 
# Vérifier les containers exposés
docker ps --format "table {{.Names}}\t{{.Ports}}"
```
 
> **✅ Résultat attendu :** seul `0.0.0.0:80` doit être exposé. Les containers `php` et `mariadb` ne doivent pas avoir de ports publiés.
 
---
 
## 3. Sécurisation des données
 
### 3.1 Isolation réseau de la base de données
 
#### Pourquoi ?
Si Nginx est compromis, l'attaquant ne doit pas pouvoir atteindre directement MariaDB.
 
#### Architecture cible
 
```
┌─────────────── réseau dmz ────────────────┐
│  [nginx] ◄──────────────► [php]           │
└────────────────────────────────────────────┘
                                │
              ┌─────────────── réseau db_net ──────────┐
              │  [php] ◄──────────────► [mariadb]      │
              └───────────────────────────────────────────┘
```
 
Nginx et MariaDB ne partagent **aucun réseau commun**.
 
#### Modifier `docker-compose.yaml`
 
```yaml
services:
  nginx:
    build: nginx
    ports:
      - "80:80"
    volumes:
      - ./html/:/var/www/html/
    networks:
      - dmz
 
  php:
    build: php
    volumes:
      - ./html/:/var/www/html/
    env_file:
      - db.env
    networks:
      - dmz
      - db_net
 
  mariadb:
    image: mariadb:11.1
    env_file:
      - db/root.env
      - db.env
    volumes:
      - ./db/sql/:/docker-entrypoint-initdb.d/
    networks:
      - db_net
 
networks:
  dmz:
  db_net:
```
 
#### Vérifier l'isolation
 
```bash
# Tester que nginx peut joindre php (doit fonctionner)
docker exec nginx ping php
 
# Tester que php peut joindre mariadb (doit fonctionner)
docker exec php ping mariadb
 
# Tester que nginx NE PEUT PAS joindre mariadb (doit échouer)
docker exec nginx ping mariadb
```
 
---
 
### 3.2 Utilisateur DB avec moindre privilège
 
#### Pourquoi ?
L'application web n'a besoin que de **lire** la table `products`. Lui donner les droits `root` est une faille de sécurité majeure.
 
#### Créer l'utilisateur dans le script SQL `woodytoys.sql`
 
Ajoutez à la fin de votre fichier SQL :
 
```sql
-- Activer la résolution de noms (nécessaire pour utiliser le nom du container)
-- (voir config MariaDB plus bas)
 
-- Créer l'utilisateur applicatif
CREATE USER 'wt-user'@'php' IDENTIFIED BY 'wt-pwd';
 
-- Accorder uniquement le SELECT sur la base woodytoys
GRANT SELECT ON `woodytoys`.* TO 'wt-user'@'php';
```
 
> **💡 `'wt-user'@'php'`** : l'utilisateur ne peut se connecter que depuis le container nommé `php`. Toute connexion depuis ailleurs est refusée.
 
---
 
#### Activer la résolution de noms dans MariaDB
 
Par défaut, MariaDB résout les noms en IP. Il faut l'activer pour utiliser les noms de containers.
 
Créez `db/my-resolve.cnf` :
 
```ini
[mariadb]
disable-skip-name-resolve=1
```
 
Montez ce fichier dans le container via `docker-compose.yaml` :
 
```yaml
  mariadb:
    image: mariadb:11.1
    ...
    volumes:
      - ./db/sql/:/docker-entrypoint-initdb.d/
      - ./db/my-resolve.cnf:/etc/mysql/conf.d/my-resolve.cnf
```
 
---
 
#### Mettre à jour `db.env`
 
```env
MARIADB_HOST=mariadb
MARIADB_DATABASE=woodytoys
MARIADB_USER=wt-user
MARIADB_PASSWORD=wt-pwd
```
 
#### Mettre à jour `products.php`
 
```php
$dbname = getenv('MARIADB_DATABASE');
$dbhost = getenv('MARIADB_HOST');
$dbuser = getenv('MARIADB_USER');
$dbpass = getenv('MARIADB_PASSWORD');
```
 
---
 
### 3.3 Backup de la base de données
 
#### Ajouter un volume persistant
 
```yaml
  mariadb:
    ...
    volumes:
      - mariadb_data:/var/lib/mysql
      - ./db/sql/:/docker-entrypoint-initdb.d/
      - ./db/my-resolve.cnf:/etc/mysql/conf.d/my-resolve.cnf
 
volumes:
  mariadb_data:
```
 
> **💡** Sans volume, les données sont perdues si le container est supprimé. Le volume `mariadb_data` persiste sur le VPS.
 
#### Effectuer un dump (backup)
 
```bash
docker exec mariadb mariadb-dump \
  --all-databases \
  -uroot \
  -p"$MARIADB_ROOT_PASSWORD" \
  > /home/user/backup/all-databases.sql
```
 
#### Automatiser avec un cron job
 
```bash
crontab -e
```
 
Ajoutez une ligne pour un backup quotidien à 2h du matin :
 
```cron
0 2 * * * docker exec mariadb mariadb-dump --all-databases -uroot -pmypass | gzip > /home/user/backup/db-$(date +\%Y\%m\%d).sql.gz
```
 
---
 
## 4. HTTPS & Certificats TLS
 
### 4.1 Certificat auto-signé
 
#### Contexte
Un certificat TLS permet de chiffrer les communications (HTTP → HTTPS). Un certificat auto-signé est généré par vous-même : il chiffre les données, mais les navigateurs l'afficheront comme "non fiable" car il n'est pas signé par une autorité reconnue.
 
#### Générer le certificat avec OpenSSL
 
```bash
mkdir -p ~/web/nginx/certificate
 
# Étape 1 & 2 : Générer la clé privée ET la demande de certificat (CSR)
sudo openssl req -nodes -newkey rsa:4096 \
  -keyout ~/web/nginx/certificate/nginx-selfsigned.key \
  -out ~/web/nginx/certificate/nginx-selfsigned.csr
```
 
Remplissez les informations demandées. Le champ **Common Name** doit être `www.lx-y.ephec-ti.be`.
 
```bash
# Étape 3 : Auto-signer le certificat (valide 365 jours)
sudo openssl x509 -signkey ~/web/nginx/certificate/nginx-selfsigned.key \
  -in ~/web/nginx/certificate/nginx-selfsigned.csr \
  -req -days 365 \
  -out ~/web/nginx/certificate/nginx-selfsigned.crt
```
 
Vérifier le certificat :
 
```bash
openssl x509 -noout -text -in ~/web/nginx/certificate/nginx-selfsigned.crt
```
 
> **💡** Le champ `Issuer` est identique au champ `Subject` → c'est la signature d'un certificat auto-signé.
 
---
 
#### Configurer Nginx pour HTTPS
 
Mettez à jour `nginx.conf` :
 
```nginx
events {}
 
http {
    log_format log_per_virtualhost '[$host] $remote_addr [$time_local] $status '
                                   '"$request" $body_bytes_sent';
    access_log /dev/stdout log_per_virtualhost;
 
    # Redirection HTTP → HTTPS
    server {
        listen 80;
        server_name www.lx-y.ephec-ti.be;
        return 301 https://$host$request_uri;
    }
 
    # Virtual Host www en HTTPS
    server {
        listen 443 ssl;
        server_name www.lx-y.ephec-ti.be;
        index index.html;
        root  /var/www/html/www/;
 
        ssl_certificate     /etc/ssl/certs/nginx-selfsigned.crt;
        ssl_certificate_key /etc/ssl/private/nginx-selfsigned.key;
 
        location ~* \.php$ {
            fastcgi_pass php:9000;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }
    }
 
    # Virtual Host blog
    server {
        listen 80;
        server_name blog.lx-y.ephec-ti.be;
        index index.html;
        root  /var/www/html/blog/;
    }
}
```
 
Montez les certificats dans le `Dockerfile` ou via un volume :
 
```yaml
  nginx:
    build: nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./html/:/var/www/html/
      - ./nginx/certificate/nginx-selfsigned.crt:/etc/ssl/certs/nginx-selfsigned.crt
      - ./nginx/certificate/nginx-selfsigned.key:/etc/ssl/private/nginx-selfsigned.key
```
 
> **⚠️ Pourquoi le navigateur affiche un avertissement ?**  
> Le certificat est signé par votre propre clé, pas par une autorité reconnue (CA). Les navigateurs maintiennent une liste de CA de confiance. Comme vous n'en faites pas partie, ils ne peuvent pas vérifier l'authenticité de votre certificat.
 
---
 
### 4.2 Certificat Let's Encrypt (signé par une CA reconnue)
 
#### Contexte
**Let's Encrypt** est une autorité de certification gratuite et automatisée. L'outil **Certbot** dialogue avec Let's Encrypt via le protocole **ACME** pour obtenir et renouveler des certificats.
 
#### Processus ACME (challenge HTTP-01)
 
```
1. Certbot envoie une demande de certificat à Let's Encrypt
2. Let's Encrypt renvoie un token unique
3. Certbot place ce token sur une URL de votre serveur web
4. Let's Encrypt vérifie que l'URL est accessible (preuve de contrôle du domaine)
5. Let's Encrypt signe et envoie le certificat
```
 
---
 
#### Installer Certbot dans le container Nginx
 
Ajoutez dans le `Dockerfile` de Nginx :
 
```dockerfile
FROM nginx:latest
RUN apt-get update && apt-get install -y certbot python3-certbot-nginx
COPY nginx.conf /etc/nginx/nginx.conf
```
 
---
 
#### Obtenir le certificat
 
```bash
# Entrer dans le container nginx
docker compose exec nginx bash
 
# Lancer certbot
certbot --nginx -d www.lx-y.ephec-ti.be
```
 
Certbot va :
1. Modifier automatiquement `nginx.conf` pour le HTTPS
2. Placer les certificats dans `/etc/letsencrypt/live/www.lx-y.ephec-ti.be/`
 
Examiner les logs pour comprendre le processus :
 
```bash
cat /var/log/letsencrypt/letsencrypt.log
```
 
---
 
#### Rendre les certificats persistants
 
Montez `/etc/letsencrypt` sur un volume :
 
```yaml
  nginx:
    build: nginx
    ports:
      - "80:80"
      - "443:443"
    volumes:
      - ./html/:/var/www/html/
      - ./letsencrypt/:/etc/letsencrypt/
```
 
---
 
### 4.3 Certificat Wildcard (pour tout le domaine)
 
#### Contexte
Un certificat **wildcard** (`*.lx-y.ephec-ti.be`) couvre tous les sous-domaines : `www`, `blog`, `mail`, etc. Il nécessite un challenge DNS (pas HTTP) car il prouve le contrôle sur le domaine entier.
 
#### Obtenir le certificat wildcard
 
```bash
# Dans le container nginx
certbot certonly \
  --manual \
  --preferred-challenges=dns \
  --email votre@email.com \
  --agree-tos \
  -d *.lx-y.ephec-ti.be
```
 
Certbot va s'interrompre et demander d'ajouter un record TXT dans votre zone DNS :
 
```
Veuillez créer un DNS TXT record :
_acme-challenge.lx-y.ephec-ti.be  IN  TXT  "TOKEN_FOURNI_PAR_CERTBOT"
```
 
---
 
#### Ajouter le record TXT dans la zone DNS
 
Dans votre fichier de zone :
 
```
_acme-challenge.lx-y.ephec-ti.be.  IN  TXT  "votre_token_ici"
```
 
Vérifiez la propagation DNS avant de continuer :
 
```bash
dig TXT _acme-challenge.lx-y.ephec-ti.be
```
 
Quand le token apparaît, appuyez sur Entrée dans Certbot pour continuer.
 
---
 
#### Configurer Nginx avec le certificat wildcard
 
```nginx
events {}
 
http {
    # Certificats définis globalement (wildcard)
    ssl_certificate     /etc/letsencrypt/live/lx-y.ephec-ti.be/fullchain.pem;
    ssl_certificate_key /etc/letsencrypt/live/lx-y.ephec-ti.be/privkey.pem;
 
    # Redirection HTTP → HTTPS (www)
    server {
        listen 80;
        server_name www.lx-y.ephec-ti.be;
        return 301 https://$host$request_uri;
    }
 
    # Virtual Host www (HTTPS)
    server {
        listen 443 ssl;
        server_name www.lx-y.ephec-ti.be;
        root  /var/www/html/www/;
        index index.html;
 
        location ~* \.php$ {
            fastcgi_pass php:9000;
            include fastcgi_params;
            fastcgi_param SCRIPT_FILENAME $document_root$fastcgi_script_name;
        }
    }
 
    # Redirection HTTP → HTTPS (blog)
    server {
        listen 80;
        server_name blog.lx-y.ephec-ti.be;
        return 301 https://$host$request_uri;
    }
 
    # Virtual Host blog (HTTPS)
    server {
        listen 443 ssl;
        server_name blog.lx-y.ephec-ti.be;
        root  /var/www/html/blog/;
        index index.html;
    }
}
```
 
---
 
#### Renouveler un certificat
 
```bash
docker compose exec nginx certbot renew
```
 
#### Révoquer un certificat
 
```bash
docker compose exec nginx certbot revoke \
  --cert-name www.lx-y.ephec-ti.be \
  --reason keycompromise
```
 
---
 
# TP7 — Sécurisation du service mail
 
## Objectifs
- Mettre en place un serveur mail avec `docker-mailserver`
- Configurer le chiffrement TLS
- Mettre en place SPF, DKIM et DMARC pour l'authentification du domaine
- Activer le filtrage anti-spam avec SpamAssassin
 
---
 
## 1. Mise en place du serveur mail
 
### 1.1 Configuration DNS préalable
 
Avant de démarrer le container, configurez votre zone DNS :
 
**Record MX** (serveur de mail du domaine) :
```
lx-y.ephec-ti.be.  IN  MX  10  mail.lx-y.ephec-ti.be.
```
 
**Record A** (IP du serveur mail) :
```
mail.lx-y.ephec-ti.be.  IN  A  <IP_DU_VPS>
```
 
**Record PTR** (reverse DNS) :  
Contactez M. Van den Schrieck par email avec :
- Le nom souhaité : `mail.lx-y.ephec-ti.be`
- L'IP du VPS
- Le nom DNS actuel (`vps-xxx.vps.ovh.net`)
 
> **💡 Pourquoi le PTR ?** Quand votre serveur envoie un mail, le serveur destinataire vérifie que l'IP correspond bien au nom de domaine annoncé. Sans PTR correct, votre mail sera rejeté ou marqué comme spam.
 
---
 
### 1.2 Télécharger les fichiers de configuration
 
```bash
mkdir -p ~/mail && cd ~/mail
 
DMS_GITHUB_URL="https://raw.githubusercontent.com/docker-mailserver/docker-mailserver/master"
wget "${DMS_GITHUB_URL}/compose.yaml"
wget "${DMS_GITHUB_URL}/mailserver.env"
```
 
---
 
### 1.3 Modifier `compose.yaml`
 
```yaml
services:
  mailserver:
    image: ghcr.io/docker-mailserver/docker-mailserver:latest
    hostname: mail.lx-y.ephec-ti.be    # ← Adapter ici
    env_file: mailserver.env
    ports:
      - "25:25"
      - "465:465"
      - "587:587"
      - "993:993"
    volumes:
      - ./docker-data/dms/mail-data/:/var/mail/
      - ./docker-data/dms/mail-state/:/var/mail-state/
      - ./docker-data/dms/mail-logs/:/var/log/mail/
      - ./docker-data/dms/config/:/tmp/docker-mailserver/
      - /etc/letsencrypt:/etc/letsencrypt:ro    # ← Certificats Let's Encrypt
      - /etc/localtime:/etc/localtime:ro
```
 
---
 
### 1.4 Configurer `mailserver.env`
 
Modifiez la variable SSL :
 
```env
SSL_TYPE=letsencrypt
```
 
---
 
### 1.5 Certificat TLS pour le serveur mail
 
Si le certificat wildcard du TP6 est sur le même VPS, il sera disponible automatiquement via le volume `/etc/letsencrypt`.
 
Sinon, générez un certificat spécifique :
 
```bash
certbot certonly --nginx -d mail.lx-y.ephec-ti.be
```
 
---
 
### 1.6 Démarrer le serveur et créer des utilisateurs
 
```bash
# Démarrer le serveur
docker compose up -d
 
# Créer deux utilisateurs (dans les 2 premières minutes)
docker exec -it <NOM_CONTAINER> setup email add alice@lx-y.ephec-ti.be
docker exec -it <NOM_CONTAINER> setup email add bob@lx-y.ephec-ti.be
 
# Créer l'alias postmaster (obligatoire)
docker exec -it <NOM_CONTAINER> setup alias add postmaster@lx-y.ephec-ti.be alice@lx-y.ephec-ti.be
```
 
---
 
### 1.7 Configurer un client mail (Thunderbird)
 
| Champ | Valeur |
|---|---|
| Serveur entrant (IMAP) | `mail.lx-y.ephec-ti.be` port `993` (SSL/TLS) |
| Serveur sortant (SMTP) | `mail.lx-y.ephec-ti.be` port `587` (STARTTLS) |
| Authentification | Mot de passe normal |
 
---
 
### 1.8 Tests à effectuer
 
| Test | Procédure |
|---|---|
| Mail interne | Envoyer un mail de `alice@` vers `bob@` |
| Mail entrant | Envoyer depuis Gmail vers `alice@lx-y.ephec-ti.be` |
| Mail sortant | Envoyer depuis `alice@lx-y.ephec-ti.be` vers Gmail |
 
Surveiller les logs :
```bash
docker compose logs -f mailserver
```
 
> **⚠️** Sans SPF/DKIM configurés, les mails sortants peuvent être rejetés ou marqués spam. Vérifiez aussi le dossier "Indésirables" du destinataire.
 
---
 
### 1.9 Explorer le serveur mail
 
```bash
docker exec -it <NOM_CONTAINER> bash
```
 
Questions utiles à explorer :
- Comment sont gérés les utilisateurs ? (`/tmp/docker-mailserver/postfix-accounts.cf`)
- Quel format de mailbox est utilisé ? (Maildir → un fichier par mail)
 
---
 
## 2. Sécurisation du service mail
 
### 2.1 Chiffrement TLS
 
#### Analyser avec Wireshark
 
Lancez une capture sur votre poste avant d'envoyer un mail. Observez :
 
- **Envoi (SMTP)** : port `587` avec STARTTLS → TLS **explicite**
- **Réception (IMAP)** : port `993` avec SSL/TLS dès la connexion → TLS **implicite**
 
> **💡 Différence :**
> - **TLS implicite** : connexion chiffrée dès le début (port 993, 465)
> - **TLS explicite (STARTTLS)** : connexion en clair, puis upgrade vers TLS (port 587)
> - STARTTLS est moins sécurisé car sujet à des attaques de downgrade
 
#### Chiffrement de bout en bout (optionnel)
 
Pour chiffrer les mails de l'émetteur au destinataire (pas seulement entre serveurs) :
 
**Option 1 — PGP** : via le plugin Enigmail ou la fonction intégrée de Thunderbird  
**Option 2 — S/MIME** : via un certificat de client mail
 
---
 
### 2.2 Authentification du domaine
 
#### Vérifier avec MXToolbox
 
Rendez-vous sur [MXToolbox SuperTool](https://mxtoolbox.com/SuperTool.aspx) et lancez le test "Email Health" sur votre domaine.
 
---
 
#### SPF — Sender Policy Framework
 
**Rôle :** annonce dans le DNS quels serveurs sont autorisés à envoyer des mails pour votre domaine.
 
Ajoutez ce record TXT dans votre zone DNS :
 
```
lx-y.ephec-ti.be.  IN  TXT  "v=spf1 mx -all"
```
 
> **💡 Signification :**
> - `v=spf1` → version SPF
> - `mx` → les serveurs listés dans les records MX sont autorisés
> - `-all` → tout autre serveur doit être **rejeté**
 
**Vérification :**
 
```bash
dig TXT lx-y.ephec-ti.be
```
 
Ou via MXToolbox → "SPF Record Lookup".
 
---
 
#### DKIM — DomainKeys Identified Mail
 
**Rôle :** le serveur mail **signe** chaque mail avec une clé privée. Le destinataire vérifie la signature via la clé publique publiée dans le DNS.
 
```
Mail sortant → [Signature DKIM avec clé privée] → Destinataire
Destinataire → [Requête DNS pour la clé publique] → Vérification signature
```
 
**Générer les clés DKIM :**
 
```bash
docker exec -it <NOM_CONTAINER> setup config dkim
```
 
Les fichiers sont créés dans `./docker-data/dms/config/opendkim/keys/`.
 
**Récupérer le record DNS à ajouter :**
 
```bash
cat ./docker-data/dms/config/opendkim/keys/lx-y.ephec-ti.be/mail.txt
```
 
Copiez ce contenu dans votre zone DNS (record TXT).
 
**Redémarrer le serveur :**
 
```bash
docker compose down && docker compose up -d
```
 
**Vérifications :**
 
```bash
# Vérifier le record DNS
dig TXT mail._domainkey.lx-y.ephec-ti.be
 
# Vérifier la signature dans les en-têtes d'un mail reçu
# (cherchez "DKIM-Signature" dans les en-têtes)
```
 
Tester sur [DKIM Validator](https://dkimvalidator.com/) : le site vous donne une adresse d'envoi, et analyse la signature.
 
---
 
#### DMARC — Domain-based Message Authentication, Reporting & Conformance
 
**Rôle :** indique aux autres serveurs quoi faire en cas d'échec SPF ou DKIM.
 
Utilisez le [générateur DMARC de MXToolbox](https://mxtoolbox.com/DMARCRecordGenerator.aspx) ou saisissez manuellement :
 
```
_dmarc.lx-y.ephec-ti.be.  IN  TXT  "v=DMARC1; p=quarantine; rua=mailto:postmaster@lx-y.ephec-ti.be"
```
 
> **💡 Options de politique (`p=`) :**
> - `none` → surveillance uniquement, aucune action
> - `quarantine` → marquer comme spam les mails suspects
> - `reject` → rejeter les mails suspects
 
**Vérification :**
 
MXToolbox → "DMARC Lookup" sur votre domaine.
 
---
 
### 2.3 Filtrage anti-spam avec SpamAssassin
 
#### Activer SpamAssassin
 
Dans `mailserver.env`, modifiez :
 
```env
ENABLE_SPAMASSASSIN=1
```
 
Redémarrez :
 
```bash
docker compose down && docker compose up -d
```
 
#### Tester le filtrage
 
Envoyez un mail à une adresse de votre domaine. Dans les en-têtes du mail reçu, cherchez :
 
```
X-Spam-Level: *
X-Spam-Status: No, score=1.5
```
 
Pour tester avec un mail "volontairement suspect", envoyez un mail contenant le texte [GTUBE](https://spamassassin.apache.org/gtube/) :
 
```
XJS*C4JDBQADN1.NSBN3*2IDNEN*GTUBE-STANDARD-ANTI-UBE-TEST-EMAIL*C.34X
```
 
Ce texte est reconnu par SpamAssassin comme un spam de test.
 
---
 
## Récapitulatif de l'infrastructure finale
 
```
Internet
    │
    ├── [80/443] ──► Nginx (www + blog)
    │                   │ FastCGI
    │                   ├──► PHP-FPM
    │                   │       │ SQL
    │                   │    MariaDB (réseau isolé)
    │
    ├── [25/587] ──► Postfix (SMTP entrant/sortant)
    ├── [993]    ──► Dovecot (IMAP)
    │
    └── DNS
         ├── A     www → IP_VPS
         ├── A     mail → IP_VPS
         ├── CNAME blog → www
         ├── MX    @ → mail
         ├── TXT   SPF
         ├── TXT   DKIM (_domainkey)
         └── TXT   DMARC (_dmarc)
```
 
---
 
## 🔗 Ressources utiles
 
| Outil | Usage | Lien |
|---|---|---|
| MXToolbox SuperTool | Vérification DNS, mail, HTTPS | https://mxtoolbox.com |
| DKIM Validator | Validation de signature DKIM | https://dkimvalidator.com |
| Let's Encrypt | Autorité de certification gratuite | https://letsencrypt.org |
| docker-mailserver | Documentation complète | https://docker-mailserver.github.io/docker-mailserver/latest |
| Digital Ocean Nginx | Introduction à Nginx | https://www.digitalocean.com/community/tutorials |
 