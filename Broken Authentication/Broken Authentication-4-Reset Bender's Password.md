# Rapport Reset Bender's Password

## Mes Recherches

Pour ce challenge, j’ai commencé par identifier la question de sécurité utilisée pour la réinitialisation du mot de passe du compte de Bender.  
La question était : *Dans quelle entreprise as-tu travaillé pour la première fois ?*

En analysant les avis (reviews) sur le site, j'ai remarqué que Bender mentionnait un certain "Fry". Une recherche sur les noms "Bender" et "Fry" m'a permis de confirmer qu'il s'agissait de personnages de la série d'animation *Futurama*.

J'ai alors effectué des recherches sur le passé professionnel du personnage Bender (Bender Bending Rodríguez). Mes premières recherches indiquaient que Bender avait été fabriqué par la **Mom's Friendly Robot Company** (souvent appelée **Mom Corp**).

J'ai tenté d'utiliser Burp Suite Intruder pour tester plusieurs variantes de ce nom (Mom Corp, Mom's Corp, etc.), mais aucune réponse n'a été acceptée. En approfondissant mes recherches sur l'histoire du personnage, j'ai réalisé que bien qu'il y ait été construit, sa première véritable expérience de travail consistait à tordre des poutres métalliques pour la fabrication de cabines de suicide (*Suicide Booths*).

Cette information m'a menée vers le nom de l'entreprise : **Stop'n'Drop**.

J’ai utilisé **Stop'n'Drop** comme réponse à la question de sécurité, ce qui a fonctionné et m’a permis de réinitialiser le mot de passe du compte de Bender et de valider le challenge.

## Méthodologie

### Étapes suivies

1. Identification de la question de sécurité de réinitialisation.
2. Analyse des reviews et identification des références culturelles (Futurama).
3. Recherche OSINT sur l'histoire du personnage de Bender.
4. Test de plusieurs noms d'entreprises via Burp Suite Intruder.
5. Identification de l'entreprise liée aux "Suicide Booths".
6. Utilisation de la réponse "Stop'n'Drop" pour valider le challenge.

## Techniques utilisées

* OSINT (Open Source Intelligence)
* Analyse de références culturelles
* Bruteforce ciblé (via Burp Suite Intruder)

## Outils utilisés

* Moteur de recherche
* Burp Suite
* Navigateur web

## Vulnérabilités

### 1. Question de sécurité basée sur des informations publiques

* Nom : Weak Security Question
* Composant affecté : Réinitialisation de mot de passe
* Sévérité : Élevée

La question de sécurité repose sur une information de culture populaire facilement trouvable via des recherches publiques.

## Risques

1. Compromission de comptes utilisateurs.
2. Accès non autorisé aux données personnelles.
3. Usurpation d’identité.

## Actions et Recommandations

1. Éviter les questions de sécurité basées sur des informations personnelles ou culturelles publiques.
2. Utiliser des tokens de réinitialisation envoyés par email.
3. Limiter le nombre de tentatives de réponse aux questions de sécurité (Rate Limiting).
