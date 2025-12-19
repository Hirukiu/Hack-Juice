# Rapport Unsigned JWT

## Mes Recherches

Pour ce challenge, j’ai commencé par récupérer un jeton (token) JWT existant en interceptant le trafic avec Burp Suite. J'ai ensuite utilisé un décodeur JWT en ligne pour analyser sa structure.

Dans un premier temps, j'ai tenté de modifier l'adresse e-mail directement dans le corps (payload) du jeton. Cependant, lors du renvoi de la requête avec ce jeton modifié, le serveur a retourné un message d'erreur indiquant que la signature était incorrecte.

Je me suis alors renseignée sur le fonctionnement des signatures JWT et sur les méthodes permettant de contourner cette vérification. Mes recherches m'ont permis de découvrir une vulnérabilité liée à l'algorithme de signature.

La technique consiste à modifier l'en-tête (header) du jeton pour définir l'algorithme de signature sur `none`. En complément, il faut supprimer la partie signature du jeton (tout ce qui se trouve après le deuxième point) tout en conservant le point final.

J'ai appliqué cette modification :

1. Modification du header : `{"alg": "none", "typ": "JWT"}`.
2. Modification du payload avec l'email cible.
3. Suppression de la signature.

Après avoir envoyé ce jeton non signé, le serveur l'a accepté sans vérifier l'intégrité des données, ce qui m'a permis de valider le challenge.

## Méthodologie

### Étapes suivies

1. Interception d'un jeton JWT valide avec Burp Suite.
2. Analyse de la structure du jeton via un décodeur JWT.
3. Tentative infructueuse de modification du payload (rejet pour signature invalide).
4. Recherche sur le contournement de signature JWT.
5. Modification du header pour passer l'algorithme à `none`.
6. Suppression de la signature dans le jeton final.
7. Renvoi du jeton modifié et succès de l'authentification.

## Techniques utilisées

* Manipulation de JSON Web Token (JWT)
* Algorithm Confusion / None Algorithm Attack
* Interception de requêtes HTTP

## Outils utilisés

* Burp Suite
* Décodeur JWT en ligne (jwt.io)
* Navigateur web

## Vulnérabilités

### 1. Acceptation de l'algorithme "none" dans les JWT

* Nom : JWT Insecure Signature Verification
* Composant affecté : Système d'authentification
* Sévérité : Critique

Le backend de l'application accepte des jetons dont l'algorithme est défini sur `none`, ce qui permet à n'importe quel utilisateur de falsifier les données du jeton (comme l'identité de l'utilisateur) sans posséder la clé secrète.

## Risques

1. Usurpation d'identité totale (Privilege Escalation).
2. Accès non autorisé à des comptes administrateurs ou tiers.
3. Modification de données sensibles.

## Actions et Recommandations

1. Configurer la bibliothèque JWT pour rejeter explicitement l'algorithme `none`.
2. Vérifier systématiquement la validité de la signature avec une clé secrète forte côté serveur.
3. Utiliser des bibliothèques de gestion JWT à jour et reconnues pour leur sécurité.
