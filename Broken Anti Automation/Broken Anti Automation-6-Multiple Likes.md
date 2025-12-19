# Rapport Multiple Likes

## Mes Recherches

Pour ce challenge, j’ai d’abord constaté qu’après avoir liké une review une première fois, il n’était normalement plus possible de la liker une seconde fois.

J’ai donc intercepté, à l’aide de Burp Suite, une requête correspondant à l’action de liker une review.  
Après analyse, j’ai remarqué que dans le corps de la requête, il n’y avait que l’ID de la review à liker, sans autre information permettant de vérifier si l’utilisateur avait déjà liké cette review.

J’ai envoyé cette requête dans le Repeater, en espérant qu’en la renvoyant très rapidement plusieurs fois, le serveur n’aurait pas le temps de détecter que la review avait déjà été likée par le même utilisateur.  
Cependant, cette méthode n’a pas fonctionné.

J’ai alors recherché comment envoyer plusieurs requêtes exactement au même moment avec Burp Suite.  
J’ai découvert qu’il était possible de créer un groupe de requêtes et de les envoyer en parallèle.

J’ai donc créé un groupe contenant trois fois la même requête de like, puis je les ai envoyées simultanément.  
Cette fois-ci, le serveur a accepté les trois requêtes, et la review a été likée plusieurs fois par le même utilisateur.

Cela m’a permis de valider le challenge.

## Méthodologie

### Étapes suivies

1. Observation du comportement normal du système de like.
2. Interception d’une requête de like avec Burp Suite.
3. Recherche d’une méthode d’envoi en parallèle.
4. Création d’un groupe de requêtes identiques.
5. Envoi simultané des requêtes.

## Techniques utilisées

* Race Condition
* Manipulation de requêtes HTTP
* Logic Flaw

## Outils utilisés

* Burp Suite
* Navigateur web

## Vulnérabilités

### 1. Race Condition sur le système de likes

* Nom : Race Condition
* Composant affecté : Système de likes
* Sévérité : Moyenne à Élevée

L’application ne vérifie pas correctement, si une review a déjà été likée par un utilisateur avant d’enregistrer le like.

## Risques

1. Manipulation artificielle des notes et avis.
2. Perte de fiabilité des reviews.
3. Atteinte à la crédibilité de la plateforme.

## Actions et Recommandations

1. Bloquer ou ignorer les requêtes concurrentes identiques.
