# CampusBook — Tableau de tests final (D04)

Groupe CBEC — Eduardo COSTA PAULO & Calvin BERNARDO
Tests réalisés le **09/12/2026** dans Google Chrome, avec Live Server.

**Préparation :** vider le `localStorage` (F12 → Application → Local Storage → supprimer `campusbook_reservations`).
Sauf indication contraire, les réservations sont faites pour le **jeu. 10/12/2026** (J+1), au nom de « Calvin BERNARDO » (calvin.b@epita.fr).
Les tests sont faits **dans l'ordre** : le test 1 crée la réservation de référence **R0 = Salle Hopper (S03, 12 places), 10:00 – 12:00**, utilisée par les tests 4, 5, 6 et 8.

---

## 1. Les dix scénarios du cahier des charges

| N° | Fonctionnalité | Données utilisées | Résultat attendu | Résultat obtenu | Statut |
|----|----------------|-------------------|------------------|-----------------|--------|
| 1 | Réservation (F3) — réservation valide sur une salle libre | Salle Hopper, 10/12, 10:00 – 12:00, 8 pers., motif « Réunion projet » | Réservation enregistrée, confirmation avec un numéro, visible dans « Mes réservations » | « Réservation confirmée » avec le numéro `R-…` ; la réservation apparaît dans l'onglet « À venir » | ✅ Réussi |
| 2 | Règles métier (R5) — capacité dépassée | Salle Hopper, 10/12, 14:00 – 15:00, **15 pers.** | Refus, message indiquant la capacité, sous le champ « participants » | « Capacité dépassée : 15 / 12 — la Salle Hopper accepte 12 personnes au maximum. » | ✅ Réussi |
| 3 | Règles métier (R4, R1, R2) — date ou horaire invalide | a) Salle Turing, **01/12/2026**, 10:00 – 11:00<br>b) Salle Turing, 10/12, **19:00 – 21:00**<br>c) Salle Turing, 10/12, **15:00 – 14:00** | Trois refus avec un message précis | a) « Créneau passé : cette date est déjà passée. »<br>b) « Hors horaires d'ouverture : les salles sont ouvertes de 08:00 à 20:00. »<br>c) « La fin doit être après le début (début 15:00, fin 14:00). » | ✅ Réussi |
| 4 | Conflits (F4, R6) — chevauchement complet | Salle Hopper, 10/12, **10:00 – 12:00** (identique à R0), puis **09:30 – 12:30** (englobe R0) | Les deux demandes refusées | « Chevauche 10:00–12:00 : la Salle Hopper est déjà réservée le jeu. 10/12/2026 de 10:00 à 12:00 (« Réunion projet »). Choisissez un autre créneau ou une autre salle. » (pour les deux) | ✅ Réussi |
| 5 | Conflits (F4, R6) — chevauchement partiel | Salle Hopper, 10/12, **11:00 – 13:00** | Refus pour conflit avec R0 | Même message « Chevauche 10:00–12:00 … » | ✅ Réussi |
| 6 | Conflits (F4, R6) — réservation immédiatement après une autre | Salle Hopper, 10/12, **12:00 – 13:00** (commence à la fin de R0) | Réservation acceptée | « Réservation confirmée » | ✅ Réussi |
| 7 | Conflits (F4) — même créneau, deux salles différentes | **Salle Knuth**, 10/12, 10:00 – 12:00 (même horaire que R0) | Réservation acceptée | « Réservation confirmée » | ✅ Réussi |
| 8 | Annulation (F6, R7) — annulation puis nouvelle réservation du créneau libéré | « Mes réservations » → Annuler R0 → confirmer ; puis Salle Hopper, 10/12, **10:00 – 11:00** | R0 passe dans « Annulées », le créneau est libéré, la nouvelle réservation est acceptée | Demande de confirmation affichée ; R0 dans l'onglet « Annulées » ; nouvelle réservation confirmée ; le catalogue affiche de nouveau Hopper « Disponible » sur ce créneau | ✅ Réussi |
| 9 | Persistance (F8, localStorage) — conservation après actualisation | Créer une réservation, puis **F5** sur « Mes réservations » ; annuler, puis **F5** | La réservation est toujours là ; après annulation, elle reste annulée | Réservation toujours affichée après F5 ; l'annulation est conservée après F5 | ✅ Réussi |
| 10 | Recherche et filtrage (F2) — filtrage selon plusieurs critères | a) Catalogue : Visioconférence + capacité min. 10 + bâtiment A<br>b) Date 10/12, 10:00 – 11:00 + « Uniquement les salles disponibles » | a) Salle Hopper et Amphi Lovelace<br>b) Les salles occupées sur ce créneau sont masquées | a) « 2 salles sur 8 » : Salle Hopper, Amphi Lovelace<br>b) Salle Hopper « Occupée » sans la case ; masquée avec la case ; le compteur indique le nombre de salles disponibles | ✅ Réussi |

**Résultat : 10 / 10 réussis.**

---

## 2. Tests des fonctionnalités ajoutées au D04

| N° | Fonctionnalité | Données utilisées | Résultat attendu | Résultat obtenu | Statut |
|----|----------------|-------------------|------------------|-----------------|--------|
| 11 | Recherche dans « Mes réservations » (F5) | Champ « N°, nom ou salle… » : `ritchie`, `presentation`, un morceau de numéro `R-…`, `zzz` | Seules les réservations correspondantes restent ; `zzz` → message « aucune réservation » | Conforme pour les quatre recherches ; fonctionne avec le filtre par salle et les onglets | ✅ Réussi |
| 12 | Indicateurs (F7) — salles disponibles pour le créneau | Catalogue, date 10/12, 14:00 – 15:00 (Box Ritchie réservée) | Le compteur indique « … · 7 disponibles sur ce créneau » | Conforme ; sans date choisie, le compteur affiche seulement « 8 salles sur 8 » | ✅ Réussi |
| 13 | Indicateurs (F7) — mise à jour après réservation et annulation | Compteur « À venir » avant / après une réservation, puis après son annulation | +1 après la réservation, −1 après l'annulation | Conforme | ✅ Réussi |

**Les trois indicateurs demandés :** nombre total de salles (« … sur 8 », catalogue), nombre de salles disponibles pour le créneau (catalogue, test 12), nombre de réservations à venir (« Mes réservations »).

---

## 3. Vérifications de l'expérience utilisateur (D04, partie 4)

| Vérification | Méthode | Résultat |
|---|---|---|
| Formulaires | Envoi vide, valide, invalide, puis correction | 7 messages « Champ obligatoire » pour un envoi vide (résumé en haut + message sous chaque champ, liens vers les champs) ; les messages disparaissent après correction ✅ |
| Messages d'erreur | Tests 2 à 5 | Message précis sous le bon champ, champ en rouge ✅ |
| Confirmations | Tests 1, 6, 7, 8 | Message de confirmation avec le numéro de réservation ✅ |
| Navigation au clavier | Tab / Entrée / Échap sur les trois pages | Tous les liens, champs et boutons atteignables, focus visible ; fenêtres « Détails » et « Annulation » utilisables au clavier ✅ |
| Écrans mobiles | Mode appareil de Chrome (iPhone) | Pas de défilement horizontal de la page ; le tableau des réservations défile seul ✅ |
| Cohérence graphique | Les trois pages | Même en-tête, mêmes couleurs et boutons ; badges vert / rouge pour disponible / occupée ✅ |
| Console | F12 → Console pendant tous les tests | Aucune erreur JavaScript ✅ |

---

## 4. Tests automatiques

La page `tests/tests.html` (à ouvrir avec Live Server) exécute **29 scénarios** qui appellent directement les fonctions de `js/services/reservations.js` : T1 à T13 du dossier de conception D01 et les cas limites T14 à T29 (détail dans `docs/TESTS_D03.md`).
Chaque test utilise une **date fixe** et un **faux stockage en mémoire** : les résultats sont reproductibles et le vrai `localStorage` n'est jamais modifié.

**Résultat : 29 / 29 réussis.**

---

## 5. Problèmes non résolus et limites connues

- **Données par navigateur :** les réservations sont dans le `localStorage` ; elles ne sont pas partagées entre navigateurs ni entre ordinateurs. Une vraie application aurait besoin d'un serveur et d'une base de données (non demandés).
- **Pas d'authentification :** toute personne qui utilise le navigateur voit et peut annuler toutes les réservations (pas de comptes, non demandé).
- **Plusieurs onglets ouverts :** un onglet déjà ouvert n'affiche pas tout de suite une réservation faite dans un autre onglet ; il se met à jour à la prochaine action ou à l'actualisation. Le contrôle des conflits reste fiable, car les réservations sont relues au moment de la confirmation.
- **Lancement :** l'application doit être ouverte avec un serveur local (Live Server), car les scripts sont des modules ; un double-clic sur `index.html` affiche une page sans salles.
- **Pas de modification d'une réservation :** il faut l'annuler puis en créer une nouvelle (la modification fait partie des bonus).
