# Rapport Upload Size

## Mes Recherches

Pour ce challenge, j’ai commencé par chercher les endroits où il était possible d’uploader des fichiers sur le site. J’en ai identifié deux :

* l’upload de la photo de profil,
* l’envoi de fichiers lors d’une réclamation / plainte.

J’ai choisi arbitrairement la fonctionnalité de réclamation, car elle semblait plus permissive.

Lors des tests, j’ai constaté que seuls les fichiers PDF et ZIP étaient acceptés. J’ai donc décidé de travailler avec un fichier PDF, qui me paraissait plus simple à manipuler.

Dans un premier temps, j’ai pensé utiliser une technique liée aux null bytes et aux marqueurs de fin de fichier. Je me suis donc renseignée sur la structure d’un fichier PDF et j’ai appris que la fin d’un PDF est marquée par la chaîne `%EOF` (End Of File).

J’ai alors créé un fichier PDF contenant `%EOF`, puis ajouté de nombreux caractères après afin de dépasser la limite des 100 KB imposée par le site. Cependant, lors de l’envoi, le site indiquait que le fichier était trop volumineux et refusait la soumission.

J’ai ensuite tenté de contourner la limitation côté client en désactivant les éléments HTML et les scripts empêchant le bouton de soumission de fonctionner. Même en envoyant la requête, cela n’a pas fonctionné.

À ce moment-là, j’ai ouvert le fichier PDF avec un éditeur de texte (Bloc-notes). J’ai constaté que le marqueur `%EOF` était bien présent à la toute fin du fichier. J’ai donc essayé d’ajouter des caractères après ce marqueur, puis de renvoyer le fichier, mais cela n’a toujours pas fonctionné.

J’étais toutefois persuadée que la solution passait par l’ajout de données après la fin logique du fichier.

J’ai donc intercepté une requête valide d’envoi de réclamation contenant un fichier PDF à l’aide de Burp Suite, et j’ai analysé son contenu. J’ai observé que le fichier était transmis en brut dans le corps de la requête, avec le `%EOF` visible.

À partir de là, j’ai modifié directement le contenu du fichier dans la requête interceptée, en ajoutant suffisamment de caractères après le `%EOF` pour dépasser la limite de 100 KB.

Après avoir renvoyé la requête modifiée, le serveur a accepté le fichier, ce qui m’a permis de valider le challenge.

## Méthodologie

### Étapes suivies

1. Identification d’une fonctionnalité permettant l’upload de fichiers.
2. Création d’un fichier PDF valide.
3. Interception d’une requête d’upload avec Burp Suite.
4. Ajout de données après le marqueur `%EOF`.
5. Renvoi de la requête modifiée.

### Techniques utilisées

* Interception et modification de requêtes HTTP
* Bypass de contrôle de taille de fichier
* Manipulation de fichiers PDF

### Outils utilisés

* Burp Suite
* Éditeur de texte (Bloc-notes)
* Navigateur web

## Vulnérabilités

### 1. Contrôle de taille de fichier insuffisant

* Nom : Improper Input Validation
* Composant affecté : Système d’upload de fichiers
* Sévérité : Moyenne

Le serveur ne valide pas correctement la taille réelle du fichier envoyé.

### 2. Confiance excessive dans les contrôles côté client

* Nom : Client-Side Validation Only
* Composant affecté : Frontend / Backend
* Sévérité : Élevée

Les restrictions de taille peuvent être contournées en modifiant directement la requête.

## Risques

1. Upload de fichiers volumineux
   Un attaquant peut saturer l’espace disque du serveur.

2. Déni de service
   Des fichiers très lourds peuvent impacter les performances.

3. Contournement d’autres protections
   Cette faille peut être combinée avec d’autres attaques liées à l’upload.

## Actions et Recommandations

1. Vérifier la taille des fichiers côté serveur.
2. Refuser toute requête dépassant la limite définie.
3. Ne pas se baser uniquement sur les contrôles côté client.
4. Limiter la taille maximale acceptée au niveau de l’API.
5. Tester régulièrement les fonctionnalités d’upload.
