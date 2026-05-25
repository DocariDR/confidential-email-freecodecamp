# Confidential Email

Un projet d'entraînement CSS simulant un email militaire confidentiel avec des effets visuels avancés (tampons réalistes, textes censurés et floutés).

![Statut](https://img.shields.io/badge/Statut-Termin%C3%A9%20--%20Cours%20freeCodeCamp%20Responsive%20Web%20Design-success?style=flat-square)

---

## Technologies Utilisées

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)

---

## Aperçu du Projet

![Capture d'écran du projet](./screenshot.png)

---

## Démo en Live

Visualisez le projet en direct ici : [Démo en Live](https://docaridr.github.io/confidential-email-freecodecamp/)

---

## Compétences Apprises & Mises en Avant

### 1. Propriétés de Transformation et Effets Visuels
* **`transform: rotate()`** : Utilisé pour incliner les badges "CONFIDENTIAL" et "TOP SECRET" afin de recréer l'effet imparfait d'un véritable tampon encreur.
* **`filter: blur()`** : Application d'un flou gaussien sur les données sensibles (`.blurred`) pour simuler une censure militaire dynamique.

### 2. Maîtrise du Box Model (Modèle de Boîte)
* **`box-sizing: border-box`** : Intégration des bordures et des paddings directement dans le calcul de la largeur totale pour éviter les débordements inattendus (`overflow`).
* **Gestion des Marges** : Assimilation des concepts de fusion des marges (*margin collapsing*) et d'espacement pour structurer proprement l'email au centre de la page.

### 3. Accessibilité (A11y)
* **`aria-hidden="true"`** : Masquage des éléments purement décoratifs (les tampons) pour les lecteurs d'écran.
* **`aria-label="[censorship]"`** : Alternative textuelle explicite ajoutée sur les éléments floutés pour garantir une expérience utilisateur inclusive.

---

## Auteur

Projet réalisé avec soin par **DocariDR**.