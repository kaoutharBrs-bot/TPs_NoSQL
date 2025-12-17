# TP3 NoSQL : Architecture et Mécanismes du Sharding MongoDB

## 1. Concepts Fondamentaux et Objectifs

### Définition du Sharding

Le **sharding** est un processus de partitionnement horizontal des données distribuées sur plusieurs serveurs. Son objectif principal est d’assurer la scalabilité (montée en charge) et de répartir équitablement la charge de travail au sein d'un cluster.

### Sharding vs Réplication

- **Sharding** : Vise la distribution des données pour augmenter la capacité de stockage et de traitement.
- **Réplication** : Vise la duplication des données pour garantir la haute disponibilité et la tolérance aux pannes.

---

## 2. Architecture d'un Cluster Shardé

Une infrastructure shardée repose sur trois composants essentiels :

- **Shards** : Unités de stockage effectif des segments de données.
- **Config Servers (CSRS)** : Gardiens des métadonnées du cluster (emplacement des chunks, clés, état des shards). Sans eux, le cluster devient totalement inutilisable.
- **Mongos (Routeur)** : Interface entre les clients et le cluster. Il réceptionne les requêtes et les redirige vers les shards appropriés.

---

## 3. Gestion et Distribution des Données

### La Clé de Sharding (Shard Key)

C’est l’attribut pivot utilisé pour répartir les documents entre les shards. Son choix est critique pour l'équilibre et les performances globales.

- **Critères d'une clé optimale** : Elle doit posséder une forte cardinalité (beaucoup de valeurs uniques), une distribution homogène et être présente dans la majorité des requêtes applicatives.
- **Le risque du "Hot Shard"** : Un mauvais choix de clé peut entraîner une surcharge d'un seul serveur (hotspot), particulièrement avec des clés monotones (comme des timestamps) qui concentrent toutes les écritures au même endroit.

### Chunks et Équilibrage

- **Chunk** : Segment représentant une plage de valeurs de la clé de sharding stocké sur un shard.
- **Splitting** : Division automatique d'un chunk en deux lorsqu'il atteint un seuil de taille défini.
- **Balancer** : Processus d'arrière-plan qui redistribue les chunks entre les shards pour corriger les déséquilibres de charge.

---

## 4. Stratégies et Mise en Œuvre

### Types de Sharding

- **Haché (Hashed Sharding)** : Idéal pour garantir une répartition uniforme des écritures et prévenir les hotspots.
- **Par plage (Range Sharding)** : Préférable pour optimiser les requêtes portant sur des intervalles de valeurs.
- **Par zone (Zone Sharding)** : Permet d'associer des données spécifiques à des shards géographiques ou matériels précis (SLA, localisation).

### Commandes Opérationnelles

| Action                     | Commande                                        |
| -------------------------- | ----------------------------------------------- |
| **Ajouter un shard**       | `sh.addShard("replicaSet/host:port")`           |
| **Activer sur une DB**     | `sh.enableSharding("nom_db")`                   |
| **Sharder une collection** | `sh.shardCollection("db.collection", {clé: 1})` |
| **Vérifier l'état**        | `sh.status()` ou `db.stats()`                   |

---

## 5. Performances et Résilience

- **Traitement des requêtes** : Pour les requêtes multi-shards, le routeur **mongos** diffuse la demande, agrège les réponses et renvoie le résultat final au client.
- **Disponibilité** : Si un shard devient indisponible, les données qu'il héberge sont inaccessibles, mais le reste du cluster peut continuer à fonctionner si la réplication est activée sur les autres shards.
- **Optimisation** : Pour des performances maximales, il est recommandé de choisir une clé pertinente, d'utiliser des index adaptés et de privilégier les requêtes ciblant un seul shard.
