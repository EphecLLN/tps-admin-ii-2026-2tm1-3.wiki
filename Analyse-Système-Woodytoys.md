# TP-08 — WoodyToys : Haute disponibilité et optimisation des performances
 
## Architecture
 
Avant de commencer, voici l'arborescence du dossier de travail :
 
```
woodytoys/
├── README.md
├── libs
│   └── woody_business
│       ├── main.py
│       └── setup.py
└── services
    ├── api
    │   ├── Dockerfile
    │   ├── main.py
    │   ├── requirements.txt
    │   └── woody.py
    ├── build_push.sh
    ├── database
    │   ├── Dockerfile
    │   ├── custom.cnf
    │   └── sql-scripts
    │       └── init.sql
    ├── docker-compose.yml
    ├── front
    │   ├── 5mo.jpg
    │   ├── Dockerfile
    │   └── index.html
    └── reverse-proxy
        ├── Dockerfile
        └── default.conf
```
 
---
 
## 1. Quelle technologie se cache derrière chaque service ?
 
| Service | Dossier | Technologie |
|---------|---------|-------------|
| api | api | Python 3.12 (Bookworm) |
| database | database | MySQL |
| front | front | Nginx 1.25.4 |
| reverse-proxy | reverse-proxy | Nginx Alpine |
 
---
 
## 2. Flux de données
 
Voici les flux de données entre les différents services de l'application :
 
| De | Vers | Protocole | Description |
|----|------|-----------|-------------|
| Utilisateur | reverse-proxy | HTTP (port 80) | L'utilisateur accède au site |
| reverse-proxy | front | HTTP (port 80) | Redirection vers les pages statiques |
| reverse-proxy | api | HTTP (port 5000) | Redirection des requêtes `/api` |
| api | database | MySQL (port 3306) | L'API interroge la base de données |
 
### Comportement du reverse proxy
 
Le fichier `default.conf` définit les règles suivantes :
 
- Écoute sur le **port 8080**
- `/api` → redirige vers le conteneur **api** sur le port 5000
- `/` → redirige vers le conteneur **front** sur le port 80
- ⚠️ Un `limit_rate 300k` est volontairement configuré pour simuler un trafic élevé (utilisé dans la partie optimisation du TP)
---