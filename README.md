# Checkpoint Algorithms
## Description

Ce projet contient un algorithme qui lit une phrase caractère par caractère jusqu'au point final (`.`).

L'algorithme calcule :

* La longueur de la phrase (nombre de caractères).
* Le nombre de mots (les mots sont séparés par un seul espace).
* Le nombre de voyelles dans la phrase.

## Variables utilisées

* **Car** : variable de type caractère utilisée pour lire la phrase caractère par caractère.
* **Longueur** : compteur du nombre de caractères.
* **Mots** : compteur du nombre de mots.
* **Voyelles** : compteur du nombre de voyelles.

## Fonctionnement

1. Lire un caractère.
2. Tant que le caractère n'est pas un point (`.`) :

   * Incrémenter le compteur de longueur.
   * Si le caractère est un espace, incrémenter le compteur de mots.
   * Si le caractère est une voyelle, incrémenter le compteur de voyelles.
   * Lire le caractère suivant.
3. Afficher les résultats.

## Fichiers du projet

* `algorithm.txt` : contient l'algorithme en pseudo-code.
* `README.md` : description du projet.

## Auteur

Asma
