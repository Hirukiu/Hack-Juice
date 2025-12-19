# Rapport Ephemeral Accountant

## Mes Recherches

Pour ce challenge, j’ai commencé par tester une injection SQL simple lors de la connexion avec l’email :

`acc0unt4nt@juice-sh.op';#`

Cette tentative n’a pas fonctionné.

J’ai alors intercepté une requête de connexion valide à l’aide de Burp Suite afin d’analyser la réponse du serveur.  
Dans le corps de la réponse, j’ai remarqué la présence d’un champ bid.

J’ai tenté de modifier ce champ, ainsi que d’ajouter ou de remplacer des paramètres comme `UserId`, `User` ou `Id`, mais aucune de ces tentatives n’a fonctionné.

En relisant l’énoncé du challenge, j’ai compris que l’objectif était de se connecter avec un utilisateur qui n’existe pas réellement dans la base de données, donc un compte éphémère.

J’ai donc décidé de créer un utilisateur directement via une injection SQL, sans qu’il soit stocké dans la base de données.

Pour cela, j’ai commencé par déterminer le nombre de colonnes retournées par la requête SQL initiale, en utilisant la méthode `ORDER BY`.  
Le nombre de colonnes correspondait à celui de la table Users.

J’ai alors injecté une requête `UNION SELECT` directement dans le champ email afin de créer un utilisateur temporaire avec les bons champs attendus par l’application.

La payload utilisée était la suivante (encodée en URL lors de l’envoi) :

UNION SELECT * FROM (
SELECT
60 as 'id',
'test' as 'username',
`acc0unt4nt@juice-sh.op`
as 'email',
'' as 'password',
'accounting' as 'role',
'' as 'deluxeToken',
'0.0.0.0' as 'lastLoginIp',
'/assets/public/images/uploads/default.svg' as 'profileImage',
'' as 'totpSecret',
1 as 'isActive',
'2025-12-19T10:11:19.418Z' as 'createdAt',
'2025-12-19T10:11:19.418Z' as 'updatedAt',
null as 'deletedAt'
)

Cette injection a permis de créer un utilisateur temporaire en mémoire, avec le rôle accounting, sans qu’il soit réellement présent dans la base de données.

La connexion a alors fonctionné, ce qui m’a permis de valider le challenge.

## Méthodologie

### Étapes suivies

1. Tentative d’injection SQL simple sur la connexion.
2. Interception d’une requête de login valide.
3. Analyse de la réponse du serveur.
4. Identification de champs attendus côté backend.
5. Détermination du nombre de colonnes avec `ORDER BY`.
6. Construction d’un `UNION SELECT` adapté.
7. Création d’un utilisateur éphémère.
8. Connexion réussie et validation du challenge.

## Techniques utilisées

* SQL Injection
* UNION-based Injection
* Authentication Bypass
* Analyse de requêtes HTTP

## Outils utilisés

* Burp Suite
* Navigateur web

## Vulnérabilités

### 1. Injection SQL avancée

* Nom : SQL Injection
* Composant affecté : Système d’authentification
* Sévérité : Critique

Les entrées utilisateur ne sont pas correctement filtrées, permettant l’injection de requêtes SQL complexes.

### 2. Création d’utilisateur non persisté

* Nom : Authentication Logic Flaw
* Composant affecté : Authentification
* Sévérité : Critique

L’application accepte des objets utilisateurs retournés par la requête SQL sans vérifier leur existence réelle en base de données.

## Risques

1. Création de comptes non autorisés.
2. Accès à des rôles sensibles.
3. Compromission complète du système.

## Actions et Recommandations

1. Utiliser des requêtes préparées pour toutes les interactions SQL.
2. Vérifier l’existence réelle des utilisateurs en base de données après authentification.
