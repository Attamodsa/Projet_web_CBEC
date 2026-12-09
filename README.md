# CampusBook

Application web de réservation de salles de travail pour les étudiants — projet de Développement Web (EPITA), version finale (D04).

**Dépôt Git :** https://github.com/Attamodsa/Projet_web_CBEC

## Présentation

Les demandes de salles étaient traitées à la main : salles réservées deux fois sur le même créneau, capacités non respectées, équipements difficiles à identifier. CampusBook permet de **consulter les salles**, **trouver une salle libre** sur un créneau, **réserver** en respectant les règles de l'établissement et **annuler** une réservation. L'application fonctionne sur ordinateur et sur smartphone.

## Équipe (groupe CBEC)

| Membre | Contribution |
|---|---|
| **Eduardo COSTA PAULO** | Catalogue des salles (`catalogue.js`) : affichage des cartes, recherche, filtres, tri, réinitialisation ; compteur de salles affichées (`compteurs.js`) |
| **Calvin BERNARDO** | Règles métier et conflits horaires (`reservations.js`, `temps.js`), conservation des données (`stockage.js`), formulaire de réservation (`reservation.js`), page « Mes réservations » (`mes-reservations.js`) ; D04 : recherche dans « Mes réservations » et indicateur de salles disponibles |
| **Ensemble** | Conception (D01), données des salles (`salles.js`), maquettes, CSS, tests et documentation |

## Technologies

HTML5, CSS3 et JavaScript natif (modules ES). Aucun framework ni bibliothèque. Suivi du projet avec Git.

## Installation et lancement

Les scripts sont chargés comme modules (`<script type="module">`) : la page doit être ouverte depuis un serveur local. **Un simple double-clic sur `index.html` ne suffit pas** (le navigateur refuse de charger des modules en `file://`).

1. Ouvrir le dossier du projet dans **Visual Studio Code**.
2. Installer l'extension **Live Server** (Ritwick Dey) si besoin.
3. Clic droit sur `index.html` → **Open with Live Server** (ou bouton **Go Live** en bas à droite).
4. Le navigateur s'ouvre sur `http://127.0.0.1:5500/index.html`.

**Tests automatiques :** avec Live Server lancé, ouvrir `http://127.0.0.1:5500/tests/tests.html`.

## Fonctionnalités

- [x] **Catalogue** de 8 salles généré en JavaScript à partir d'objets (`SALLES`), une carte par salle créée depuis un `<template>`
- [x] **Recherche** par nom ou bâtiment, **filtres** combinables : capacité minimale, équipements, bâtiment
- [x] **Disponibilité** selon une date et un créneau : badge « Disponible » / « Occupée », case « Uniquement les salles disponibles »
- [x] **Tri** par capacité, nom ou bâtiment, et **réinitialisation** des filtres
- [x] **Réservation** avec validation complète (règles R1 à R6) : message précis sous chaque champ et résumé des erreurs, confirmation avec le numéro de réservation
- [x] **Contrôle des conflits horaires**, refait au moment de la confirmation ; réservations consécutives autorisées
- [x] **Mes réservations** : onglets À venir / Passées / Annulées, **recherche** par numéro, nom, salle ou motif, filtre par salle, fenêtre « Détails »
- [x] **Annulation** avec demande de confirmation (R7) ; le créneau est libéré
- [x] **Indicateurs dynamiques** : nombre total de salles, nombre de salles disponibles pour le créneau recherché, nombre de réservations à venir (+ heures réservées cette semaine, prochaine réservation)
- [x] **Conservation des données** dans le `localStorage` (les réservations restent après actualisation)
- [x] **Responsive** (ordinateur, tablette, smartphone) et **navigation au clavier**

## Règles métier

| Règle | Contenu |
|---|---|
| R1 | Horaires d'ouverture : 08:00 – 20:00 (la fin peut valoir exactement 20:00) |
| R2 | Fin strictement après le début ; horaires par pas de 30 min |
| R3 | Durée : 30 min minimum, 3 h maximum |
| R4 | Pas de réservation dans le passé (date + heure de début déjà passées) |
| R5 | 1 ≤ participants ≤ capacité de la salle |
| R6 | Pas de chevauchement dans la même salle le même jour ; réservations consécutives autorisées |
| R7 | Seule une réservation confirmée et future peut être annulée |

**Détection des conflits (R6) :** les heures sont converties en minutes. Deux réservations confirmées de la même salle, le même jour, se chevauchent si `debutA < finB && debutB < finA`. Les comparaisons strictes autorisent 10:00 – 12:00 puis 12:00 – 13:00. Une réservation annulée n'est plus prise en compte.

## Conservation des données

Les réservations sont enregistrées dans le `localStorage` du navigateur, sous la clé `campusbook_reservations`, au format JSON (`JSON.stringify` pour enregistrer, `JSON.parse` pour relire). Seul le fichier `js/services/stockage.js` accède au `localStorage`. Les salles sont définies dans `js/data/salles.js`.

## Arborescence

```
CampusBook/
├── index.html              → catalogue des salles
├── reservation.html        → formulaire de réservation
├── mes-reservations.html   → réservations enregistrées
├── assets/img/             → photos des salles (S01.jpg … S08.jpg)
├── css/
│   ├── base.css            → variables, reset, typographie
│   ├── layout.css          → en-tête, grilles, responsive
│   └── composants.css      → cartes, boutons, formulaires, badges
├── js/
│   ├── data/salles.js            → les 8 salles + horaires d'ouverture
│   ├── utils/temps.js            → heures ↔ minutes, seChevauchent(), estPasse(), dates
│   ├── services/stockage.js      → lecture / écriture dans le localStorage
│   ├── services/reservations.js  → règles R1 à R7 : validation, conflits, création, annulation
│   ├── pages/catalogue.js        → affichage, recherche, filtres, tri, disponibilité
│   ├── pages/reservation.js      → formulaire, erreurs, confirmation, planning du jour
│   ├── pages/mes-reservations.js → liste, onglets, recherche, compteurs, annulation
│   └── ui/compteurs.js           → compteur de salles affichées
├── tests/
│   ├── tests.html                → page qui exécute les tests automatiques
│   └── reservations.test.js      → T1 à T13 (D01) + cas limites T14 à T29
└── docs/
    ├── conception-D04.pdf        → document de conception
    ├── TESTS_D04.md              → tableau de tests final
    ├── JOURNAL.md                → journal de progression
    └── TESTS_D03.md, COMPTE_RENDU_D03.md, conception-D01.pdf → livrables précédents
```

## Documentation

- Document de conception : [`docs/conception-D04.pdf`](docs/conception-D04.pdf)
- Tableau de tests : [`docs/TESTS_D04.md`](docs/TESTS_D04.md)
- Journal de progression : [`docs/JOURNAL.md`](docs/JOURNAL.md)

## Utilisation d'outils d'intelligence artificielle

Conformément au cahier des charges, nous déclarons les usages significatifs d'outils d'IA :

- **JavaScript (`js/`) et CSS (`css/`) : aide importante.** Ce sont les fichiers les plus longs et les plus difficiles du projet. Un assistant d'IA nous a aidés à écrire une grande partie du code (validation des règles, détection des conflits, stockage, affichage dynamique, mise en page responsive), à trouver des erreurs et à expliquer les notions qui n'étaient pas encore vues en cours (modules `import` / `export`, `localStorage` et JSON, `try` / `catch`, méthodes de tableaux comme `.filter()` et `.sort()`, `<template>`).
- **HTML : aide légère**, uniquement pour repérer de petites erreurs.
- **Ajouts du D04** (recherche dans « Mes réservations », indicateur de salles disponibles) et **documentation finale** : réalisés avec l'aide d'un assistant d'IA, qui a proposé le code et des brouillons de documents ; nous les avons intégrés, testés et corrigés.

Pour la soutenance, nous avons relu tout le code avec des explications bloc par bloc ; Calvin a réécrit lui-même les fichiers principaux (`temps.js`, `salles.js`, `stockage.js`, `reservations.js`) en les commentant, pour les comprendre. Les tests ont été réalisés par nous dans le navigateur. Chaque membre doit être capable d'expliquer et de modifier le code.

## Limites connues

Données conservées par navigateur (pas de serveur), pas d'authentification, lancement obligatoire avec un serveur local. Détail dans [`docs/TESTS_D04.md`](docs/TESTS_D04.md), partie 5.

## Crédits

Photos des salles : [Unsplash](https://unsplash.com) (licence Unsplash, utilisation libre).
