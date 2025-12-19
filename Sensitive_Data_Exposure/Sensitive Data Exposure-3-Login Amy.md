# Rapport Login Amy

## Mes Recherches

Pour ce challenge, j’ai commencé par analyser les reviews présentes sur le site afin d’y trouver des indices, mais aucune information exploitable n’était disponible.

En lisant attentivement l’énoncé, j’ai remarqué deux éléments qui ne semblaient pas anodins :

* *This could take 93.83 billion trillion trillion centuries to brute force*
* *One Important Final Note*

J’ai donc recherché la phrase *This could take 93.83 billion trillion trillion centuries to brute force* sur internet.  
Je suis tombée sur un site expliquant comment créer un mot de passe sécurisé, contenant une section intitulée One Important Final Note.

Cela correspondait exactement aux termes utilisés dans l’énoncé.  
L’énoncé indiquant qu’Amy n’avait pas lu cette section, j’ai supposé que son mot de passe suivait un exemple donné dans l’article, mais de manière incorrecte ou incomplète.

J’ai d’abord essayé un mot de passe du type `D0g.....................`, mais cela n’a pas fonctionné.

Étant donné que le mot de passe semblait faible, j’ai décidé d’intercepter la requête de connexion avec Burp Suite et de l’envoyer dans l’outil Intruder, dans le but d’effectuer un brute force ciblé.

J’ai configuré une attaque de type Cluster Bomb avec trois payloads :

* Un premier payload à la place du `D`, contenant toutes les lettres de l’alphabet en majuscules.
* Un deuxième payload à la place du `0`, contenant tous les chiffres.
* Un troisième payload à la place du `g`, contenant toutes les lettres de l’alphabet.

Après le lancement de l’attaque, j’ai identifié une réponse différente indiquant une connexion réussie.  
Le mot de passe correct était : `K1f.....................`.

Grâce à ce mot de passe, j’ai pu me connecter au compte d’Amy et récupérer le flag, validant ainsi le challenge.

## Méthodologie

### Étapes suivies

1. Analyse détaillée de l’énoncé du challenge.
2. Recherche à partir des phrases présentes dans l’énoncé.
3. Hypothèse sur la faiblesse du mot de passe.
4. Interception de la requête de connexion.
5. Envoi de la requête dans Burp Intruder.
6. Configuration d’une attaque Cluster Bomb.
7. Brute force ciblé du mot de passe.
8. Connexion au compte et récupération du flag.

## Techniques utilisées

* OSINT (Open Source Intelligence)
* Brute Force
* Manipulation de requêtes HTTP

## Outils utilisés

* Burp Suite (Intruder)
* Moteur de recherche
* Navigateur web

## Vulnérabilités

### 1. Mot de passe faible

* Nom : Weak Password Policy
* Composant affecté : Système d’authentification
* Sévérité : Élevée

Le mot de passe utilisé est trop simple et prévisible, ce qui le rend vulnérable aux attaques par brute force.

### 2. Absence de protection contre le brute force

* Nom : Missing Rate Limiting
* Composant affecté : Authentification
* Sévérité : Élevée

L’application ne limite pas le nombre de tentatives de connexion, permettant l’utilisation d’outils automatisés.

## Risques

1. Compromission de comptes utilisateurs.
2. Accès non autorisé aux données personnelles.
3. Usurpation d’identité.

## Actions et Recommandations

1. Mettre en place une politique de mot de passe plus stricte.
2. Implémenter un mécanisme de limitation du nombre de tentatives.
3. Ajouter un CAPTCHA ou un délai après plusieurs échecs de connexion.
