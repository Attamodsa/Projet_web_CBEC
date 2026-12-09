# CampusBook — Journal de progression

Groupe CBEC — Eduardo COSTA PAULO (EC) & Calvin BERNARDO (CB)
Dépôt Git : https://github.com/Attamodsa/Projet_web_CBEC

---

## 1. Étapes du travail

| Date | Livrable | Travail réalisé | Membres |
|---|---|---|---|
| 05/11/2026 | **D00** — organisation | Création du dépôt Git, répartition des tâches, planning, difficultés prévues | EC + CB |
| 11/11/2026 | **D01** — conception | Dossier de conception : règles métier R1 à R7, maquettes des trois pages, structure des objets (salle, réservation), méthode de détection des conflits, organisation des fichiers JavaScript, scénarios de test T1 à T13 | EC + CB |
| 21 – 23/11/2026 | **D02** — catalogue | Pages HTML, CSS (base, mise en page, composants, responsive), données des 8 salles, catalogue généré en JavaScript, recherche, filtres combinables, tri, réinitialisation, compteur de salles affichées | EC (catalogue, filtres, compteur) + CB (HTML / CSS, données) |
| 27/11/2026 | **D03** — réservation | Formulaire de réservation, validation R1 à R6, détection des conflits (R6), enregistrement dans le `localStorage`, page « Mes réservations » (onglets, détails, annulation R7), disponibilité dans le catalogue, tests automatiques T1 à T29 | CB (réservation, conflits, stockage, Mes réservations) + EC (disponibilité dans le catalogue) |
| 03 – 06/12/2026 | Préparation D04 | Relecture complète du code : CB réécrit et commente les fichiers principaux (`temps.js`, `salles.js`, `stockage.js`, `reservations.js`) ; document d'explication de `catalogue.js` et `compteurs.js` pour EC | CB → EC |
| 06 – 09/12/2026 | **D04** — version finale | Comparaison avec le cahier des charges ; ajout de la recherche dans « Mes réservations » et de l'indicateur de salles disponibles ; vérifications de l'expérience utilisateur (clavier, mobile, console) ; tableau des dix tests finaux ; README, journal, document de conception final | CB (code et documents) + EC (relecture) |
| 10/12/2026 | Soutenance | Présentation, démonstration, questions techniques | EC + CB |

---

## 2. Contribution de chaque membre

**Eduardo COSTA PAULO**
- Page catalogue (`js/pages/catalogue.js`) : création des cartes à partir d'un `<template>`, recherche, filtres (capacité, équipements, bâtiment, disponibilité), tri, réinitialisation.
- Compteur dynamique des salles affichées (`js/ui/compteurs.js`).
- Participation à la conception (D00, D01) et aux tests du catalogue.

**Calvin BERNARDO**
- Règles métier et conflits horaires (`js/services/reservations.js`, `js/utils/temps.js`).
- Conservation des données (`js/services/stockage.js`).
- Formulaire de réservation (`js/pages/reservation.js`) et page « Mes réservations » (`js/pages/mes-reservations.js`).
- Tests automatiques (`tests/`).
- D04 : recherche dans « Mes réservations », indicateur de salles disponibles, tests finaux, documentation.

**Ensemble :** conception (D00, D01), maquettes, données des salles, mise en page CSS, préparation de la soutenance.

L'utilisation d'outils d'IA est déclarée dans le `README.md`.

---

## 3. Difficultés techniques rencontrées et solutions

| Étape | Difficulté | Solution |
|---|---|---|
| D03 | Comparer des heures sous forme de texte est faux (`"9:00" > "10:00"` est vrai). | Toutes les heures sont converties en minutes avec `enMinutes()` avant d'être comparées. |
| D03 | Avec `<=`, deux réservations consécutives (10:00 – 12:00 puis 12:00 – 13:00) étaient refusées. | Comparaisons strictes dans `seChevauchent()` : `debutA < finB && debutB < finA`. |
| D03 | Les réservations gardées dans une variable étaient perdues en changeant de page. | Enregistrement dans le `localStorage` (JSON) ; chaque page relit le stockage avant d'afficher. |
| D03 | `toISOString()` donne la date en heure UTC : entre minuit et 1 h, la « date du jour » était celle de la veille. | Fonction `dateISO()` qui construit la date en heure locale. |
| D03 | La validation HTML (`min`, `max`, `step`) ne suffit pas et peut être contournée. | Toutes les règles sont vérifiées en JavaScript ; les attributs HTML servent seulement à guider la saisie. |
| D03 | Les tests donnaient des résultats différents selon le jour et modifiaient le vrai `localStorage`. | La date (« maintenant ») et le stockage sont des paramètres : les tests utilisent une date fixe et un faux stockage en mémoire. |
| D03 | La durée maximale est passée de 4 h (D01) à 3 h. | Valeur modifiée à un seul endroit (`HORAIRES.dureeMax`) ; le test T7 refait avec 09:30 – 12:30. |
| D04 | Le cahier des charges demande de retrouver une réservation par identifiant ou recherche : seul un filtre par salle existait. | Champ de recherche (numéro, nom, salle, motif) qui s'ajoute au filtre par salle et aux onglets. |
| D04 | L'indicateur « salles disponibles pour le créneau recherché » manquait : le compteur donnait le nombre de salles filtrées. | Le compteur du catalogue ajoute « X disponibles sur ce créneau » dès qu'une date et un créneau sont choisis. |
