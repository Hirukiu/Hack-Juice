# Rapport Forged Review

## Mes Recherches

Pour ce challenge, j’ai commencé par analyser la requête envoyée lors de la publication d’une review, en l’interceptant avec Burp Suite.

Dans le corps de la requête, j’ai remarqué la présence du champ suivant :

"author": "anonymous"

Afin de comprendre comment ce champ devait normalement être renseigné, je me suis connectée avec mon propre compte utilisateur et j’ai publié une nouvelle review.

Cette fois, le champ `"author"` contenait bien mon adresse e-mail, ce qui m’a permis de comprendre que l’identité de l’auteur était définie directement dans le corps de la requête.

J’ai alors tenté de modifier manuellement ce champ.

Pour cela, j’ai commencé par récupérer la liste des utilisateurs via la route GET /api/Users. En ajoutant un token d’autorisation valide récupéré depuis une autre requête, j’ai pu accéder aux informations des utilisateurs, notamment leurs adresses e-mail.

J’ai ensuite modifié le champ `"author"` dans le body de la requête de review afin d’y insérer l’adresse e-mail d’un autre utilisateur.

Après avoir renvoyé cette requête falsifiée, j’ai constaté que la review avait bien été publiée au nom de l’utilisateur dont j’avais utilisé l’e-mail, sans aucune vérification supplémentaire.

## Méthodologie

### Étapes suivies

1. Interception de la requête d’envoi de review avec Burp Suite.
2. Analyse du corps de la requête et identification du champ `author`.
3. Récupération de la liste des utilisateurs via `GET /api/Users`.
4. Modification manuelle du champ `author` avec l’e-mail d’un autre utilisateur.
5. Renvoi de la requête modifiée.
6. Publication d’une review au nom d’un autre utilisateur.

### Techniques utilisées

* Interception et modification de requêtes HTTP
* Parameter Tampering
* Usurpation d’identité
* Broken Access Control

### Outils utilisés

* Burp Suite
* Navigateur web

## Vulnérabilités

### 1. Usurpation d’identité via champ author

* Nom : Broken Access Control / IDOR
* Composant affecté : Système de reviews
* Sévérité : Élevée

Le serveur fait confiance au champ `author` fourni par le client sans vérifier qu’il correspond à l’utilisateur authentifié.

### 2. Mauvaise validation des paramètres

* Nom : Improper Input Validation
* Composant affecté : Backend
* Sévérité : Moyenne

Les champs envoyés par le client peuvent être modifiés librement sans contrôle côté serveur.

### 3. Contrôle d’accès insuffisant

* Nom : Broken Access Control
* Composant affecté : API de publication de reviews
* Sévérité : Élevée

Un utilisateur peut effectuer une action au nom d’un autre utilisateur.

## Risques

1. Usurpation d’identité
    Des utilisateurs peuvent publier des reviews au nom d’autres personnes.

2. Atteinte à la réputation
    L’image de la plateforme peut être impactée par des avis falsifiés.
