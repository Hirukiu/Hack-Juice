# Rapport Poison Null Byte

## Mes Recherches

Pour ce challenge, j’ai exploré les différentes pages du site afin d’identifier des ressources qui ne seraient pas directement accessibles depuis l’interface principale.

En inspectant le site, j’ai découvert un lien pointant vers le fichier suivant :
`https://ctf.juice.cyber.epitest.eu/ftp/legal.md`

J’ai ensuite retiré le fichier `legal.md` de l’URL afin de tester l’accès au dossier parent `/ftp/`. Cette manipulation m’a permis d’accéder à un explorateur de fichiers, contenant plusieurs fichiers.

Cependant, cet explorateur n’autorisait la lecture que des fichiers possédant les extensions .md et .pdf. Les autres fichiers étaient présents, mais inaccessibles.

J’ai alors effectué des recherches sur internet concernant le terme Poison Null Byte, et je suis tombé sur plusieurs articles traitant de la Null Byte Injection.

J’ai cherché à comprendre précisément le fonctionnement de cette vulnérabilité. J’ai appris qu’un null byte pouvait parfois être utilisé pour tromper le serveur lors des vérifications d’extension de fichiers.

Le principe est que le serveur valide l’extension ajoutée après le null byte, mais qu’au moment de l’ouverture ou du traitement du fichier, tout ce qui se trouve après ce caractère est ignoré. Le serveur tente alors d’ouvrir le fichier réel, sans tenir compte de l’extension ajoutée.

J’ai donc commencé par tester l’injection d’un null byte encodé en URL avec `%00`, en ajoutant une extension autorisée à la fin du nom de fichier. Cependant, cette tentative n’a pas fonctionné.

J’ai ensuite testé plusieurs variantes, notamment `/0` et d’autres formats similaires, mais sans succès.

Après plusieurs essais, j’ai tenté d’encoder le null byte une seconde fois. Le `%00` encodé une seconde fois devient `%2500` (`%25` représentant le caractère `%` encodé).

C’est à ce moment-là que l’attaque a fonctionné : le serveur a accepté l’extension ajoutée, tout en affichant le contenu du fichier original, pourtant non autorisé.

## Méthodologie

### Étapes suivies

1. Exploration manuelle des pages du site.
2. Découverte d’un lien menant à un fichier dans le dossier `/ftp/`.
3. Accès au répertoire parent afin d’identifier les fichiers disponibles.
4. Observation des restrictions d’extension imposées par l’explorateur de fichiers.
5. Recherche documentaire sur la vulnérabilité Poison Null Byte.
6. Tests d’injection de null byte encodé `%00`.
7. Tests de différentes variantes d’encodage.
8. Utilisation d’un double encodage du null byte `%2500`.
9. Accès à un fichier non autorisé grâce à la vulnérabilité.

### Techniques utilisées

* Enumeration de fichiers et répertoires
* Bypass de restrictions d’extension
* Null Byte Injection

### Outils utilisés

* Navigateur web
* Moteur de recherche
* Connaissances en encodage URL

## Vulnérabilités

### 1. Null Byte Injection

* Nom : Null Byte Injection
* Composant affecté : Gestion des fichiers / Contrôle des extensions
* Sévérité : Élevée

Le serveur effectue une vérification incorrecte des extensions de fichiers, permettant l’accès à des fichiers non autorisés via l’injection d’un null byte encodé.

### 2. Mauvaise validation des entrées utilisateur

* Nom : Improper Input Validation
* Composant affecté : Backend
* Sévérité : Moyenne

Les paramètres fournis par l’utilisateur ne sont pas correctement filtrés ni normalisés avant leur traitement.

### 3. Exposition de fichiers sensibles

* Nom : Information Disclosure
* Composant affecté : Serveur de fichiers
* Sévérité : Élevée

Des fichiers potentiellement sensibles sont accessibles depuis un répertoire public.

## Risques

1. Accès non autorisé à des fichiers sensibles
   Possibilité de lire des fichiers qui ne devraient pas être accessibles publiquement.

2. Divulgation d’informations internes
   Exposition de documents pouvant contenir des informations techniques ou légales.

3. Aide à des attaques futures
   Les fichiers récupérés peuvent faciliter d’autres attaques plus critiques.

## Actions et Recommandations

1. Restreindre l’accès aux dossiers sensibles afin qu’ils ne soient pas accessibles publiquement.
2. Vérifier correctement les extensions de fichiers autorisées côté serveur.
3. Bloquer l’utilisation de caractères spéciaux et d’encodages suspects dans les paramètres.
