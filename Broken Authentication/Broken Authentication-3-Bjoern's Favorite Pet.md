# Rapport Bjoren's Favorite Pet

## Mes Recherches

Pour ce challenge, j’ai commencé par regarder la question de sécurité utilisée pour la réinitialisation du mot de passe du compte Bjoren.  
La question était : *Quel est le nom de son animal préféré ?*

Dans un premier temps, j’ai cherché si Bjoren avait laissé des indices directement sur le site.  
J’ai parcouru les reviews des différents produits afin de voir s’il avait commenté quelque chose, mais je n’ai rien trouvé d’exploitable.

J’ai alors décidé de me renseigner sur l’identité de Bjoren.  
En effectuant une recherche avec les mots-clés `bjoren oswap`, je suis tombée sur une personne nommée Bjoern Kimminich.

J’ai ensuite recherché sa présence sur les réseaux sociaux avec :  
`bjoern kimminich social media`

Cela m’a permis de trouver des comptes sur X (Twitter) et Instagram.

Je me suis rendue sur son compte Instagram et j’ai analysé ses publications à la recherche d’un animal.  
J’ai rapidement repéré un post contenant un chat.

En regardant les commentaires sous ce post, j’ai vu qu’une personne mentionnait que le chat s’appelait Zaya.

J’ai donc utilisé Zaya comme réponse à la question de sécurité lors de la procédure de réinitialisation du mot de passe de Bjoren.

Cette réponse étant correcte, j’ai pu réinitialiser le mot de passe du compte et valider le challenge.

## Méthodologie

### Étapes suivies

1. Identification de la question de sécurité utilisée pour la réinitialisation du mot de passe.
2. Recherche d’indices directement sur le site (reviews).
3. Recherche d’informations publiques sur Bjoren (OSINT).
4. Identification de Bjoern Kimminich.
5. Recherche de ses réseaux sociaux.
6. Analyse de son compte Instagram.
7. Identification du nom de son animal préféré.
8. Réinitialisation du mot de passe avec la réponse trouvée.

## Techniques utilisées

* OSINT (Open Source Intelligence)
* Recherche sur les réseaux sociaux

## Outils utilisés

* Moteur de recherche
* Réseaux sociaux (Instagram, X)
* Navigateur web

## Vulnérabilités

### 1. Question de sécurité faible

* Nom : Weak Security Question
* Composant affecté : Réinitialisation de mot de passe
* Sévérité : Élevée

La question de sécurité repose sur une information personnelle facilement trouvable publiquement.

## Risques

1. Compromission de comptes utilisateurs.
2. Accès non autorisé aux données personnelles.
3. Perte de confiance des utilisateurs.

## Actions et Recommandations

1. Supprimer l’utilisation de questions de sécurité basées sur des informations personnelles.
2. Utiliser des mécanismes de réinitialisation par email avec token unique.
3. Sensibiliser les utilisateurs au partage d’informations personnelles sur les réseaux sociaux.
