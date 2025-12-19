# Rapport Reset Uvogin's Password

## Mes Recherches

Pour ce challenge, j’ai commencé par identifier la question de sécurité utilisée pour la réinitialisation du mot de passe d’Uvogin.  
La question était : *Quel est son film préféré ?*

Dans un premier temps, je suis allée consulter les reviews publiées par Uvogin sur le site.  
Il avait posté plusieurs commentaires, tous écrits avec une manière d’écrire particulière, par exemple :

*K33p5 y0ur ju1cy 5plu773r 70 y0ur53lf!*

Cependant, malgré ce style d’écriture reconnaissable, je n’ai trouvé aucune information directe concernant son film préféré.

J’ai alors décidé de rechercher Uvogin sur internet.  
Je me suis rendu compte qu’il s’agissait d’un personnage de l’anime Hunter x Hunter.

J’ai donc recherché quel pouvait être son film préféré, mais cette information n’était pas clairement indiquée.

J’ai ensuite élargi mes recherches en cherchant s’il existait un réseau social lié à Uvogin.  
C’est à ce moment-là que j’ai trouvé un compte sur X (Twitter) avec un seul post, utilisant exactement la même manière étrange d’écrire que dans les reviews du site.

En consultant ce post et ses commentaires, j’ai remarqué qu’un commentaire mentionnait le film Silence of the Lambs.

J’ai alors utilisé Silence of the Lambs comme réponse à la question de sécurité pour la réinitialisation du mot de passe.

La réponse étant correcte, j’ai pu réinitialiser le mot de passe du compte d’Uvogin et valider le challenge.

## Méthodologie

### Étapes suivies

1. Identification de la question de sécurité de réinitialisation du mot de passe.
2. Analyse des reviews publiées par l’utilisateur.
3. Recherche OSINT sur le nom Uvogin.
4. Recherche de comptes sur les réseaux sociaux.
5. Analyse d’un compte X utilisant le même style d’écriture.
6. Identification du film préféré dans les commentaires.
7. Réinitialisation du mot de passe avec la réponse trouvée.

## Techniques utilisées

* OSINT (Open Source Intelligence)
* Recherche sur les réseaux sociaux

## Outils utilisés

* Moteur de recherche
* Réseaux sociaux (X)
* Navigateur web

## Vulnérabilités

### 1. Question de sécurité faible

* Nom : Weak Security Question
* Composant affecté : Réinitialisation de mot de passe
* Sévérité : Élevée

La question de sécurité repose sur une information personnelle ou publique pouvant être retrouvée via des recherches OSINT.

## Risques

1. Compromission de comptes utilisateurs.
2. Accès non autorisé aux données personnelles.
3. Usurpation d’identité.

## Actions et Recommandations

1. Supprimer l’utilisation de questions de sécurité basées sur des informations personnelles.
2. Utiliser un système de réinitialisation par email avec token unique.
3. Limiter le nombre de tentatives de réinitialisation de mot de passe.
