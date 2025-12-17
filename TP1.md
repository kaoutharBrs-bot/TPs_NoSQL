Voici une version reformulée, optimisée et élégamment structurée de votre TP. Elle utilise une syntaxe Markdown propre, idéale pour un rendu professionnel dans l'aperçu de **VS Code**.

---

# TP1 NoSQL : Maîtriser Redis

> **Introduction aux Structures de Données et Applications Pratiques**

---

## 1. Introduction à Redis

**Redis** (REmote DIctionary Server) se distingue comme un **magasin de structures de données en mémoire** ultra-performant. Contrairement aux bases de données SQL traditionnelles reposant sur des tables rigides, Redis utilise un modèle **Clé-Valeur** flexible, privilégiant la vitesse et la faible latence.

### Cas d'utilisation types :

- **Mise en cache** : Réduction drastique de la charge serveur.
- **Gestion de sessions** : Stockage rapide des états utilisateurs.
- **Temps réel** : Idéal pour les chats, les notifications et le streaming.

---

## 2. Le Modèle Clé-Valeur

Le cœur de Redis repose sur la simplicité : une clé unique pointe vers une valeur. Ce mécanisme permet d'atteindre des performances Records en évitant les jointures coûteuses.

### Exemples de commandes fondamentales :

| Action          | Commande                 | Description                                  |
| --------------- | ------------------------ | -------------------------------------------- |
| **Créer**       | `SET session:123 "data"` | Stocke une valeur pour une clé donnée.       |
| **Lire**        | `GET session:123`        | Récupère la valeur associée.                 |
| **Supprimer**   | `DEL session:123`        | Efface la paire clé-valeur.                  |
| **Incrémenter** | `INCR compteur`          | Ajoute +1 à une valeur numérique (ex: vues). |

---

## 3. Structures de Données Avancées

Redis dépasse le simple stockage de texte grâce à ses types de données spécialisés :

### A. Listes (`Lists`)

Séquences ordonnées de chaînes de caractères. Parfait pour les files d'attente (FIFO).

- **LPUSH / RPUSH** : Ajout à gauche ou à droite.
- **LPOP / RPOP** : Extraction du premier ou dernier élément.

### B. Ensembles (`Sets`)

Collections d'éléments **uniques** non ordonnés.

- **SADD** : Ajoute un membre (ignore les doublons).
- **SISMEMBER** : Vérifie la présence d'un élément.

### C. Hachages (`Hashes`)

Idéal pour stocker des **objets** (ex: profil utilisateur).

- `HSET user:1001 name "Alice" age "25"`
- `HGET user:1001 name`

### D. Ensembles Ordonnés (`Sorted Sets`)

Chaque élément est lié à un **score**, permettant un classement automatique.

- `ZADD leaderboard 500 "Player1"`
- **Usage** : Tableaux de scores, systèmes de priorité.

---

## 4. Modèle Publish/Subscribe (Pub/Sub)

Redis facilite la communication asynchrone entre services via un système de canaux.

- **Émetteurs (Publishers)** : Envoient des messages sur un canal sans savoir qui écoute.
- **Abonnés (Subscribers)** : Écoutent un ou plusieurs canaux pour réagir instantanément.

**Exemple :**

```redis
# L'abonné écoute :
SUBSCRIBE alertes_meteo

# L'éditeur diffuse :
PUBLISH alertes_meteo "Orage prévu à 14h"

```

---

## 5. Synthèse : Avantages et Points de Vigilance

### Points Forts

1. **Vitesse** : Opérations en microsecondes (tout est en RAM).
2. **Polyvalence** : Structures adaptées à chaque problème métier.
3. **Simplicité** : API intuitive et facile à intégrer.

### Points de Vigilance

- **Volatilité** : Par défaut, les données sont en mémoire. Utilisez **RDB** (instantanés) ou **AOF** (journalisation) pour la persistance sur disque.
- **RAM** : La capacité est limitée par la mémoire physique disponible sur le serveur.

---

## Conclusion

Redis est un outil indispensable de l'écosystème NoSQL. Que ce soit pour accélérer une application existante ou construire des fonctionnalités temps réel complexes, sa flexibilité en fait un allié de choix pour les développeurs modernes.

---

_Souhaitez-vous que je génère quelques exercices pratiques basés sur ces commandes pour compléter votre TP ?_
