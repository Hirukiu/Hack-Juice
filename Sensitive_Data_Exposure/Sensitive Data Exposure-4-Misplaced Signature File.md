# Rapport Misplaced Signiature File

## Mes Recherches

Pour ce challenge, j’ai exploré les différentes pages du site afin de vérifier s’il existait des ressources non directement visibles depuis l’interface principale.

En inspectant le site, j’ai découvert un lien pointant vers le fichier suivant :

`https://ctf.juice.cyber.epitest.eu/ftp/legal.md`

J’ai ensuite retiré le fichier `legal.md` de l’URL afin de tester l’accès au dossier parent `/ftp/`. Cette manipulation m’a permis d’accéder à un explorateur de fichiers, contenant plusieurs fichiers.

Cependant, certains fichiers n’étaient pas accessibles directement en raison de leur extension.

En parallèle, lors du challenge Poison Null Byte, j’avais appris qu’il était parfois possible d’ouvrir des fichiers avec une extension incorrecte en utilisant la technique de Null Byte Injection.

J’ai donc tenté d’accéder aux fichiers normalement inaccessibles en ajoutant un null byte encodé (`%00`, puis double encodage `%2500`) suivi d’une extension autorisée.

Grâce à cette technique, le serveur acceptait l’extension ajoutée, mais ouvrait en réalité le fichier original. C’est ainsi que j’ai pu accéder aux fichier caché et récupérer le flag du challenge.

### Étapes suivies

1. Exploration des pages du site.
2. Découverte d’un fichier accessible via le dossier `/ftp/`.
3. Identification de fichiers non accessibles.
4. Utilisation de la technique de Null Byte Injection.
5. Accès au fichier caché et récupération du flag.

### Techniques utilisées

* Directory Enumeration
* Null Byte Injection

### Outils utilisés

* Navigateur web

## Vulnérabilités

### 1. Mauvaise gestion des extensions de fichiers

* Nom : Improper File Extension Validation
* Composant affecté : Explorateur de fichiers
* Sévérité : Moyenne

Le serveur ne valide pas correctement les extensions des fichiers demandés.

### 2. Vulnérabilité au Null Byte Injection

* Nom : Null Byte Injection
* Composant affecté : Backend / Système de fichiers
* Sévérité : Élevée

Le serveur interprète incorrectement les caractères null byte, permettant de contourner les contrôles.

## Risques

1. Accès à des fichiers sensibles
   Un attaquant peut lire des fichiers non prévus pour être publics.

2. Divulgation d’informations internes
   Les fichiers internes peuvent révéler des données sensibles.

3. Facilitation d’autres attaques
   Ces informations peuvent être utilisées pour exploiter d’autres failles.

## Actions et Recommandations

1. Bloquer strictement les caractères null byte.
2. Valider les extensions côté serveur.
3. Restreindre l’accès aux répertoires sensibles.
