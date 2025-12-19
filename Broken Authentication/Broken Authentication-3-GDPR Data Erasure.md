# Rapport GDPR Data Erasure

## Mes Recherches

Pour ce challenge, j’avais déjà complété le challenge Database Schema, ce qui m’avait permis d’avoir accès à la structure complète de la base de données.

Grâce à ces informations, j’ai pu analyser les tables et comprendre comment les utilisateurs supprimés étaient gérés.  
J’ai remarqué la présence d’un champ deletedAt, utilisé pour indiquer si un compte avait été supprimé (champ non nul).

J’ai donc utilisé une requête SQL avec une condition sur ce champ afin d’identifier les utilisateurs dont le compte était censé être supprimé, par exemple :

`WHERE deletedAt IS NOT NULL`

Grâce à cette condition, j’ai pu identifier un utilisateur nommé Chris.

Malgré le fait que son compte soit marqué comme supprimé, ses informations étaient toujours présentes dans la base de données.

J’ai alors tenté de me connecter avec l’adresse email suivante :

`chris.pike@juice-sh.op`

Pour bypass l’authentification, j’ai utilisé une injection SQL dans le champ email lors de la connexion, avec la payload suivante :

`chris.pike@juice-sh.op'; #`

Cette injection a fonctionné et m’a permis de me connecter au compte de Chris, alors que celui-ci était censé être supprimé.

Cela m’a permis de valider le challenge.

## Méthodologie

### Étapes suivies

1. Analyse du schéma de la base de données.
2. Identification du champ `deletedAt`.
3. Recherche des comptes marqués comme supprimés.
4. Identification de l’utilisateur Chris.
5. Tentative de connexion sur un compte supprimé.
6. Utilisation d’une injection SQL pour bypass l’authentification.
7. Connexion réussie et validation du challenge.

## Techniques utilisées

* SQL Injection
* Analyse de base de données
* Bypass d’authentification

## Outils utilisés

* Burp Suite
* Navigateur web

## Vulnérabilités

### 1. Données utilisateurs non supprimées (GDPR violation)

* Nom : Improper Data Deletion / GDPR Violation
* Composant affecté : Base de données utilisateurs
* Sévérité : Critique

Les données d’utilisateurs supprimés sont toujours présentes et exploitables, ce qui va à l’encontre des principes du RGPD.

### 2. Injection SQL

* Nom : SQL Injection
* Composant affecté : Système d’authentification
* Sévérité : Critique

Les entrées utilisateur ne sont pas correctement filtrées, permettant un accès non autorisé.

## Risques

1. Accès non autorisé à des comptes supprimés.
2. Risque légal et atteinte à la réputation.

## Actions et Recommandations

1. Supprimer définitivement les données des comptes supprimés.
2. Sécuriser les requêtes SQL avec des requêtes préparées.
