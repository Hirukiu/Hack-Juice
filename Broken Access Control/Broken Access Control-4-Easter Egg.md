# Rapport Easter Egg

## Mes Recherches

Pour ce challenge, j’ai exploré les différentes pages du site afin de vérifier s’il existait des ressources non directement visibles depuis l’interface principale.

En inspectant le site, j’ai découvert un lien pointant vers le fichier suivant :
`https://ctf.juice.cyber.epitest.eu/ftp/legal.md`

J’ai ensuite retiré le fichier `legal.md` de l’URL afin de tester l’accès au dossier parent `/ftp/`. Cette manipulation m’a permis d’accéder à un explorateur de fichiers, contenant plusieurs fichiers, dont un fichier nommé eastere.gg.

En parallèle, lors du challenge Poison Null Byte, j’avais appris qu’il était parfois possible d’ouvrir des fichiers avec une extension incorrecte en utilisant la technique de Null Byte Injection.

J’ai donc tenté d’ouvrir le fichier en utilisant l’URL suivante :

eastere.gg%2500.pdf

Cependant, cette tentative n’a pas fonctionné, car le visualiseur PDF refusait de charger le fichier.

J’ai alors essayé d’utiliser une extension .md à la place. Cette fois, la technique a fonctionné : le serveur a interprété le fichier comme un document Markdown, ce qui m’a permis d’afficher le contenu du fichier eastere.gg, malgré sa véritable extension.

## Méthodologie

### Étapes suivies

1. Accès au dossier `/ftp/` via l’URL publique.
2. Identification du fichier `eastere.gg` dans l’explorateur de fichiers.
3. Ajout d’un null byte encodé en double `%2500` dans l’URL.
4. Ajout d’une extension autorisée `.md` après le null byte.
5. Renvoi de la requête modifiée.
6. Lecture du contenu du fichier `eastere.gg`.

### Techniques utilisées

* Enumeration de fichiers
* Bypass de restrictions d’extension
* Null Byte Injection

### Outils utilisés

* Navigateur web

## Vulnérabilités

### 1. Bypass des restrictions d’extension

* Nom : Null Byte Injection
* Composant affecté : Gestion des fichiers
* Sévérité : Moyenne

Le serveur ne valide pas correctement les extensions de fichiers lors de leur ouverture.

### 2. Mauvaise validation des entrées

* Nom : Improper Input Validation
* Composant affecté : Backend
* Sévérité : Moyenne

Les paramètres envoyés dans l’URL peuvent être manipulés sans contrôle suffisant.

### 3. Exposition de fichiers internes

* Nom : Information Disclosure
* Composant affecté : Serveur de fichiers
* Sévérité : Faible à Moyenne

Des fichiers internes peuvent être rendus accessibles à des utilisateurs non autorisés.

## Risques

1. Accès à des fichiers non prévus
   Des utilisateurs peuvent consulter des fichiers qui ne devraient pas être publics.

2. Divulgation d’informations internes
   Le contenu des fichiers peut révéler des informations sur l’application.

3. Facilitation d’autres attaques
   Ces informations peuvent être utilisées pour préparer des attaques plus avancées.

## Actions et Recommandations

1. Restreindre l’accès aux répertoires sensibles.
2. Vérifier strictement les extensions de fichiers autorisées.
3. Mettre en place des permissions serveur adaptées.
