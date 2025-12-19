# Rapport User Credentials

## Mes Recherches

Pour ce challenge, j’avais déjà réussi le challenge Database Schema, ce qui m’avait permis de récupérer le schéma complet de la base de données.

Grâce à ce schéma, j’ai pu identifier la structure de la table Users et repérer les colonnes intéressantes, notamment :

* l’identifiant utilisateur (`id`),
* le nom d’utilisateur (`username`),
* l’adresse e-mail (`email`),
* le mot de passe (`password`).

En utilisant la même vulnérabilité d’injection SQL que précédemment (dans la barre de recherche), j’ai adapté ma requête UNION SELECT afin d’extraire directement les données de la table Users.

Au lieu d’interroger la table `sqlite_master`, j’ai ciblé la table Users et ses colonnes sensibles.

La payload utilisée (encodée en URL) était la suivante :

`zx')) UNION SELECT u.id,u.password,u.email,u.username,5,6,7,8,9 FROM Users u;`

Après envoi de cette requête, le serveur m’a retourné les identifiants des utilisateurs, incluant leurs mots de passe, leurs adresses e-mail et leurs noms d’utilisateur.

## Méthodologie

### Étapes suivies

1. Utilisation du schéma de la base de données obtenu précédemment.
2. Identification de la table Users et de ses colonnes sensibles.
3. Interception de la requête de recherche avec Burp Suite.
4. Envoi de la requête dans l’outil Repeater.
5. Injection d’une requête UNION SELECT ciblant la table Users.
6. Extraction des identifiants utilisateurs.

### Techniques utilisées

* SQL Injection

### Outils utilisés

* Burp Suite
* Navigateur web

## Vulnérabilités

### 1. Injection SQL

* Nom : SQL Injection
* Composant affecté : Fonction de recherche / Base de données
* Sévérité : Critique

Les entrées utilisateur ne sont pas correctement filtrées, ce qui permet l’extraction directe de données sensibles.

### 2. Stockage et exposition d’identifiants sensibles

* Nom : Sensitive Data Exposure
* Composant affecté : Table Users / Base de données
* Sévérité : Critique

Les mots de passe sont accessibles via une requête SQL, indiquant une mauvaise protection des données sensibles.

## Risques

1. Compromission des comptes utilisateurs
   Les attaquants peuvent se connecter aux comptes sans autorisation.

2. Vol de données personnelles
   Les e-mails et noms d’utilisateur peuvent être exploités.

3. Accès administrateur potentiel
   Si un compte administrateur est compromis, l’ensemble du système peut l’être.

## Actions et Recommandations

1. Utiliser des requêtes préparées.
2. Filtrer et valider toutes les entrées utilisateur.
3. Désactiver l’affichage des erreurs SQL détaillées.
