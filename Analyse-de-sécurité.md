# Analyse de sécurité

**Groupe :** 2Tm1-3
**Composition du groupe :** Gaspard Munguia Coca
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

*Listez et décrivez tous les flux de données qui circulent dans l'architecture. Vous pouvez pour cela utiliser un tableau tel que celui ci-dessous.  
Une représentation des flux sous forme de flèches par dessus le schéma réseau est également nécessaire.*  

| Source           | Destination          | Protocole | Port     | Sens            | Justification            |
| :--------------- | :------------------- | :-------- | :------- | :-------------- | :----------------------- |
| [Ex: Client Web] | [DMZ - Web Server]   | HTTPS     | 443/tcp  | Entrant         | Accès utilisateur public |
| [Ex: Web Server] | [Zone Interne - App] | TCP       | 8080/tcp | Entrant/Sortant | Communication API        |
| ...              | ...                  | ...       | ...      | ...             | ...                      |
|                  |                      |           |          |                 |                          |
|                  |                      |           |          |                 |                          |
|                  |                      |           |          |                 |                          |
|                  |                      |           |          |                 |                          |
|                  |                      |           |          |                 |                          |
|                  |                      |           |          |                 |                          |
|                  |                      |           |          |                 |                          |

### 2.4. Analyse  des Flux

*Analysez ces flux sous l'angle de la sécurité.*

- *Quels flux sont nécessaires et pourquoi ?*
- *Quels flux ont été bloqués ou restreints pour réduire la surface d'attaque (principe du moindre privilège) ?*
- *Comment assurez-vous l'intégrité et la confidentialité de ces flux ?*

---

## 3. Analyse de Sécurité

### 3.1. Identification des Biens

*Listez les actifs critiques de l'infrastructure WoodyToys (serveurs, bases de données, données utilisateurs, code source, etc.), et expliquez brièvement en quoi ils sont importants à protéger*

- **Actif 1 :** [Nom/Description]
- **Actif 2 :** [Nom/Description]
- ...

### 3.2. Analyse de risques

*Pour chaque bien identifié, listez les vulnérabilités techniques et les menaces associées.  Evaluez ensuite le risque associé et proposez des contre-mesures adéquates.  Pour cela, complétez le tableau. N'hésitez pas à justifier vos choix en complément du tableau*.

| #   | Bien            | Vulnérabilité                             | Menace                    | Probabilité | Impact                                         | Estimation du risque | Contre-mesure                                                 |
| --- | --------------- | ----------------------------------------- | ------------------------- | ----------- | ---------------------------------------------- | -------------------- | ------------------------------------------------------------- |
| 1   | Base de données | Défaillance du système de stockage        | Perte de données          | Moyenne     | Fort                                           | Elevé                | Backup hors site                                              |
| 2   | Base de données | Entrées utilisateurs non validées         | Injections SQL            | Moyen       | Faible (pas d'information critique dans la DB) | Moyen                | Sécurisation des champs d'input                               |
| 3   | Serveur         | Accès non limité depuis le réseau interne | Intrusion dans le système | moyenne     | Fort                                           | Elevé                | Sécurisation des accès administrateur et ségrégation en VLANs |

### 3.3.  Choix des contre-mesures et risques résiduels

**Sélection des contre-mesures :**
*Sur base de vos risques priorisés et en tenant compte d'un budget limité (PME), choisissez, parmi les contre-mesures, celles qu'il est raisonnable de mettre en place.  

**Risques résiduels  :**
*Quels sont les risques qui ne seront pas couvert par des contre-mesures?  En quoi est-ce acceptable?

---

## 4. Monitoring et maintenance

*Quels outils et processus seront utilisés pour surveiller l'infrastructure ? Comment être prévenus en cas de problème? Comment s'assurer que les contre-mesures sont toujours fonctionnelles ?*

---

## 5. Continuité d'Activité et Reprise (BCP / DRP)

### 5.1. Plan de Continuité d'Activité (BCP)

*Comment l'entreprise maintient-elle ses opérations en cas de perturbations ?*

### 5.2. Plan de Reprise après Sinistre (DRP)

*Comment restaurer l'application et les données après un incident majeur ?*

- **Objectifs :**
  - **RTO (Recovery Time Objective) : *valeur + justification*
  - **RPO (Recovery Point Objective) : *valeur + justification*
- **Stratégie de sauvegarde :**
- **Procédure de reprise :** *Décrivez ce que vous feriez concrètement si l'application utilisée dans les TPs est victime d'une attaque.  Comment rétablir le service?*