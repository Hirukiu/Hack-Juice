# Rapport Login JIM

## Mes Recherches

Pour cette tâche, j’avais déjà récupéré la liste des utilisateurs en envoyant une requête GET api/Users via Burp Suite.

J’ai découvert l’endpoint GET api/Users car, lors de la création d’un compte, l’application utilise un POST api/Users. J’ai donc testé la route GET. La requête était bien traitée par l’API, mais la réponse indiquait que je n’avais pas les autorisations nécessaires.

J’ai alors comparé les requêtes qui fonctionnaient avec celles qui étaient refusées. J’ai remarqué dans les headers une ligne essentielle :

Authorization: Bearer token

J’ai copié ce token depuis une requête valide et je l’ai ajouté manuellement dans le header de ma requête GET api/Users. Après renvoi, l’API m’a retourné l’intégralité des données de tous les utilisateurs, sans aucune restriction.

À partir de ces informations, j’ai étudié le fonctionnement des injections SQL. J’ai d’abord testé une payload classique :

admin' OR TRUE --

Même si l’injection n’a pas fonctionné, la réponse du serveur contenait un message d’erreur SQL détaillé, révélant la structure de la requête interne.

Grâce à ce message, j’ai compris que la requête SQL contenait deux parenthèses ouvertes non fermées. J’ai donc adapté ma payload en conséquence.

J’ai remplacé l’adresse e-mail dans le formulaire de connexion par :

Jim@juice-sh . op'));#

Les `))` permettent de fermer correctement les parenthèses ouvertes, et le `#` commente la fin de la requête SQL.

Avec cette payload, la connexion fonctionnait quel que soit le mot de passe renseigné. J’ai ainsi pu me connecter en tant que Jim, sans connaître son mot de passe.

## Méthodologie

### Étapes suivies

1. Observation des requêtes HTTP lors de la création d’un compte utilisateur.
2. Découverte des endpoints POST /api/Users et GET /api/Users.
3. Analyse des différences entre requêtes autorisées et non autorisées.
4. Extraction et réutilisation d’un token JWT valide dans le header Authorization.
5. Enumération des utilisateurs via GET /api/Users.
6. Tests d’injections SQL sur le formulaire de connexion.
7. Exploitation des messages d’erreur SQL pour ajuster la payload.
8. Bypass de l’authentification et connexion en tant qu’un autre utilisateur.

### Techniques utilisées

* Broken Access Control
* SQL Injection
* Authentication Bypass

### Outils utilisés

* Burp Suite (interception et modification des requêtes HTTP)
* Navigateur web

## Vulnérabilités

### 1. Mauvaise gestion des autorisations (Broken Access Control)

* Nom : Broken Access Control / Improper Authorization
* Composant affecté : API REST – endpoint `GET /api/Users`
* Sévérité : Critique

L’API autorise l’accès à des données sensibles dès lors qu’un token valide est fourni, sans vérifier les rôles ou privilèges de l’utilisateur.

### 2. Injection SQL

* Nom : SQL Injection
* Composant affecté : Système d’authentification / Base de données
* Sévérité : Critique

Les entrées utilisateur ne sont pas correctement filtrées ou préparées, permettant l’exécution de requêtes SQL arbitraires.

### 3. Divulgation d’informations sensibles

* Nom : Information Disclosure
* Composant affecté : Backend / Gestion des erreurs
* Sévérité : Élevée

Les messages d’erreur SQL détaillés sont renvoyés à l’utilisateur, facilitant l’exploitation de failles.

## Risques

1. Fuite de données sensibles

   * Accès non autorisé aux informations personnelles de tous les utilisateurs.

2. Compromission des comptes utilisateurs

   * Connexion possible sans mot de passe via injection SQL.

3. Atteinte à la réputation

   * Perte de confiance des utilisateurs et impact négatif sur l’image de l’entreprise.

## Actions et Recommandations

1. Implémenter un contrôle d’accès strict basé sur les rôles.
2. Vérifier systématiquement les permissions associées au token.
3. Désactiver l’affichage des erreurs SQL.
