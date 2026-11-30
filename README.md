# Projet-personnel-3

Projet personnel : marché de Noël féérique interactif

# ✨ Le Village d'Or & Neige — Marché de Noël Féerique en 3D

Une expérience web interactive en 3D sur le thème **Or & Blanc**, mettant en scène un marché de Noël hivernal illuminé, animé et accompagné d'une ambiance musicale générée en temps réel.

---

## 🌟 Aperçu du projet

**Le Village d'Or & Neige** est une scène WebGL immersive conçue sans aucun asset externe (ni modèles 3D importés, ni images, ni fichiers audio). L'ensemble des éléments architecturaux, des personnages, des textures lumineuses et de la bande-son sont **générés de manière procédurale** directement dans le navigateur.

---

## 🎯 Fonctionnalités principales

* **Scène 3D interactive (Three.js)** :
  * Grand sapin blanc monumental orné d'une guirlande spirale scintillante, de boules or et perle et d'une étoile sommitale lumineuse.
  * **5 chalets artisanaux** en bois blanc sculpté et toits enneigés disposés autour d'une place en marbre glacé.
  * **5 personnages féeriques** animés (Saint Nicolas, Eloi l'ours polaire, Ambroise le cerf, Sylvestre le pingouin et Basile le lièvre).
  * Lampadaires dorés, cadeaux et forêt enneigée en arrière-plan.
* **Systèmes de particules dynamiques** :
  * Chute de neige continue mêlant flocons blancs et poussière d'or.
  * Traînée d'étincelles dorées réactive aux mouvements du curseur de la souris.
* **Navigation fluide (Desktop & Mobile)** :
  * Rotation orbitale par glisser-déposer (souris et tactile), zoom à la molette et bouton de recentrage automatique de la caméra.
* **Interactions & Modales narratives** :
  * Détection au survol (*Raycasting*) avec infobulles dynamiques.
  * Ouverture de fiches détaillées au clic sur chaque chalet (carte des spécialités et tarifs) ou personnage (histoire et bénédictions), accompagnée d'effets visuels et sonores.
* **Contrôle des illuminations** :
  * Interrupteur `ON / OFF` pour les guirlandes et lanternes.
  * Curseur d'intensité lumineuse (`Éclat`) modifiant en temps réel l'ambiance de la scène.
* **Ambiance sonore procédurale (Tone.js)** :
  * Synthétiseur façon boîte à musique cristalline jouant une mélodie hivernale ainsi que des carillons lors des interactions.

---

## 🛠️ Technologies utilisées

* **HTML5 / CSS3** — Structure sémantique et effets visuels (*glassmorphism* givré, dégradés dorés).
* **Tailwind CSS** (via CDN) — Mise en page responsive et composants d'interface.
* **JavaScript (ES6+)** — Logique applicative, gestion des événements et boucle d'animation temps réel.
* **Three.js (`r128`)** — Moteur de rendu WebGL, géométries procédurales, éclairages dynamiques, ombres portées et *Raycasting*.
* **Tone.js (`14.8.49`)** — Synthèse audio Web Audio API (mélodie en boucle et bruitages cristallins).
* **Google Fonts** — Typographies *Cinzel* et *Plus Jakarta Sans*.
