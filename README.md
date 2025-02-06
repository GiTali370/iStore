# iStore – Application de gestion d'inventaire en Java

Application de bureau pour gérer des magasins, leur inventaire et les comptes des employés. Elle est développée en Java avec une interface Swing et une base de données MySQL.

Projet réalisé dans le cadre du cours de Java à SUPINFO (janvier – février 2025).

## Fonctionnalités

| Domaine | Ce que l'on peut faire | Qui |
| --- | --- | --- |
| Connexion | Se connecter avec un email et un mot de passe (haché avec BCrypt) | Tous |
| Inscription | Créer un compte, seulement si l'email est dans la liste blanche (`whitelisted_emails`) | Tous |
| Utilisateurs | Voir la liste des comptes | Tous |
| Utilisateurs | Ajouter, modifier (pseudo, rôle) et supprimer un compte | Admin |
| Magasins | Créer et supprimer un magasin | Admin |
| Inventaire | Choisir un magasin, puis ajouter, supprimer, vendre ou recevoir des articles | Tous |

Deux rôles existent : `admin` et `employee`. Les boutons réservés à l'admin ne s'affichent pas pour un employé.

## Architecture

| Dossier | Rôle | Contenu |
| --- | --- | --- |
| `src/model` | Objets métier | `User`, `Store`, `Item` |
| `src/view` | Interfaces Swing | connexion, inscription, menu principal, gestion des utilisateurs, des magasins et de l'inventaire |
| `src/database` | Accès aux données | connexion JDBC et requêtes (`DatabaseHelper`), hachage des mots de passe (`PasswordUtils`), script de la base (`Istore.sql`) |
| `src/controller` | Logique | authentification (`UserAuthController`) |
| `library` | Bibliothèques | MySQL Connector/J 9.2, jBCrypt 0.4, JUnit 5 |

Base de données `istore` :

| Table | Contenu |
| --- | --- |
| `utilisateurs` | email, mot de passe haché, pseudo, rôle |
| `whitelisted_emails` | emails autorisés à créer un compte |
| `boutiques` | magasins |
| `inventaire` | articles : nom, prix, quantité, magasin |

## Prérequis

- **Java 15 ou plus récent** (le projet utilise les blocs de texte `"""`). Testé avec le JDK 23.
- **MySQL 8**, par exemple avec WAMP sous Windows.
- Un IDE Java, de préférence IntelliJ IDEA.

## Lancer le projet

1. **Créer la base de données.** Dans phpMyAdmin (http://localhost/phpmyadmin) :
   - se connecter au serveur **MySQL** (pas MariaDB : le script utilise une collation propre à MySQL 8) ;
   - créer une base nommée `istore` ;
   - ouvrir l'onglet **Importer** et choisir `src/database/Istore.sql`.

2. **Configurer la connexion** dans `src/database/DatabaseHelper.java` :
   ```java
   private static final String DB_URL = "jdbc:mysql://localhost:3306/istore"; // adapter le port si besoin
   private static final String DB_USER = "root";
   private static final String DB_PASSWORD = "";                             // vide par défaut avec WAMP
   ```

3. **Lancer l'application.**
   - Avec IntelliJ : ouvrir le dossier du projet, ajouter les `.jar` du dossier `library` aux dépendances (*File → Project Structure → Modules → Dependencies*), puis lancer `src/Main.java`.
   - En ligne de commande (PowerShell), depuis le dossier du projet :
     ```
     javac -d out -cp "library/*" (Get-ChildItem -Recurse src -Filter *.java).FullName
     java -cp "out;library/*" Main
     ```

4. **Se connecter avec le compte de démonstration :**
   - Email : `admin@istore.com`
   - Mot de passe : `Password123`

   Pour créer d'autres comptes, ajouter d'abord leur email dans la table `whitelisted_emails`.

## Choix techniques

- **Mots de passe** : jamais stockés en clair. Ils sont hachés avec BCrypt à l'inscription et vérifiés avec `BCrypt.checkpw` à la connexion.
- **Requêtes SQL** : toutes les requêtes passent par des `PreparedStatement`, ce qui protège contre les injections SQL.
- **Liste blanche** : seuls les emails autorisés par un administrateur peuvent créer un compte.
- **Rôles** : l'interface s'adapte au rôle de l'utilisateur connecté, et les actions sensibles sont réservées à l'admin.
- **Organisation** : le code est séparé en modèles, vues, accès aux données et contrôleur.

## Pistes d'amélioration

- Lire les identifiants MySQL depuis un fichier de configuration non versionné plutôt que dans le code.
- Corriger la mise à jour du stock : les ventes et réceptions modifient la colonne `stock`, alors que l'affichage utilise `quantite`.
- Retirer de `Main.java` la création des tables et de l'admin au démarrage, déjà faite par `Istore.sql`.
- Ne plus proposer le rôle `admin` dans le formulaire d'inscription.
- Ajouter des tests unitaires avec JUnit (déjà présent dans `library`).

## Documentation

La documentation complète du projet est dans [docs/Documentation JAVA.pdf](docs/Documentation%20JAVA.pdf).

## Structure du projet

```
.
├── src/
│   ├── Main.java                  # point d'entrée
│   ├── model/                     # User, Store, Item
│   ├── view/                      # fenêtres Swing
│   ├── database/                  # DatabaseHelper, PasswordUtils, Istore.sql
│   └── controller/                # UserAuthController
├── library/                       # .jar : MySQL Connector/J, jBCrypt, JUnit
├── docs/
│   └── Documentation JAVA.pdf
├── .gitignore
└── README.md
```
