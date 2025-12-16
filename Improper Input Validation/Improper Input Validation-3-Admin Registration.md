# Rapport Admin Registration

## Mes Recherches

Pour ce challenge, j’ai commencé par essayer de créer un compte avec une adresse e-mail classique comme `admin@gmail.com`, afin de voir si cela pouvait me donner des droits particuliers. Cette tentative n’a rien donné.

Par la suite, un ami m’a présenté l’outil Burp Suite et m’a expliqué son utilité pour analyser les requêtes HTTP.

J’ai donc créé un compte normalement et j’ai intercepté la requête d’inscription à l’aide de Burp Suite. J’ai ensuite envoyé cette requête dans l’outil Repeater afin de pouvoir la modifier et la renvoyer plusieurs fois.

Après plusieurs essais sans résultat, j’ai simplement observé attentivement le contenu de la requête et surtout la réponse du serveur. C’est à ce moment-là que j’ai remarqué la présence du champ suivant dans le corps de la requête :

"role":"customer"

En analysant cette information, j’ai compris que le rôle de l’utilisateur était directement défini côté client lors de l’inscription.

J’ai alors modifié le corps de la requête en ajoutant la valeur :

"role":"admin"

J’ai désactivé l’intercepteur et renvoyé la requête modifiée.

L’inscription a alors fonctionné avec le rôle administrateur. J’ai ainsi pu créer un compte avec des droits admin, sans aucune vérification côté serveur.

## Méthodologie

### Étapes suivies

1. Interception de la requête d’inscription avec Burp Suite.

2. Envoi de la requête interceptée dans l’outil Repeater.

3. Modification du corps de la requête en ajoutant le champ "role":"admin".

4. Renvoi de la requête modifiée au serveur.

### Techniques utilisées

* Interception de requêtes HTTP
* Modification de paramètres côté client
* Bypass de contrôle de privilèges

### Outils utilisés

* Burp Suite
* Navigateur web

## Vulnérabilités

### 1. Mauvaise gestion des rôles utilisateurs

* Nom : Broken Access Control / Privilege Escalation
* Composant affecté : Système d’inscription / Backend
* Sévérité : Critique

Le rôle utilisateur est défini côté client et accepté tel quel par le serveur, sans aucune vérification.

### 2. Absence de validation côté serveur

* Nom : Improper Input Validation
* Composant affecté : API d’inscription
* Sévérité : Élevée

Le serveur ne vérifie pas la cohérence ni la légitimité des valeurs envoyées par le client.

### 3. Élévation de privilèges

* Nom : Privilege Escalation
* Composant affecté : Gestion des comptes utilisateurs
* Sévérité : Critique

Un utilisateur standard peut obtenir des droits administrateur lors de l’inscription.

## Risques

1. Prise de contrôle complète de l’application
   Un attaquant peut créer un compte administrateur et gérer l’ensemble du système.

2. Suppression ou modification de données
   Les droits administrateur permettent d’altérer des données sensibles.

3. Atteinte à la réputation
   Une faille aussi simple nuit fortement à la crédibilité de l’application.

## Actions et Recommandations

1. Définir les rôles utilisateurs uniquement côté serveur.
2. Empêcher toute modification du rôle lors de l’inscription.
3. Attribuer par défaut un rôle utilisateur standard.
