<html>
<body>
<!--StartFragment--><html><head></head><body><pre><code class="language-md"># Analyse de sécurité

**Groupe :** 2Tm1-3  
**Composition du groupe :** Gaspard Munguia Coca  
**Date :** 02-05-2026

### Déclaration d'usage de l'IA

Dans le cadre de ce travail, une intelligence artificielle générative (Claude AI) a été utilisée de manière limitée afin de :

- corriger certaines fautes grammaticales
- améliorer la clarté rédactionnelle
- suggérer des reformulations techniques

L’ensemble du contenu technique, des choix d’architecture et des contre-mesures présentés dans ce document ont été relus, validés et adaptés manuellement.

Conversation utilisée :  
https://claude.ai/share/4f545bba-af89-4e21-9a93-b6ffb7b9396c

---

# 1. Présentation de l'infrastructure sécurisée

## 1.1. Schéma réseau

*(Insérer ici le schéma réseau final avec les flux et ports visibles)*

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

## 1.2. Justification du schéma

L’infrastructure de WoodyToys a été conçue en appliquant plusieurs principes fondamentaux de sécurité :

- segmentation réseau
- isolation des services critiques
- principe du moindre privilège
- réduction de la surface d’attaque
- limitation des services exposés publiquement

L’objectif est de limiter les impacts d’une compromission en empêchant un attaquant d’accéder directement aux composants critiques de l’infrastructure.

### Zone Internet (non fiable)

Internet est considéré comme une zone non fiable.

Tous les flux entrants sont filtrés avant d’atteindre les services internes.  
Seuls les services strictement nécessaires sont exposés publiquement :

- HTTPS (443)
- HTTP (80 → redirection HTTPS)
- SSH restreint (22)

Le domaine public utilisé est :

```text
woody.m1-3.ephec-ti.be
</code></pre><h3>DMZ logique – Réseau overlay "web"</h3><p>Une DMZ logique a été mise en place à l’aide des réseaux overlay Docker Swarm.</p><p>Cette zone contient :</p><ul><li><p>reverse proxy NGINX</p></li><li><p>frontend web</p></li><li><p>API publique</p></li></ul><p>Cette séparation permet :</p><ul><li><p>d’exposer uniquement les composants nécessaires</p></li><li><p>d’éviter un accès direct aux services critiques</p></li><li><p>de limiter les déplacements latéraux en cas de compromission</p></li></ul><p>Le reverse proxy agit comme point d’entrée unique vers l’application.</p><h3>Réseau interne – "dbnet"</h3><p>Les services critiques sont placés dans un réseau interne non exposé à Internet :</p><ul><li><p>MariaDB</p></li><li><p>Redis</p></li><li><p>RabbitMQ</p></li></ul><p>Aucun port de ces services n’est publié publiquement.</p><p>Les communications avec ces services sont uniquement autorisées depuis l’API applicative.</p><p>Cette isolation réduit fortement les risques :</p><ul><li><p>accès non autorisé à la base de données</p></li><li><p>fuite de données</p></li><li><p>exploitation directe de services internes</p></li></ul><h3>Cluster Docker Swarm</h3><p>L’infrastructure repose sur un cluster Docker Swarm réparti sur plusieurs VPS.</p><p>Le cluster permet :</p><ul><li><p>une meilleure résilience</p></li><li><p>le redémarrage automatique des services</p></li><li><p>la répartition des charges de travail</p></li></ul><p>Cependant, Docker Swarm n’est pas un mécanisme de sécurité en lui-même.<br>La sécurité repose principalement sur :</p><ul><li><p>la segmentation réseau</p></li><li><p>les pare-feux</p></li><li><p>le cloisonnement des containers</p></li><li><p>les restrictions d’accès</p></li></ul><p>Par ailleurs, l’absence de réplication complète de certains services critiques (notamment la base de données) limite la haute disponibilité réelle de l’infrastructure.</p><h3>Sécurisation des VPS</h3><p>Chaque VPS implémente plusieurs contre-mesures de sécurité.</p><h4>Pare-feu UFW</h4><p>Seuls les ports nécessaires sont autorisés :</p>
Port | Usage
-- | --
80/tcp | HTTP
443/tcp | HTTPS
22/tcp | SSH
2377/tcp | Docker Swarm management
7946/tcp/udp | Communication inter-nœuds
4789/udp | Overlay network VXLAN

<h3>Stratégie de sauvegarde</h3><ul><li><p>sauvegarde quotidienne de la base de données</p></li><li><p>stockage externe des backups</p></li><li><p>rotation des sauvegardes</p></li><li><p>vérification régulière de restauration</p></li></ul><h3>Procédure de reprise</h3><p>En cas d’incident majeur :</p><ol><li><p>isolation de la machine compromise</p></li><li><p>analyse des logs</p></li><li><p>suppression des containers compromis</p></li><li><p>restauration des sauvegardes</p></li><li><p>redéploiement des services Docker</p></li><li><p>rotation des mots de passe et secrets</p></li><li><p>validation du bon fonctionnement des services</p></li></ol><pre><code></code></pre></body></html><!--EndFragment-->
</body>
</html>