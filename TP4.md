# TP4 - CouchDB et le Paradigme MapReduce

## 1. Introduction à CouchDB

Développée par la fondation Apache, **CouchDB** est une base de données NoSQL open-source conçue pour assurer la fiabilité de la synchronisation et de la réplication des données. Son architecture est de type **orientée documents**, utilisant nativement le format **JSON** pour le stockage.

---

## 2. Le Modèle Documentaire

À l'opposé du modèle relationnel (SQL), CouchDB privilégie la flexibilité grâce aux documents JSON. Chaque entrée est une entité autonome identifiée par une clé unique (`_id`).

- **Format JSON** : Stockage des données sous forme de paires clé-valeur lisibles.
- **Schéma Flexible** : Chaque document peut posséder sa propre structure interne.
- **Indépendance** : L'absence de liens rigides entre documents simplifie la distribution des données.

**Exemple de structure :**

```json
{
  "_id": "001",
  "name": "Alice",
  "age": 25,
  "city": "Paris"
}
```

---

## 3. Architecture et Principes de Fonctionnement

CouchDB s'appuie sur plusieurs piliers technologiques :

- **API RESTful** : Les interactions (création, lecture, suppression) s'effectuent via des requêtes HTTP (GET, POST, PUT, DELETE).
- **Réplication Maître-Maître** : Permet la synchronisation bidirectionnelle entre plusieurs instances.
- **Vues MapReduce** : Système utilisé pour générer des index et traiter des requêtes complexes.
- **Propriétés ACID** : Garanties au niveau de chaque document individuel.
- **Gestion des conflits** : Résolution automatique lors des phases de réplication.

---

## 4. MapReduce dans CouchDB

### 4.1 Concept Général

Le paradigme MapReduce divise le traitement de gros volumes de données en deux étapes distinctes :

1. **Phase Map** : Transforme les données d'entrée en paires clé-valeur de manière parallèle sur différents nœuds.
2. **Phase Reduce** : Agrège ces résultats intermédiaires selon une opération définie (somme, moyenne, etc.).

### 4.2 Application Pratique

Dans CouchDB, ces fonctions sont intégrées dans des "Design Documents" pour créer des vues indexées.

**Exemple de calcul de stock :**

- **Map** : Émet le nom du produit et sa quantité.

```javascript
function(doc) { emit(doc.produit, doc.quantite); }

```

- **Reduce** : Additionne les valeurs reçues.

```javascript
function(keys, values) { return sum(values); }

```

---

## 5. Interaction via l'API REST

CouchDB se manipule sans client spécifique, en utilisant de simples commandes `curl` :

| Action                  | Commande (Exemple)                                                   |
| ----------------------- | -------------------------------------------------------------------- |
| **Vérifier le serveur** | `curl -X GET http://localhost:5984/`                                 |
| **Créer une base**      | `curl -X PUT http://localhost:5984/nom_db`                           |
| **Ajouter un document** | `curl -X PUT http://localhost:5984/nom_db/id_doc -d '{"key":"val"}'` |
| **Insertion en masse**  | Utilisation du endpoint `_bulk_docs`                                 |

---

## 6. Déploiement avec Docker

L'utilisation de Docker permet de déployer une instance CouchDB instantanément :

```bash
docker run -d --name couchdb -p 5984:5984 \
-e COUCHDB_USER=admin -e COUCHDB_PASSWORD=password \
couchdb

```

L'interface de gestion graphique (Fauxton) est ensuite accessible sur : `http://localhost:5984/_utils/`.

---

# Exercice 1 : Calculs Matriciels avec MapReduce

## 1. Modélisation de la Matrice M

Pour traiter une matrice N \times N (type PageRank), chaque ligne est représentée par un document JSON :

```json
{
  "page": "P_i",
  "links": [
    { "target": "P_j1", "weight": 0.5 },
    { "target": "P_j2", "weight": 0.3 }
  ]
}
```

## 2. Calcul de la Norme d'un Vecteur

La norme est définie par : \|V\| = \sqrt{v_1^2 + v_2^2 + \dots + v_n^2}.

- **Map** : Pour chaque lien dans le document de la page P_i, on émet le carré du poids associé.
- **Reduce** : On calcule la somme de tous les carrés pour la page P_i, puis on applique la racine carrée au résultat final.

## 3. Produit Matrice M \times Vecteur W

Le calcul suit la formule : \phi*i = \sum*{j=1}^N M\_{ij} \cdot w_j.

- **Hypothèse** : Le vecteur W est chargé en mémoire et accessible par les fonctions.
- **Map** : Multiplie chaque poids M\_{ij} (extrait du document) par la composante correspondante w_j du vecteur W.
- **Reduce** : Effectue la somme de ces produits pour obtenir la valeur finale \phi_i associée à la page.

---

### Résumé des performances

L'utilisation de MapReduce permet de distribuer ces calculs intensifs sur plusieurs nœuds, rendant le traitement de matrices géantes extrêmement efficace grâce au parallélisme.
