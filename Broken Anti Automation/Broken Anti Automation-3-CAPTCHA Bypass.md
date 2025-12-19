# Rapport CAPTCHA Bypass

## Mes Recherches

Pour ce challenge, j’ai d’abord essayé d’envoyer manuellement plusieurs reviews en moins de 20 secondes, cette méthode étant trop lente et peu efficace, j’ai rapidement abandonné.

J’ai ensuite décidé d’intercepter la requête envoyée lors de la publication d’une review à l’aide de Burp Suite.

Après avoir intercepté une requête valide, je l’ai envoyée dans l’outil Repeater. À partir de cette requête, je l’ai renvoyée plusieurs fois de suite et très rapidement, sans modifier son contenu.

J’ai constaté que toutes les requêtes étaient acceptées par le serveur, ce qui m’a permis d’envoyer un grand nombre de reviews en très peu de temps, sans jamais être bloquée.

Cela m’a permis de confirmer que la protection CAPTCHA ou la limitation côté serveur pouvait être contournée facilement.

## Méthodologie

### Étapes suivies

1. Interception d’une requête valide d’envoi de review avec Burp Suite.
2. Envoi de la requête interceptée dans l’outil Repeater.
3. Renvoi rapide et répété de la même requête.
4. Publication de multiples reviews sans blocage.

### Techniques utilisées

* Interception et répétition de requêtes HTTP
* CAPTCHA Bypass

### Outils utilisés

* Burp Suite
* Navigateur web

## Vulnérabilités

### 1. CAPTCHA contournable

* Nom : CAPTCHA Bypass
* Composant affecté : Système de publication de reviews
* Sévérité : Moyenne à Élevée

Le CAPTCHA ou le mécanisme de protection n’est pas vérifié correctement côté serveur.

### 2. Absence de limitation de requêtes

* Nom : Missing Rate Limiting
* Composant affecté : API de reviews
* Sévérité : Élevée

Le serveur accepte un nombre illimité de requêtes envoyées en très peu de temps.

### 3. Confiance excessive côté client

* Nom : Broken Access Control
* Composant affecté : Backend
* Sévérité : Moyenne

Le serveur fait confiance à une requête valide sans vérifier son contexte ou sa fréquence.

## Risques

1. Spam massif de reviews
   Un attaquant peut publier un grand nombre de messages en très peu de temps.

2. Dégradation de l’expérience utilisateur
   Les avis deviennent inutilisables à cause du spam.

3. Atteinte à la crédibilité de la plateforme
   Les protections étant inefficaces, la confiance dans le système diminue.

## Actions et Recommandations

1. Changer le system de CAPTCHA côté serveur trop simpliste.
2. Mettre en place une limitation du nombre de requêtes par utilisateur.
3. Bloquer ou ralentir les requêtes répétées trop rapidement.
4. Ajouter des délais entre deux publications de reviews.
