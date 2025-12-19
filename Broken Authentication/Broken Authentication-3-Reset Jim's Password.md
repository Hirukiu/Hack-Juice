# Rapport Reset Jim's Password

## Mes Recherches

Pour ce challenge, j’ai commencé par identifier la question de sécurité utilisée pour la réinitialisation du mot de passe de Jim.  
La question était : Quel est le deuxième prénom de son frère ou de sa sœur la plus âgée ?

Dans un premier temps, j’ai recherché des informations directement sur le site.  
En analysant les reviews publiées par Jim, j’ai remarqué qu’il en avait posté trois :

* Fresh out of a replicator.
* Looks spacy on Bones' new tricorder!
* Looks so much better on my uniform than the boring Starfleet symbol.

J’ai donc recherché les mots-clés *Starfleet*, *tricorder* et *replicator* associés au nom Jim.

Cela m’a permis d’identifier que Jim faisait référence à James Tiberius Kirk, personnage de Star Trek, souvent surnommé Jim.

J’ai ensuite recherché des informations sur sa famille et j’ai découvert qu’il avait un frère nommé :  
George Samuel Kirk.

La question demandant le deuxième prénom de son frère ou de sa sœur la plus âgée, j’ai utilisé la réponse :  
Samuel.

Cette réponse étant correcte, j’ai pu réinitialiser le mot de passe du compte de Jim et valider le challenge.

## Méthodologie

### Étapes suivies

1. Identification de la question de sécurité de réinitialisation du mot de passe.
2. Analyse des reviews publiées par l’utilisateur.
3. Identification des références à Star Trek.
4. Recherche d’informations sur James Tiberius Kirk.
5. Identification du frère le plus âgé.
6. Utilisation du deuxième prénom comme réponse à la question de sécurité.
7. Réinitialisation du mot de passe.

## Techniques utilisées

* OSINT (Open Source Intelligence)

## Outils utilisés

* Moteur de recherche
* Navigateur web

## Vulnérabilités

### 1. Question de sécurité basée sur des informations publiques

* Nom : Weak Security Question
* Composant affecté : Réinitialisation de mot de passe
* Sévérité : Élevée

La question de sécurité repose sur une information facilement trouvable via des recherches publiques.

## Risques

1. Compromission de comptes utilisateurs.
2. Accès non autorisé aux données personnelles.
3. Usurpation d’identité.

## Actions et Recommandations

1. Éviter les questions de sécurité basées sur des informations personnelles ou culturelles.
2. Utiliser des tokens de réinitialisation envoyés par email.
3. Limiter le nombre de tentatives de réinitialisation de mot de passe.
