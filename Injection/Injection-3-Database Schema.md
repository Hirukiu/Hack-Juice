# Rapport Database Schema

## Mes Recherches

Pour ce challenge, j’ai identifié qu’il faisait partie de la catégorie Injection, ce qui m’a orientée vers une possible injection SQL.

J’ai cherché l’endroit le plus pertinent pour effectuer cette injection et j’ai pensé à la barre de recherche du site. Lors d’une recherche classique, j’ai observé l’URL suivante :

`/#/search?q=Test`

J’ai intercepté la requête correspondante avec Burp Suite et je l’ai envoyée dans l’outil Repeater afin de pouvoir effectuer des tests.

J’ai commencé par tester une injection simple après le paramètre `q=`, par exemple :

`a';#`

Cela m’a retourné un message d’erreur contenant la requête SQL complète. J’ai remarqué que le caractère `#`, utilisé pour commenter la fin d’une requête SQL, n’était pas correctement interprété.

J’ai donc encodé la payload en URL. Cette fois, le caractère `#` était bien pris en compte, mais une erreur persistait.

En analysant plus en détail le message d’erreur, j’ai compris que deux parenthèses ouvertes dans la requête SQL étaient mises en commentaire et donc non fermées. J’ai alors ajouté deux parenthèses fermantes `))` dans ma payload, toujours encodée en URL.

La requête fonctionnait, mais ne renvoyait pas d’informations exploitables. J’ai donc cherché comment extraire des données précises depuis une base de données via une injection SQL.

J’ai appris à utiliser l’instruction UNION SELECT. Pour cela, il fallait d’abord connaître le nombre de colonnes retournées par la requête initiale. J’ai utilisé la méthode ORDER BY.

J’ai testé des valeurs croissantes avec `ORDER BY x` jusqu’à obtenir une erreur indiquant :

`SQLITE_ERROR: 1st ORDER BY term out of range - should be between 1 and 9`

J’en ai déduit que la requête retournait 9 colonnes.

J’ai ensuite utilisé une requête UNION encodée en URL, par exemple :

`zx')) UNION SELECT 1,2,3,4,5,6,7,8,9 FROM nom_de_table;`

À ce stade, je ne savais pas comment récupérer le schéma de la base de données. Les messages d’erreur indiquaient que le site utilisait SQLite (`SQLITE_ERROR`).

Après recherche, j’ai appris que le schéma de la base SQLite était stocké dans la table sqlite_master, dans la colonne sql. J’ai donc utilisé la requête suivante (encodée en URL) :

`zx')) UNION SELECT sql,2,3,4,5,6,7,8,9 FROM sqlite_master;`

Cette requête m’a permis de récupérer le schéma complet de la base de données.

## Méthodologie

### Étapes suivies

1. Interception de la requête de recherche avec Burp Suite.
2. Envoi de la requête dans l’outil Repeater.
3. Test d’injections SQL sur le paramètre `q`.
4. Encodage URL des payloads pour contourner les filtres.
5. Détermination du nombre de colonnes avec ORDER BY.
6. Utilisation de UNION SELECT.
7. Extraction du schéma via la table `sqlite_master`.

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

Les entrées utilisateur ne sont pas correctement filtrées, permettant l’exécution de requêtes SQL arbitraires.

### 2. Divulgation d’informations via messages d’erreur

* Nom : Information Disclosure
* Composant affecté : Backend / Gestion des erreurs
* Sévérité : Élevée

Les messages d’erreur SQL détaillés facilitent l’exploitation des failles.

## Risques

1. Divulgation du schéma de la base de données
   Un attaquant peut comprendre la structure interne de l’application.

2. Accès à des données sensibles
   Les informations stockées dans la base peuvent être extraites.

3. Compromission complète du système
   La base de données peut être manipulée ou détruite.

## Actions et Recommandations

1. Utiliser des requêtes préparées.
2. Filtrer et valider toutes les entrées utilisateur.
3. Désactiver l’affichage des erreurs SQL détaillées.
