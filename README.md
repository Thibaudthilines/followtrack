# FOLLOWTRACK

Outil web pour analyser tes abonnés et abonnements Instagram à partir de ton export officiel.

## Ce que fait FOLLOWTRACK

- Lit l'archive ZIP téléchargée depuis Instagram (format JSON ou HTML)
- Affiche les comptes qui ne te suivent pas en retour
- Compare avec ton import précédent pour repérer les nouveaux abonnés et les désabonnements
- Liste aussi les comptes que tu ne suis pas en retour
- Pseudos cliquables (ouvre le profil), recherche, et bouton « Il me suit » pour écarter un faux résultat
- Exporte les résultats en CSV (compatible Excel)

## Utilisation

1. Dans Instagram : Centre de comptes → Vos informations et autorisations → Télécharger vos informations
2. Choisis « Abonnés et abonnements » et le format **JSON**
3. Ouvre `index.html` dans ton navigateur (ou la page GitHub Pages du projet) et dépose le ZIP

## Confidentialité

Tout le traitement se fait dans ton navigateur : aucun fichier n'est envoyé à un serveur.
La liste de tes abonnés est mémorisée localement (`localStorage`) pour permettre la comparaison entre deux imports. Le bouton « Effacer les données » la supprime.
Ne donne jamais ton mot de passe Instagram à une application tierce.

## Technique

Une seule page HTML/CSS/JavaScript, sans framework. La bibliothèque [JSZip](https://stuk.github.io/jszip/) (v3.10.1) lit l'archive.

## Avertissement

Projet indépendant, non affilié à Instagram ou Meta.
