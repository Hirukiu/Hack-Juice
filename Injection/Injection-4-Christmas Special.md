# Rapport Christmas Spécial

## Mes Recherches

Pour ce challenge, j’ai rapidement compris qu’il était lié à une injection SQL permettant d’afficher des produits normalement indisponibles ou supprimés.

J’ai donc intercepté, à l’aide de Burp Suite, une requête permettant d’afficher la liste des produits.  
Une fois la requête envoyée dans le Repeater, j’ai modifié le paramètre de recherche afin d’y injecter la payload suivante :

`xyz') OR TRUE);#`  
(encodée en URL)

Après l’envoi de cette requête, le serveur m’a renvoyé l’intégralité des produits, y compris ceux qui n’étaient plus disponibles à l’achat.

Parmi les résultats, j’ai remarqué un produit particulier nommé :  
christmas Super-Surprise-Box (2014 Edition)  
avec l’ID 10.

J’ai ensuite intercepté une requête permettant d’ajouter un produit au panier.  
Dans cette requête, j’ai remplacé l’ID du produit par 10.

Après l’envoi de la requête modifiée, le produit christmas Super-Surprise-Box (2014 Edition) a bien été ajouté à mon panier, alors qu’il n’était normalement pas accessible.

Il ne me restait plus qu’à valider le panier, ce qui a permis de valider le challenge avec succès.

## Méthodologie

### Étapes suivies

1. Interception d’une requête d’affichage des produits.
2. Injection SQL dans le paramètre de recherche.
3. Récupération de la liste complète des produits, y compris ceux supprimés.
4. Identification du produit Christmas et de son ID.
5. Interception d’une requête d’ajout au panier.
6. Modification de l’ID du produit.
7. Ajout du produit non disponible au panier.
8. Validation du panier.

## Techniques utilisées

* SQL Injection
* Manipulation de requêtes HTTP

## Outils utilisés

* Burp Suite
* Navigateur web

## Vulnérabilités

### 1. Injection SQL

* Nom : SQL Injection  
* Composant affecté : Recherche / Affichage des produits  
* Sévérité : Critique  

Les entrées utilisateur ne sont pas correctement filtrées, ce qui permet de manipuler la requête SQL et d’afficher des produits supprimés ou cachés.

## Risques

1. Achat de produits supprimés ou non destinés à la vente.
2. Contournement des règles commerciales.
3. Pertes financières potentielles.

## Actions et Recommandations

1. Filtrer et préparer correctement les requêtes SQL.
2. Vérifier côté serveur la disponibilité réelle d’un produit avant son ajout au panier.
3. Bloquer toute interaction avec des produits supprimés.
