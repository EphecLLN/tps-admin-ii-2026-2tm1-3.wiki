<html>
<body>
<!--StartFragment--><html><head></head><body><h1>TP-08 — WoodyToys : Haute disponibilité et optimisation des performances</h1>
<h2>Architecture</h2>
<p>Avant de commencer, voici l'arborescence du dossier de travail :</p>
<pre><code>woodytoys/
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
</code></pre>
<hr>
<h2>1. Quelle technologie se cache derrière chaque service ?</h2>

Service | Dossier | Technologie
-- | -- | --
api | api | Python 3.12 (Bookworm)
database | database | MySQL
front | front | Nginx 1.25.4
reverse-proxy | reverse-proxy | Nginx Alpine


<h3>Comportement du reverse proxy</h3>
<p>Le fichier <code>default.conf</code> définit les règles suivantes :</p>
<ul>
<li>Écoute sur le <strong>port 8080</strong></li>
<li><code>/api</code> → redirige vers le conteneur <strong>api</strong> sur le port 5000</li>
<li><code>/</code> → redirige vers le conteneur <strong>front</strong> sur le port 80</li>
<li>⚠️ Un <code>limit_rate 300k</code> est volontairement configuré pour simuler un trafic élevé (utilisé dans la partie optimisation du TP)</li>
</ul>
<hr>


