# TP2 NoSQL : Architecture et Mise en Œuvre de la Réplication MongoDB

## Objectif du TP

L'objectif est d'appréhender les mécanismes de réplication au sein de MongoDB, d'analyser la résilience d'un cluster face aux pannes et de procéder à la configuration locale d'un **Replica Set**.

---

## 1. Fondamentaux des Systèmes Distribués

### Interaction entre les nœuds

Le bon fonctionnement du cluster repose sur un échange constant de messages entre les nœuds afin de synchroniser les données, monitorer l'état de santé de chaque membre et identifier immédiatement toute défaillance.

### Scénarios de défaillance

- **Indisponibilité d'un nœud secondaire** : Le nœud primaire (Primary) identifie l'absence de signal, marque le membre comme inactif et réorganise la distribution de la charge si nécessaire.
- **Indisponibilité du nœud primaire** : Un mécanisme d'élection automatique (basé sur des algorithmes de consensus comme Paxos ou Raft) est déclenché pour désigner un nouveau maître parmi les nœuds actifs.
- **Partition réseau (Split-brain)** : Pour éviter que deux groupes isolés n'élisent chacun un primaire (créant des incohérences), MongoDB impose que seule la partition disposant de la majorité stricte des nœuds puisse rester opérationnelle.

---

## 2. Fonctionnement de la Réplication MongoDB

### Modèle Primary / Secondary

Le système utilise une architecture de type maître/esclave :

- **Primary** : Unique point d'entrée pour toutes les opérations d'écriture.
- **Secondary** : Par défaut, les lectures sont dirigées vers le primaire pour garantir une cohérence forte des données.

### Processus de réplication asynchrone

La réplication s'effectue en trois étapes clés :

1. Le Primaire enregistre l'opération dans son journal (**log**).
2. Il confirme la réception (ACK) au client.
3. Il propage ensuite les modifications vers les nœuds secondaires.
   _Note : Ce délai induit que les secondaires peuvent temporairement présenter un retard de synchronisation._

### Accès aux données sur les secondaires

La lecture sur un nœud secondaire n'est possible qu'après l'activation de la commande `rs.secondaryOk()`. Attention, les données récupérées peuvent ne pas être les plus récentes.

---

## 3. Gestion des Élections et Résilience

- **En cas de chute du Primaire** : Les membres secondaires procèdent au vote. Si aucune majorité n'est atteinte, le cluster bascule en mode dégradé, interdisant toute écriture.
- **Rôle de l'Arbitre** : Il s'agit d'un nœud technique qui ne stocke aucune donnée. Sa fonction unique est de participer au vote pour garantir l'obtention d'une majorité lors d'une élection.

---

## 4. Guide de Déploiement d'un Replica Set Local

### Protocole d'installation

1. **Préparation du stockage** : Créez des répertoires distincts pour simuler différents disques (ex: `disque1/`, `disque2/`, `disque3/`).
2. **Lancement des instances** : Exécutez trois processus `mongod` sur des ports différents :

- `mongod --replSet monReplica --port 27018 --dbpath disque1`
- `mongod --replSet monReplica --port 27019 --dbpath disque2`
- `mongod --replSet monReplica --port 27020 --dbpath disque3`

3. **Initialisation** : Connectez-vous au premier nœud (`mongo --port 27018`) et lancez `rs.initiate()`.
4. **Configuration du cluster** : Intégrez les autres membres via les commandes `rs.add("localhost:27019")` et `rs.add("localhost:27020")`.

### Outils de diagnostic

- `rs.config()` : Affiche la configuration structurelle du cluster.
- `rs.status()` : Fournit l'état de santé du Replica Set en temps réel.
- `db.isMaster()` : Identifie si le nœud actuel est le Primaire.

---

## 5. Synthèse des Points Clés

- **Cohérence** : MongoDB privilégie la cohérence forte via le nœud Primaire.
- **Écritures** : Centralisées exclusivement sur le Primaire.
- **Disponibilité** : La majorité des nœuds est impérative pour maintenir un Primaire actif.
- **Performance vs Évolutivité** : Le Replica Set assure la haute disponibilité, tandis que le **sharding** est nécessaire pour la montée en charge (scalabilité horizontale).
- **Sécurité** : L'usage d'un arbitre est une solution efficace pour éviter les blocages lors des processus électoraux.
