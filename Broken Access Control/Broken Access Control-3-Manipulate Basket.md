# Rapport Basket ID Tampering

## Mes Recherches

Pour ce challenge, j’ai commencé par intercepter la requête envoyée lors de l’ajout d’un nouvel objet dans mon panier à l’aide de Burp Suite.

Après avoir intercepté la requête, je l’ai analysée afin de comprendre son fonctionnement. J’ai alors remarqué le champ "BasketId": "X" dans le corps de la requête,

J’ai supposé que le BasketId correspondait à l’identifiant du panier associé à un utilisateur.

J’ai donc tenté de modifier cette valeur en mettant un autre identifiant aléatoire, afin de voir si je pouvais ajouter un objet dans le panier d’un autre utilisateur. Cependant, cette tentative a échoué et le serveur m’a retourné le message d’erreur :

"error": "Invalid BasketId"

J’ai ensuite essayé de modifier le token d’authentification, mais cela n’a pas fonctionné non plus.

J’ai alors testé plusieurs autres solutions, comme :

* supprimer complètement le champ `BasketId`,
* ajouter un champ `UserId`,
* ou tenter d’utiliser un identifiant inexistant.

Aucune de ces tentatives n’a fonctionné.

Finalement, j’ai essayé de redéfinir le champ `BasketId` une seconde fois dans le corps de la requête, avec un autre identifiant.

C’est cette tentative qui a fonctionné : après avoir renvoyé la requête modifiée, l’objet a été ajouté dans le panier d’un autre utilisateur, sans aucune vérification supplémentaire.

## Méthodologie

### Étapes suivies

1. Interception de la requête d’ajout d’un produit au panier avec Burp Suite.
2. Analyse du corps de la requête envoyée au serveur.
3. Crée un segond champ `BasketId` avec un different Id.
4. Renvoi de la requête modifiée.

### Techniques utilisées

* Interception et modification de requêtes HTTP
* Parameter Tampering
* IDOR (Insecure Direct Object Reference)

### Outils utilisés

* Burp Suite
* Navigateur web

## Vulnérabilités

### 1. Mauvaise gestion du BasketId

* Nom : Broken Access Control
* Composant affecté : Système de panier (Basket)
* Sévérité : Élevée

Le serveur ne vérifie pas que le panier ciblé appartient bien à l’utilisateur authentifié.

### 2. Paramètres dupliqués non contrôlés

* Nom : Improper Input Validation
* Composant affecté : Backend
* Sévérité : Moyenne

Le serveur accepte plusieurs fois le même paramètre sans vérifier sa cohérence.

### 3. Contrôle d’accès insuffisant

* Nom : Broken Access Control
* Composant affecté : API de gestion du panier
* Sévérité : Élevée

Un utilisateur peut interagir avec les ressources d’un autre utilisateur.

## Risques

1. Modification du panier d’autres utilisateurs
   Un attaquant peut ajouter ou modifier des produits dans le panier d’un autre client.

2. Atteinte à l’expérience utilisateur
   Les paniers peuvent contenir des produits non souhaités.

3. Impact financier potentiel
   Des commandes peuvent être faussées ou manipulées.

## Actions et Recommandations

1. Associer le panier uniquement à l’utilisateur authentifié côté serveur.
2. Refuser les requêtes contenant des paramètres dupliqués.
3. Vérifier les droits avant toute modification de panier.
