#  BookStore API

API RESTful de gestion de livres construite avec **ASP.NET Core (.NET 10)** et **MongoDB**.

---

##  Table des matières

- [Présentation](#-présentation)
- [Technologies utilisées](#-technologies-utilisées)
- [Prérequis](#-prérequis)
- [Installation](#-installation)
- [Configuration](#-configuration)
- [Lancement](#-lancement)
- [Endpoints de l'API](#-endpoints-de-lapi)
- [Modèle de données](#-modèle-de-données)
- [Structure du projet](#-structure-du-projet)
- [Documentation interactive](#-documentation-interactive)
- [Exemples de requêtes](#-exemples-de-requêtes)

---

##  Présentation

**BookStore API** est une API web RESTful permettant de gérer un catalogue de livres. Elle offre les opérations CRUD complètes (Créer, Lire, Mettre à jour, Supprimer) sur une collection de livres stockée dans une base de données MongoDB.

---

## 🛠 Technologies utilisées

| Technologie | Version | Description |
|---|---|---|
| **ASP.NET Core** | .NET 10.0 | Framework web backend |
| **MongoDB** | — | Base de données NoSQL |
| **MongoDB.Driver** | 3.7.0 | Driver C# officiel pour MongoDB |
| **Microsoft.AspNetCore.OpenApi** | 10.0.0 | Génération de la spécification OpenAPI |
| **NSwag.AspNetCore** | 14.6.3 | Interface Swagger UI interactive |

---

##  Prérequis

Avant de commencer, assurez-vous d'avoir installé :

- [.NET 10 SDK](https://dotnet.microsoft.com/download/dotnet/10.0)
- [MongoDB](https://www.mongodb.com/try/download/community) (en local ou via [MongoDB Atlas](https://www.mongodb.com/atlas))

Vérifiez vos installations :

```bash
dotnet --version    # Doit afficher 10.x.x
mongod --version    # Vérifie que MongoDB est installé
```

---

##  Installation

1. **Cloner le dépôt**

```bash
git clone <url-du-depot>
cd BookStoreApi
```

2. **Restaurer les dépendances**

```bash
dotnet restore
```

---

## ⚙ Configuration

La configuration de la base de données se trouve dans le fichier `appsettings.json` :

```json
{
  "BookStoreDatabase": {
    "ConnectionString": "mongodb://localhost:27017",
    "DatabaseName": "BookStore",
    "BooksCollectionName": "Books"
  }
}
```

| Paramètre | Description | Valeur par défaut |
|---|---|---|
| `ConnectionString` | Chaîne de connexion MongoDB | `mongodb://localhost:27017` |
| `DatabaseName` | Nom de la base de données | `BookStore` |
| `BooksCollectionName` | Nom de la collection de livres | `Books` |

> ** Astuce** : Pour utiliser MongoDB Atlas, remplacez la `ConnectionString` par votre URI de connexion Atlas.

---

## Lancement

1. **Assurez-vous que MongoDB est en cours d'exécution** sur `localhost:27017`

2. **Démarrez l'application**

```bash
dotnet run
```

3. **Accédez à l'API**

| Ressource | URL |
|---|---|
| API (HTTP) | `http://localhost:5065` |
| API (HTTPS) | `https://localhost:7104` |
| Swagger UI | `http://localhost:5065/swagger` |
| Spécification OpenAPI | `http://localhost:5065/openapi/v1.json` |

---

## Endpoints de l'API

L'API expose les endpoints suivants sous le préfixe `/api/Books` :

| Méthode | Endpoint | Description | Corps de la requête |
|---|---|---|---|
| `GET` | `/api/Books` | Récupérer tous les livres | — |
| `GET` | `/api/Books/{id}` | Récupérer un livre par son ID | — |
| `POST` | `/api/Books` | Créer un nouveau livre | `Book` (JSON) |
| `PUT` | `/api/Books/{id}` | Mettre à jour un livre existant | `Book` (JSON) |
| `DELETE` | `/api/Books/{id}` | Supprimer un livre | — |

> ** Note** : Le paramètre `{id}` doit être un ObjectId MongoDB valide (24 caractères hexadécimaux).

---

##  Modèle de données

### Book

| Champ | Type | Description | Requis |
|---|---|---|---|
| `Id` | `string` | Identifiant unique MongoDB (ObjectId) | Auto-généré |
| `Name` | `string` | Nom / titre du livre | ✅ Oui |
| `Price` | `decimal` | Prix du livre | ✅ Oui |
| `Category` | `string` | Catégorie du livre | ✅ Oui |
| `Author` | `string` | Auteur du livre | ✅ Oui |

**Exemple JSON :**

```json
{
  "Name": "Le Petit Prince",
  "Price": 12.99,
  "Category": "Fiction",
  "Author": "Antoine de Saint-Exupéry"
}
```

---

## 🏗 Structure du projet

```
BookStoreApi/
├── Controllers/
│   └── BooksController.cs          # Contrôleur REST pour les livres
├── Models/
│   ├── Book.cs                     # Modèle de données Book
│   └── BookStoreDatabaseSettings.cs # Configuration de la base de données
├── Services/
│   └── BooksService.cs             # Service d'accès aux données MongoDB
├── Properties/
│   └── launchSettings.json         # Profils de lancement (ports, env)
├── Program.cs                      # Point d'entrée et configuration de l'app
├── appsettings.json                # Configuration (connexion MongoDB, etc.)
├── BookStoreApi.csproj             # Fichier projet .NET
└── BookStoreApi.sln                # Fichier solution
```

### Architecture

Le projet suit une **architecture en couches** :

```
┌─────────────────────┐
│    Controllers      │  ← Reçoit les requêtes HTTP
├─────────────────────┤
│    Services          │  ← Logique métier & accès aux données
├─────────────────────┤
│    Models            │  ← Entités et configuration
├─────────────────────┤
│    MongoDB            │  ← Base de données
└─────────────────────┘
```

---

##  Documentation interactive

En mode **Development**, une interface **Swagger UI** est disponible pour tester l'API directement depuis le navigateur :

1. Lancez l'application avec `dotnet run`
2. Ouvrez votre navigateur à l'adresse : `http://localhost:5065/swagger`
3. Explorez et testez les endpoints de façon interactive

---

## Exemples de requêtes

### Créer un livre

```bash
curl -X POST http://localhost:5065/api/Books \
  -H "Content-Type: application/json" \
  -d '{
    "Name": "Clean Code",
    "Price": 35.50,
    "Category": "Informatique",
    "Author": "Robert C. Martin"
  }'
```

### Récupérer tous les livres

```bash
curl http://localhost:5065/api/Books
```

### Récupérer un livre par ID

```bash
curl http://localhost:5065/api/Books/{id}
```

### Mettre à jour un livre

```bash
curl -X PUT http://localhost:5065/api/Books/{id} \
  -H "Content-Type: application/json" \
  -d '{
    "Name": "Clean Code (2nd Edition)",
    "Price": 39.99,
    "Category": "Informatique",
    "Author": "Robert C. Martin"
  }'
```

### Supprimer un livre

```bash
curl -X DELETE http://localhost:5065/api/Books/{id}
```

---

## Codes de réponse HTTP

| Code | Signification |
|---|---|
| `200 OK` | Requête réussie (GET) |
| `201 Created` | Ressource créée avec succès (POST) |
| `204 No Content` | Mise à jour / suppression réussie (PUT, DELETE) |
| `404 Not Found` | Livre non trouvé |

---

##  Auteur

Projet réalisé dans le cadre du **Master 2 — API Web**.
