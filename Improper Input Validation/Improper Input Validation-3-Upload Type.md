# Rapport Upload Type

## Mes Recherches

Pour ce challenge, j’ai commencé par chercher les endroits où il était possible d’uploader des fichiers sur le site. J’en ai identifié deux :

* l’upload de la photo de profil,
* l’envoi de fichiers lors d’une réclamation / plainte.

J’ai choisi arbitrairement la fonctionnalité de réclamation.

En ouvrant le sélecteur de fichiers, j’ai remarqué qu’il n’y avait aucune contrainte claire, ou en tout cas pas les bonnes, concernant les extensions de fichiers autorisées.

J’ai alors testé l’upload de plusieurs types de fichiers qui ne devraient normalement pas être acceptés, comme :

* des fichiers `.md`,
* des fichiers `.url`,
* des fichiers `.key`.

À ma surprise, tous ces fichiers ont été acceptés sans aucun blocage. Cela m’a permis de constater que le type de fichier n’était pas correctement vérifié par l’application.

## Méthodologie

### Étapes suivies

1. Identification d’une fonctionnalité permettant l’upload de fichiers.
2. Sélection de l’upload via les réclamations.
3. Test de plusieurs extensions de fichiers non prévues.
4. Validation de l’upload de fichiers arbitraires.

### Techniques utilisées

* File Upload Abuse
* Bypass de restrictions de type de fichier
* Mauvaise validation des entrées

### Outils utilisés

* Navigateur web

## Vulnérabilités

### 1. Mauvaise validation du type de fichier

* Nom : Unrestricted File Upload
* Composant affecté : Système d’upload de fichiers
* Sévérité : Élevée

L’application ne vérifie pas correctement les extensions ou le type réel des fichiers envoyés.

### 2. Confiance excessive dans le client

* Nom : Client-Side Validation Only
* Composant affecté : Frontend / Backend
* Sévérité : Moyenne

Les contrôles semblent inexistants ou uniquement réalisés côté client.

## Risques

1. Upload de fichiers malveillants
   Un attaquant peut envoyer des fichiers dangereux.

2. Exposition de données sensibles
   Des fichiers internes peuvent être stockés sur le serveur.

3. Point d’entrée pour d’autres attaques
   Cette faille peut être combinée avec d’autres vulnérabilités.

## Actions et Recommandations

1. Restreindre strictement les extensions de fichiers autorisées.
