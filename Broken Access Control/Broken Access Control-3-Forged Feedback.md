# Rapport Forged Feedback

## Mes Recherches

Pour ce challenge, j’ai commencé par observer le corps de la requête envoyée lors de l’envoi d’un feedback à l’aide de Burp Suite.

En analysant la requête, j’ai remarqué la présence du champ suivant :

"comment":"feedback (anonymous)"

J’ai d’abord essayé de remplacer le mot anonymous par l’adresse e-mail d’un utilisateur existant. Cependant, cette modification n’a pas fonctionné.

J’ai alors décidé de me connecter avec un compte utilisateur valide et de renvoyer une nouvelle requête de feedback afin de comparer les différences.

En analysant cette nouvelle requête, j’ai compris que la valeur anonymous devait en réalité correspondre à un utilisateur précis. J’ai également remarqué dans la réponse du serveur la présence d’un champ :

"UserId": X

J’ai donc tenté de modifier manuellement le corps de la requête de feedback en ajoutant un UserId valide, par exemple :

"UserId": 1

Après avoir renvoyé la requête modifiée, l’opération a fonctionné. Le feedback a été enregistré comme s’il avait été envoyé par l’utilisateur correspondant à cet identifiant.

## Méthodologie

### Étapes suivies

1. Interception de la requête d’envoi de feedback avec Burp Suite
2. Modification du champ `UserId` dans la requête.
3. Renvoi de la requête modifiée.

### Techniques utilisées

* Interception et modification de requêtes HTTP
* Parameter Tampering
* Forged Request

### Outils utilisés

* Burp Suite
* Navigateur web

## Vulnérabilités

### 1. Usurpation d’identité (Forged Feedback)

* Nom : Broken Access Control / IDOR
* Composant affecté : Système de feedback
* Sévérité : Élevée

Le serveur fait confiance à l’identifiant utilisateur fourni par le client, sans vérifier qu’il correspond bien à l’utilisateur authentifié.

### 2. Mauvaise validation des paramètres

* Nom : Improper Input Validation
* Composant affecté : Backend
* Sévérité : Moyenne

Les paramètres envoyés par le client peuvent être modifiés librement sans contrôle.

### 3. Contrôle d’accès insuffisant

* Nom : Broken Access Control
* Composant affecté : API de feedback
* Sévérité : Élevée

Un utilisateur peut effectuer des actions au nom d’un autre utilisateur.

## Risques

1. Usurpation d’identité
   Un attaquant peut envoyer des messages au nom d’autres utilisateurs.

2. Atteinte à la confiance
   Les feedbacks ne sont plus fiables et peuvent être falsifiés.

3. Atteinte à la réputation
   L’image de l’application peut être impactée par de faux contenus.

## Actions et Recommandations

1. Associer automatiquement le feedback à l’utilisateur connecté côté serveur.
2. Ignorer tout identifiant utilisateur fourni par le client.
3. Vérifier les droits de l’utilisateur avant l’enregistrement du feedback.
4. Limiter les informations renvoyées dans les réponses de l’API.
5. Tester régulièrement les fonctionnalités sensibles.
