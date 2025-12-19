# Rapport Nested Easter Egg

## Mes Recherches

Pour ce challenge, j’ai d’abord dû réussir le challenge Easter Egg. Le fichier obtenu à la fin de ce premier challenge indiquait clairement qu’il ne s’agissait pas du véritable easter egg et fournissait une chaîne encodée à analyser :

`L2d1ci9xcmlmL25lci9mYi9zaGFhbC9ndXJsL3V2cS9uYS9ybmZncmUvcnR0L2p2Z3V2YS9ndXIvcm5mZ3JlL3J0dA==`

Cette chaîne ressemblait fortement à une donnée encodée. Je me suis donc rendu sur un site regroupant plusieurs outils de décodage CTF afin de tester différents formats d’encodage.

Le format qui semblait le plus pertinent était le Base64. Après décodage, j’ai obtenu la chaîne suivante :

`/gur/qrif/ner/fb/shaal/gurl/uvq/na/rnfgre/rtt/jvguva/gur/rnfgre/rtt`

Cette chaîne ressemblait à une URL. J’ai donc tenté de l’utiliser directement dans la barre d’adresse du navigateur, mais cela n’a pas fonctionné.

En observant la structure des mots, j’ai d’abord pensé qu’il pouvait s’agir d’un anagramme, mais aucune combinaison logique n’apparaissait. J’ai ensuite compris qu’il s’agissait plutôt d’un texte chiffré, ce qui m’a orientée vers un chiffrement de César.

Je me suis rendu sur un outil de décodage César en ligne et j’ai testé plusieurs décalages. En essayant un décalage de 13, j’ai obtenu une URL parfaitement lisible :

`/the/devs/are/so/funny/they/hid/an/easter/egg/within/the/easter/egg`

J’en ai déduit qu’il s’agissait du chemin correct. J’ai donc accédé à l’URL complète suivante :

`https://ctf.juice.cyber.epitest.eu/the/devs/are/so/funny/they/hid/an/easter/egg/within/the/easter/egg`

Cette action m’a permis de récupérer le flag final du challenge.

## Méthodologie

### Étapes suivies

1. Validation du challenge Easter Egg.
2. Récupération de la chaîne encodée fournie.
3. Décodage de la chaîne en Base64.
4. Décodage César avec un décalage de 13.
5. Accès à l’URL finale et récupération du flag.

### Techniques utilisées

* Décodage Base64
* Chiffrement de César
* Analyse de chaînes encodées

### Outils utilisés

* Navigateur web
* Outils de décodage en ligne

## Vulnérabilités

### 1. Divulgation d’informations par ressources cachées

* Nom : Information Disclosure
* Composant affecté : Contenu web / Fichiers cachés
* Sévérité : Faible à Moyenne

Des informations sensibles ou secrètes sont accessibles via des chemins non documentés.

## Risques

1. Accès non autorisé à des ressources cachées
   Un utilisateur peut accéder à des contenus internes.

## Actions et Recommandations

1. Ne pas stocker d’informations sensibles dans des chemins accessibles publiquement.
2. Mettre en place des contrôles d’accès sur les ressources internes.
