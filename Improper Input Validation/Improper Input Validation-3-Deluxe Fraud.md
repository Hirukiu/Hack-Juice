# Rapport Deluxe Fraud

## Mes Recherches

Pour ce challenge, j’ai intercepté une requête qui me semblait intéressante lors de ma navigation sur le site. Comme pour les autres challenges, j’ai utilisé Burp Suite afin d’analyser les requêtes envoyées par l’application.

J’ai remarqué une requête vers la route suivante :

`GET /rest/deluxe-membership`

J’ai alors décidé de tester une mauvaise gestion des méthodes HTTP. Pour cela, j’ai envoyé la requête interceptée dans l’outil Repeater, puis j’ai simplement modifié la méthode HTTP de GET vers POST, sans changer le reste de la requête.

Après avoir renvoyé la requête modifiée, le serveur a accepté l’action et le challenge a été validé. Cela montre que l’API ne vérifie pas correctement la méthode HTTP utilisée.

## Méthodologie

### Étapes suivies

1. Interception d’une requête liée à l’abonnement Deluxe avec Burp Suite.
2. Envoi de la requête interceptée dans l’outil Repeater.
3. Modification de la méthode HTTP de GET vers POST.
4. Renvoi de la requête modifiée.

### Techniques utilisées

* Interception de requêtes HTTP
* Manipulation des méthodes HTTP
* Broken Access Control

### Outils utilisés

* Burp Suite
* Navigateur web

## Vulnérabilités

### 1. Mauvaise gestion des méthodes HTTP

* Nom : Improper HTTP Method Handling
* Composant affecté : API REST – endpoint `/rest/deluxe-membership`
* Sévérité : Élevée

Le serveur accepte des méthodes HTTP non prévues pour une action sensible, ce qui permet de déclencher des fonctionnalités sans autorisation correcte.

### 2. Contrôle d’accès insuffisant

* Nom : Broken Access Control
* Composant affecté : Système d’abonnement
* Sévérité : Élevée

L’API ne vérifie pas correctement si l’utilisateur est autorisé à effectuer l’action demandée.

## Risques

1. Accès non autorisé à des fonctionnalités payantes
   Un utilisateur peut activer un abonnement Deluxe sans paiement.

2. Pertes financières
   L’exploitation de cette faille peut entraîner un manque à gagner pour l’entreprise.

3. Atteinte à la crédibilité du service
   Les utilisateurs peuvent contourner les règles prévues par la plateforme.

## Actions et Recommandations

1. Bloquer toute requête utilisant une méthode non prévue.
2. Mettre en place des contrôles côté serveur pour les actions sensibles.
