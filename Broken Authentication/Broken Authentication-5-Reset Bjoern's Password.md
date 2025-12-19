# Rapport Reset Bjoern's Password

## Mes Recherches

Pour ce challenge, j’ai commencé par identifier la question de sécurité utilisée pour la réinitialisation du mot de passe de Bjoern.  
La question était : *Quel est le code postal (ZIP) de sa ville lorsqu’il était adolescent ?*

Dans un premier temps, j’ai regardé les reviews laissées par Bjoern sur le site, mais je n’ai trouvé aucune information utile.

Je me suis ensuite tournée vers ses réseaux sociaux.  
Sur Instagram, j’ai parcouru l’ensemble de son profil sans trouver d’indice.  
Sur X (Twitter), le compte contenait trop de publications anciennes, ce qui rendait la recherche peu efficace.

J’ai alors décidé de vérifier s’il possédait un compte Facebook.  
J’en ai trouvé un, sur lequel il était indiqué qu’il venait de Uetersen.

J’ai également recherché des informations sur son lycée, qui était le Ludwig-Meyn-Gymnasium, situé lui aussi à Uetersen.

J’ai donc recherché le code postal actuel de Uetersen, qui est 25436, et je l’ai utilisé comme réponse à la question de sécurité.  
Cependant, cette réponse n’a pas fonctionné.

Après plusieurs essais infructueux avec différents codes postaux récents, je me suis dit que, puisqu’il était adolescent à cette période, le code postal pouvait être un ancien code postal.

J’ai alors recherché l’ancien code postal de Uetersen, en allemand.  
J’ai trouvé que l’ancien code postal était West-2082.

J’ai utilisé West-2082 comme réponse à la question de sécurité, et cette fois-ci, cela a fonctionné.  
J’ai ainsi pu réinitialiser le mot de passe de Bjoern et valider le challenge.

## Méthodologie

### Étapes suivies

1. Identification de la question de sécurité.
2. Recherche d’un compte Facebook.
3. Identification de la ville d’adolescence.
4. Recherche du code postal actuel.
5. Recherche d’un ancien code postal.
6. Réinitialisation du mot de passe avec la bonne réponse.

## Techniques utilisées

* OSINT (Open Source Intelligence)
* Recherche sur les réseaux sociaux

## Outils utilisés

* Moteur de recherche
* Réseaux sociaux (Facebook, Instagram, X)
* Navigateur web

## Vulnérabilités

### 1. Question de sécurité basée sur des informations publiques

* Nom : Weak Security Question
* Composant affecté : Réinitialisation de mot de passe
* Sévérité : Élevée

La question de sécurité repose sur une information personnelle pouvant être retrouvée via des recherches publiques.

## Risques

1. Compromission de comptes utilisateurs.
2. Accès non autorisé aux données personnelles.
3. Usurpation d’identité.

## Actions et Recommandations

1. Éviter les questions de sécurité basées sur des informations personnelles publiques.
2. Utiliser un système de réinitialisation par email avec token unique.
3. Limiter le nombre de tentatives de réponse aux questions de sécurité.
