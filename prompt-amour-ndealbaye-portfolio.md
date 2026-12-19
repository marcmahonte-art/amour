# Amour Ndealbaye — Architecture Portfolio
## Prompt de développement : reproduction fidèle de la direction artistique et des motions

Construis un portfolio immersif, minimaliste et sophistiqué pour **Amour Ndealbaye, architecte tchadien**. Le site doit présenter son identité professionnelle, sa vision de l'architecture, son parcours, ses réalisations, ses domaines d'intervention et ses coordonnées.

Le résultat doit évoquer une publication d'architecture contemporaine haut de gamme : une expérience éditoriale, visuelle et cinématographique dans laquelle les projets occupent le premier plan. Le design repose sur le noir, le blanc, les grands espaces, une typographie précise et des photographies architecturales monumentales.

**IMPORTANT :** conserver la structure technique, les animations, les interactions et la logique de scroll décrites dans ce prompt de référence. Adapter uniquement le récit, les textes, les couleurs, les libellés et les emplacements des médias au portfolio d'architecte. Les images définitives seront ajoutées plus tard : utiliser dès maintenant des images temporaires cohérentes et centraliser tous les chemins d'images dans une configuration facile à remplacer. Ne jamais inventer des projets, des diplômes, des dates, des clients, des surfaces, des budgets, des distinctions ou des informations biographiques concernant Amour. Utiliser des champs éditables clairement identifiés lorsqu'une information manque.

---

## 1. Objectif et expérience générale

Créer une expérience one-page avec une narration continue :

1. Une ouverture monumentale présentant Amour Ndealbaye et une photographie d'architecture.
2. Une section de présentation et de crédibilité professionnelle.
3. Une galerie horizontale immersive de projets, avec effet de cartes 3D.
4. Une section consacrée à sa vision, sa méthode et son parcours.
5. Une grande image architecturale de conclusion et un appel au contact.

Le site doit donner l'impression de feuilleter une monographie d'architecte contemporaine. Éviter les codes d'un template d'agence immobilière, les cartes décoratives inutiles, les dégradés colorés, les effets glassmorphism, les illustrations abstraites et les animations gadgets.

Le portfolio doit rester crédible même avant l'intégration des contenus définitifs. Prévoir des contenus temporaires explicitement remplaçables, sans présenter ces placeholders comme des faits réels.

## 2. Contraintes techniques et bibliothèques

- Produire une page web autonome dans un seul fichier `index.html`, avec CSS et JavaScript intégrés.
- `html` utilise `lang="fr"`.
- Viewport : `width=device-width, initial-scale=1`.
- Titre : `Amour Ndealbaye — Architecte`.
- Bibliothèques autorisées :
  - Lenis 1.1.13 pour le scroll fluide : `https://unpkg.com/lenis@1.1.13/dist/lenis.min.js`, injecté comme script au runtime.
  - mp4box 0.5.2 : `https://unpkg.com/mp4box@0.5.2/dist/mp4box.all.min.js`, chargé dans un worker avec `importScripts`, uniquement si le hero utilise une vidéo scroll-scrubbable.
- N'ajouter aucune bibliothèque d'animation concurrente.
- Restaurer le scroll manuellement : `history.scrollRestoration = 'manual'`, `scrollTo(0,0)` au chargement et sur `beforeunload`.
- Utiliser `requestAnimationFrame` pour synchroniser les animations pilotées par le scroll.
- Prévoir un fallback visuel si la vidéo ou un média échoue à charger.
- Respecter `prefers-reduced-motion`.
- Le site doit être entièrement responsive et utilisable au clavier.

Si aucun clip vidéo temporaire n'est disponible, garder le même principe de progression visuelle au scroll avec une séquence d'images ou un crossfade d'états visuels. La structure du code doit permettre de remplacer ultérieurement ce fallback par une vidéo de construction architecturale sans réécrire toute la page.

---

## 3. Typographie

Direction typographique : éditoriale, architecturale, sobre et précise.

- **Manrope** : typographie principale pour la navigation, les paragraphes, les légendes, les données et les éléments d'interface.
  - Google Fonts : `https://fonts.googleapis.com/css2?family=Manrope:wght@300;400;500;600;700;800&display=swap`
- **Cormorant Garamond** : typographie secondaire, utilisée avec parcimonie pour quelques expressions éditoriales ou citations.
  - Google Fonts : `https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600&display=swap`

Règles :
- Les grands titres utilisent Manrope avec une graisse légère à moyenne, un interlettrage légèrement négatif et des lignes courtes.
- Cormorant Garamond ne doit pas devenir une typographie décorative omniprésente.
- Les informations secondaires sont petites, aérées et parfois en capitales avec un tracking généreux.
- Corps de texte : `font-family: 'Manrope', system-ui, sans-serif`.
- Appliquer `-webkit-font-smoothing: antialiased`.
- Éviter les titres trop gras et les textes trop serrés.

---

## 4. Couleurs et tokens

La palette doit rester strictement monochrome.

| Token | Valeur | Utilisation |
|---|---|---|
| `--white` | `#FFFFFF` | fond principal clair, textes sur fond noir |
| `--black` | `#090909` | fond principal sombre, textes sur fond blanc |
| `--dark` | `#111111` | sections sombres et surfaces secondaires |
| `--grey` | `#777777` | textes secondaires sur fond clair |
| `--muted` | `#A0A0A0` | légendes et informations discrètes |
| `--line` | `rgba(0,0,0,.14)` | séparateurs sur fond clair |
| `--line-dark` | `rgba(255,255,255,.16)` | séparateurs sur fond sombre |
| `--light-text` | `#F2F2F2` | texte clair sur fond sombre |
| `--card` | `#1B1B1B` | fond de cartes de galerie |
| `--ease` | `cubic-bezier(.2,.8,.2,1)` | transitions et reveals |
| `--u` | `min(calc(100vw/1440), calc(100vh/900))` | unité de mise à l'échelle desktop |

Ne pas introduire de couleur d'accent vive. Les contrastes, la photographie, les espaces et la typographie doivent créer toute la personnalité visuelle.

Reset :
- `* { box-sizing: border-box; margin: 0; padding: 0; }`
- `a { color: inherit; text-decoration: none; }`
- `button { font: inherit; cursor: pointer; }`
- `html, body` doivent avoir un fond cohérent avec la première section.
- `body { overflow-x: hidden; }`

---

## 5. Système de médias — images temporaires remplaçables

Les images définitives seront fournies ultérieurement. Préparer une configuration centralisée, par exemple :

```js
const MEDIA = {
  hero: "assets/images/hero-architecture.jpg",
  projects: [
    "assets/images/project-01.jpg",
    "assets/images/project-02.jpg",
    "assets/images/project-03.jpg",
    "assets/images/project-04.jpg"
  ],
  process: [
    "assets/images/approach-01.jpg",
    "assets/images/approach-02.jpg",
    "assets/images/approach-03.jpg",
    "assets/images/approach-04.jpg"
  ],
  closing: "assets/images/architecture-closing.jpg"
};
```

Utiliser provisoirement des photographies de bâtiments contemporains, de détails de matières, de volumes, de plans et de maquettes. Privilégier une esthétique architecturale africaine contemporaine lorsque cela est pertinent, sans folkloriser ni réduire le travail de l'architecte à des clichés régionaux.

Les images temporaires doivent être faciles à remplacer en modifiant uniquement `MEDIA`. Ne pas disperser les chemins d'images dans le HTML ou le JavaScript.

Recommandations de cadrage :
- Hero : photographie horizontale monumentale, bâtiment ou composition architecturale forte.
- Projets : images de réalisations, rendus ou photographies de bâtiments, chacune avec son propre cadrage.
- Approche : croquis, plans, détails de matériaux, chantier, maquette ou photographie de travail.
- Conclusion : image plein cadre avec une composition forte et de l'espace négatif pour le texte.

Prévoir `object-fit: cover`, des positions de cadrage réglables et des attributs `alt` descriptifs. Ne jamais utiliser une même image unique pour toutes les cartes de projets si plusieurs images temporaires sont disponibles.

---

## 6. Navigation

Créer une navigation flottante fixe, discrète et centrée en haut de l'écran.

- Position : `top: 18px; left: 50%; transform: translateX(-50%)`.
- `z-index: 50`.
- Forme capsule : `border-radius: 999px`.
- Fond noir semi-opaque sur sections claires ou fond blanc semi-opaque sur sections sombres, selon le contexte. Conserver une lisibilité constante.
- Bordure fine, contraste subtil.
- Padding compact et liens espacés.
- Typographie Manrope, environ 12–13px.
- Transition d'opacité au survol : `transition: opacity .25s`.

Contenu, dans cet ordre :
1. Signature textuelle `AN` ou `AMOUR NDEALBAYE` — sans inventer un logo complexe.
2. `Projets` → `#projects`.
3. `À propos` → `#about`.
4. `Approche` → `#approach`.
5. `Contact` → `#contact`.

Sur mobile, conserver une navigation courte et lisible. Si nécessaire, réduire les libellés ou proposer un menu compact, sans supprimer les accès aux sections.

---

## 7. Hero — ouverture monumentale (`#hero`)

### Structure et mouvement

- Section longue : `height: 300vh` à `330vh`.
- Zone intérieure sticky : `position: sticky; top: 0; height: 100vh; overflow: hidden`.
- Image ou canvas plein écran.
- Composition photographique avec un point focal architectural.
- Le mouvement de caméra doit accompagner le scroll et donner une impression de découverte progressive du projet.
- Le média peut évoluer d'une vue large vers un cadrage plus proche, ou faire glisser le bâtiment vers la gauche pour dégager un espace de texte à droite.
- Garder la logique de scroll-scrubbing du prompt de référence : progression liée à `heroP`, interpolation amortie, maintien final sur l'image achevée et retour cohérent lorsqu'on remonte.

### Écran initial

Positionner le texte à gauche ou dans une zone de respiration de la photographie.

Eyebrow :
`ARCHITECTE · TCHAD`

Titre principal, deux lignes :
- Ligne 1, graisse légère : `Amour`
- Ligne 2, graisse moyenne : `Ndealbaye.`

Texte d'introduction :
`Architecte tchadien, il imagine et conçoit des espaces où la justesse des formes, la matière et l'expérience humaine dialoguent.`

Ce texte est une proposition éditoriale à valider avec l'architecte avant publication.

Le titre doit être très grand, avec une hiérarchie nette, une largeur contrôlée et une composition qui laisse respirer la photographie.

### État final du hero

À mesure que l'utilisateur descend :
- Le média se transforme ou se déplace progressivement.
- Le premier bloc de texte se retire par fondu et léger flou.
- Un second bloc apparaît dans l'espace libéré.
- Conserver l'effet de texte qui se révèle caractère par caractère avec blur.
- Garder une progression douce, contrôlée et réversible.

Second texte :
`L'architecture comme recherche d'équilibre entre fonction, contexte et émotion.`

CTA :
- `Découvrir les projets` → `#projects`
- `À propos` → `#about`

Ne pas inventer une promesse commerciale ou une spécialité qui n'a pas été confirmée.

### Animation des caractères

Conserver le principe exact du prompt de référence :
- Découper chaque titre en un `<span class="ch">` par caractère.
- État initial : `opacity: 0; filter: blur(8px)`.
- État visible `.ch.in` : `opacity: 1; filter: blur(0)`.
- Transition : `opacity .18s ease-out, filter .18s ease-out`.
- Révéler les caractères de gauche à droite avec un léger décalage par caractère et par ligne.
- Les éléments `.fadeup` apparaissent avec `opacity`, `translateY(8px)` et une transition d'environ `.45s var(--ease)`.
- Annuler les timers précédents lorsqu'un état est relancé.
- Lorsque le scroll remonte, inverser proprement l'état.

### Load reveal — rideau vertical

Conserver l'animation d'ouverture du prompt de référence :
- Canvas plein écran couvrant temporairement le média.
- 10 bandes verticales sur desktop, 5 sur mobile.
- Chaque bande se découvre du haut vers le bas.
- Durée d'une bande : environ `280ms`.
- Décalage entre bandes : `52ms` desktop, `90ms` mobile.
- Easing : `easeIO(x) = .5 - .5 * cos(Math.PI * x)`.
- Démarrer après le chargement de l'image principale, avec un délai de sécurité si le chargement tarde.
- Déclencher l'apparition du texte après le reveal.
- En mode reduced motion, désactiver le rideau et afficher immédiatement le contenu.

### Scrubbing du média

Conserver le modèle de progression du prompt initial :
- Calculer `raw` à partir de la position de la section hero.
- Transformer cette progression en `heroP` avec une zone de maintien finale.
- Interpoler la position ou le temps du média vers la cible avec un amortissement exponentiel.
- Limiter la vitesse de déplacement pour éviter les sauts.
- Éviter de redessiner si la frame, le mélange ou l'ancrage n'ont pas changé.
- Le média doit rester stable lorsque l'utilisateur arrête le scroll.
- Le retour en arrière doit rejouer les états de manière fluide.

Si une vidéo est utilisée, reprendre le pipeline de décodage en worker, le cache de frames et le back-pressure décrits dans le prompt technique de référence. Si aucune vidéo n'est disponible, utiliser une transition CSS/canvas entre images temporaires sans bloquer le fonctionnement du site.

---

## 8. Présentation et repères professionnels (`#proof`)

Section sombre, sobre et éditoriale.

- Fond : `--black`.
- Padding desktop : environ `170px 7vw 60px`.
- Disposition supérieure en deux colonnes : grand titre à gauche, texte explicatif à droite.
- Reveal des lignes de titre par masque vertical.
- Paragraphes en fade-up.
- Pas de chiffres inventés.

Titre proposé :
`Penser l'espace,`
`dessiner l'essentiel.`

Texte :
`Une pratique architecturale guidée par l'écoute du lieu, la compréhension des usages et la recherche d'une écriture juste.`

### Bloc de repères

Prévoir une grille de quatre cellules, dans le style du bloc de statistiques du prompt original. Les données doivent être éditables et ne s'afficher que si elles sont confirmées.

Exemples de champs possibles :
- ` [XX] ` — années d'expérience
- ` [XX] ` — projets réalisés
- ` [VILLE / PAYS] ` — territoires d'intervention
- ` [XX] ` — typologies explorées

Ne pas afficher les crochets ni les valeurs fictives sur le site final. Tant que les données ne sont pas fournies, remplacer les statistiques par quatre repères non quantitatifs, par exemple :
- Conception
- Architecture
- Espace
- Matière

Les cellules conservent :
- Une bordure fine.
- Une grande valeur ou un mot court.
- Un libellé discret en capitales.
- Une apparition décalée au scroll.

---

## 9. Galerie des projets (`#projects`) — track horizontal épinglé

C'est une section majeure du portfolio. Conserver la mécanique du prompt de référence : section sticky, piste horizontale, cartes 3D qui arrivent depuis la droite, se redressent au centre et pivotent en quittant l'écran.

### Structure

- Section sombre.
- Conteneur sticky : pleine hauteur, `overflow: hidden`, `perspective: 1400px`.
- Piste horizontale avec `transform-style: preserve-3d`.
- Quatre projets prévus dans la structure initiale, mais le système doit pouvoir en accueillir davantage.
- Chaque slide occupe environ `80vw` sur desktop et `100vw` sur mobile.
- Hauteur de section calculée selon la distance de déplacement de la piste.
- Barre de progression fine en bas de section.

### Contenu de chaque slide

Chaque projet comprend :
- Eyebrow : `PROJET 01 / 04`.
- Titre sur une ou deux lignes.
- Localisation.
- Année, si connue.
- Typologie.
- Brève description du concept.
- Lien `Découvrir le projet`.
- Grande image architecturale.

### Projets

Créer quatre entrées de démonstration avec des champs clairement remplaçables, sans inventer de réalisations réelles.

| # | Titre provisoire | Localisation | Typologie | Visuel |
|---|---|---|---|---|
| 1 | Projet à renseigner | [Ville, pays] | [Typologie] | `MEDIA.projects[0]` |
| 2 | Projet à renseigner | [Ville, pays] | [Typologie] | `MEDIA.projects[1]` |
| 3 | Projet à renseigner | [Ville, pays] | [Typologie] | `MEDIA.projects[2]` |
| 4 | Projet à renseigner | [Ville, pays] | [Typologie] | `MEDIA.projects[3]` |

En attendant les informations, utiliser des titres éditoriaux temporaires tels que `Résidence`, `Espace de vie`, `Lieu de travail`, `Projet culturel`, mais afficher clairement que les contenus sont à remplacer. Ne pas associer ces intitulés à une ville, une date ou une réalisation supposée.

### Animation 3D des cartes

Conserver les calculs et le comportement du prompt de référence :
- Position horizontale de chaque slide calculée à partir de son index, du pitch et de la progression du scroll.
- Mesurer le centre de chaque carte.
- Calculer sa distance par rapport à la position de repos.
- Appliquer une rotation Y proportionnelle à cette distance.
- La carte arrive inclinée depuis la droite, se redresse au centre et pivote fortement en quittant l'écran à gauche.
- Utiliser `transform-origin` différent selon le sens de déplacement.
- Faire varier l'opacité du texte selon la proximité de la slide active.
- La barre de progression reflète la progression globale.

### Changement de projet actif

Conserver les deux micro-animations du prompt :
1. **Scramble du titre, environ 340ms** : les caractères se résolvent de gauche à droite, les caractères non résolus affichant brièvement des glyphes temporaires.
2. **Count-up** : animer uniquement les données numériques réellement fournies. Ne pas créer de faux montants ou de statistiques de projet. Si aucune donnée chiffrée n'existe, animer discrètement le numéro du projet ou une ligne de repère.

### Navigation de la galerie

- Flèches précédent/suivant sur desktop.
- Boutons discrets de 44×44px.
- Navigation par scroll Lenis vers la position de la slide précédente ou suivante.
- Sur mobile, masquer les flèches si le geste de scroll horizontal/vertical suffit.
- Ajouter les indications d'accessibilité nécessaires.

### Page détail d'un projet

Préparer le comportement du lien `Découvrir le projet`. Chaque projet doit pouvoir ouvrir une page détail ou une vue dédiée contenant :
- Présentation du projet.
- Informations factuelles confirmées.
- Galerie de photographies.
- Plans, coupes, croquis ou rendus disponibles.
- Texte sur l'intention architecturale.
- Navigation vers le projet précédent et suivant.

Ne pas fabriquer les données absentes. Si le livrable reste strictement un `index.html`, prévoir une vue détail interne ou des ancres dédiées.

---

## 10. Parcours, vision et méthode (`#approach`)

Cette section remplace la section « process de construction » du prompt original, tout en conservant sa structure en étapes et son image sticky avec transitions par wipe.

### Intro

- Fond sombre.
- Ligne de séparation supérieure.
- Grand titre à gauche, texte d'introduction à droite.
- Reveal des titres par masque vertical.
- Fade-up des paragraphes.

Titre :
`Une vision se construit`
`à chaque étape.`

Texte :
`De la compréhension du contexte à la précision du détail, chaque décision participe à la cohérence du projet.`

### Structure à deux colonnes

- Colonne gauche : quatre blocs éditoriaux verticaux, chacun occupant environ une hauteur d'écran.
- Colonne droite : une carte média sticky.
- La carte contient quatre couches d'images empilées.
- Lorsqu'une étape devient active, la nouvelle image apparaît avec un wipe horizontal de droite à gauche.
- Une légende en capsule sombre se place en bas à gauche de l'image.
- Conserver le calcul de l'étape active en fonction de la position verticale du bloc le plus proche du centre de l'écran.

### Les quatre étapes éditoriales

Les intitulés sont des propositions de structure, à ajuster avec Amour :

| Numéro | Label | Titre | Texte | Mots-clés |
|---|---|---|---|---|
| 01 | Observer | `Comprendre le lieu avant de dessiner.` | Étudier le site, son environnement, ses contraintes et les usages auxquels le projet doit répondre. | Contexte · Écoute · Analyse |
| 02 | Concevoir | `Donner une forme aux intentions.` | Développer une réponse architecturale cohérente, où fonction, proportions, lumière et circulation dialoguent. | Idée · Esquisse · Conception |
| 03 | Développer | `Préciser chaque décision.` | Faire évoluer le projet à travers les études, les choix de matériaux et la coordination des éléments techniques. | Plans · Matières · Détails |
| 04 | Réaliser | `Faire exister le projet.` | Accompagner le passage de l'intention à l'espace construit, selon la mission réellement assurée sur chaque projet. | Suivi · Coordination · Réalisation |

**Attention :** ne pas laisser entendre qu'Amour assure systématiquement le suivi de chantier ou la réalisation complète. Adapter la quatrième étape à ses responsabilités réelles et à son mode d'exercice.

### Parcours professionnel

Intégrer dans cette même section, ou juste après, un bloc `Parcours` composé d'une chronologie éditoriale.

Champs à prévoir :
- Année ou période.
- Formation et établissement.
- Diplôme ou qualification.
- Expériences professionnelles.
- Collaborations et agences.
- Projets ou étapes marquantes.

Tant que les informations ne sont pas fournies, afficher un état de contenu à renseigner dans le code, mais ne pas publier de fausses dates ou de fausses écoles. Prévoir une liste de données structurée et facile à éditer.

---

## 11. Bandeau final et contact (`#contact`)

Conserver la logique du bandeau plein écran du prompt original :
- Hauteur : `100vh`.
- Image de fond plein cadre.
- Image légèrement parallaxée pendant le scroll.
- Superposition sombre en dégradé noir transparent, sans couleur d'accent.
- Léger voile monochrome qui se retire progressivement lorsque la section entre dans l'écran.
- Grand titre en bas à gauche.
- Coordonnées ou lien de contact en bas à droite.

Image : `MEDIA.closing`.

Titre :
`Imaginons`
`de nouveaux espaces.`

Texte secondaire :
`Pour une collaboration, une demande d'information ou simplement échanger autour d'un projet.`

CTA principal :
`Entrer en contact`

Le bouton doit utiliser une ancre `mailto:` uniquement si une adresse confirmée est renseignée. Sinon, utiliser un placeholder de configuration et ne pas afficher un lien non fonctionnel.

### Informations de contact à prévoir

- Email professionnel.
- Téléphone / WhatsApp, si souhaité.
- Ville et pays de base, si confirmés.
- LinkedIn.
- Instagram professionnel, si existant.
- Autres plateformes professionnelles pertinentes.

Ne pas inventer d'adresse, de numéro, de compte social ou d'adresse de bureau.

Prévoir dans le code une configuration simple :

```js
const PROFILE = {
  name: "Amour Ndealbaye",
  title: "Architecte",
  location: "[Ville, pays à confirmer]",
  email: "",
  phone: "",
  linkedin: "",
  instagram: ""
};
```

Masquer automatiquement les éléments de contact dont la valeur est vide.

---

## 12. Footer

Footer minimaliste sur fond noir ou blanc :
- Signature `AMOUR NDEALBAYE`.
- Mention `Architecte`.
- Liens de navigation essentiels.
- Réseaux sociaux uniquement s'ils sont renseignés.
- Copyright avec année courante.
- Retour en haut de page.

Le footer doit rester discret, avec une typographie petite, une bordure fine et un espacement généreux.

---

## 13. Moteur d'animation et scroll fluide

Conserver l'architecture du moteur d'animation du prompt original.

### Lenis

- Charger Lenis 1.1.13.
- À l'initialisation, sauf reduced motion, créer `new Lenis({ lerp: .09, wheelMultiplier: 1 })`.
- Ne pas utiliser `autoRaf`.
- Piloter Lenis avec la boucle `requestAnimationFrame` centrale.
- CSS :
  - `html.lenis, html.lenis body { height: auto; }`
  - `.lenis.lenis-smooth { scroll-behavior: auto !important; }`

### Une seule boucle principale

Dans une boucle `requestAnimationFrame` :
1. `lenis.raf(now)`.
2. `heroFrame(now)`.
3. `galleryFrame()`.
4. `approachFrame()`.
5. `contactFrame()`.

Chaque fonction doit être protégée par son propre `try/catch`, afin qu'une erreur dans une section ne bloque pas les autres. Les sections hors écran doivent retourner immédiatement pour limiter le travail.

### IntersectionObserver

Utiliser `IntersectionObserver` pour :
- Déclencher les reveals de titres.
- Déclencher les fade-up.
- Activer les éléments de parcours.
- Limiter les animations non nécessaires hors écran.

Les animations pilotées par le scroll doivent rester synchronisées avec la progression réelle de la page.

### Accessibilité et stabilité

- Ajouter `aria-label` aux boutons iconographiques.
- Prévoir un focus visible.
- Les liens doivent rester utilisables sans animation.
- Éviter les changements de layout au chargement des images.
- Définir les dimensions ou ratios des médias.
- Ne pas empêcher le scroll natif sur mobile.
- Désactiver ou simplifier les animations coûteuses sur les appareils peu puissants.

---

## 14. Responsive — mobile et tablette

Breakpoint principal : `max-width: 820px` ou orientation portrait.

### Navigation
- Position : `top: 12px`.
- Taille de texte : environ 11px.
- Padding réduit.
- Conserver les liens essentiels.

### Hero
- Garder le média plein écran.
- Repositionner le sujet avec un `object-position` réglable.
- Placer les blocs de texte en bas de l'écran, avec une marge latérale de `6vw`.
- Titre : `max(36px, 9vw)`.
- Paragraphe : `max(13px, 3.5vw)`, largeur maximale 84vw.
- CTA compact.
- Conserver le reveal vertical avec 5 bandes et un décalage d'environ 90ms.
- Désactiver les traitements vidéo trop lourds si nécessaire, sans supprimer la narration au scroll.

### Présentation / repères
- Padding : environ `110px 6vw 35px`.
- Colonnes empilées.
- Grille des repères en 2×2.
- Bordures intérieures fines.
- Titres fluides et lisibles.

### Galerie
- Slides de 100vw.
- Texte en haut : `left: 7vw; top: 12vh; width: 86vw`.
- Carte image en bas : `left: 7vw; width: 86vw; height: 38vh`.
- Masquer les flèches si elles encombrent l'écran.
- Garder la rotation 3D, en réduisant son amplitude sur mobile.

### Approche
- Intro empilée.
- Colonne média déplacée avant les textes si cela améliore la lecture.
- Carte sticky en haut, hauteur autour de 34vh.
- Étapes avec espace suffisant pour lire.
- Wipe d'image conservé, avec durée adaptée aux petits écrans.

### Contact
- Image cadrée pour mobile.
- Titre en bas à gauche, taille fluide.
- Coordonnées empilées et alignées à gauche.
- CTA facilement accessible.

---

## 15. Reduced motion

Pour `prefers-reduced-motion: reduce` :
- Afficher immédiatement `.ch`, `.fadeup` et les lignes masquées.
- Supprimer les transitions de blur et les reveals.
- Désactiver le rideau vertical.
- Ne pas initialiser Lenis.
- Garder les contenus et la navigation pleinement accessibles.
- Remplacer les mouvements complexes du hero par une image statique ou une transition très légère.
- Désactiver les rotations 3D importantes.
- Le contenu ne doit jamais dépendre d'une animation pour être visible ou accessible.

---

## 16. Direction UI et détails de finition

- Utiliser de grands espaces négatifs.
- Privilégier les lignes horizontales fines aux encadrés.
- Éviter les coins arrondis excessifs : les images peuvent être carrées ou très légèrement arrondies.
- Ne pas transformer chaque contenu en carte.
- Les légendes doivent ressembler à celles d'un catalogue d'architecture.
- Les numéros de projets et les repères peuvent utiliser des chiffres tabulaires.
- Les transitions doivent être lentes, maîtrisées et précises.
- Les images doivent occuper une place dominante.
- Les textes doivent rester courts, éditoriaux et informatifs.
- Les effets doivent renforcer la lecture des espaces et des projets, jamais la détourner.

### Ton rédactionnel

Le ton doit être :
- Professionnel.
- Contemporain.
- Sobre.
- Sensible à l'espace et à la matière.
- Direct, sans jargon inutile.
- Élégant, sans formules publicitaires excessives.

Éviter les affirmations grandiloquentes, les slogans génériques et les superlatifs non justifiés.

---

## 17. Organisation des contenus à renseigner

Créer une zone de configuration unique pour toutes les informations susceptibles d'être remplacées.

### Profil

- Nom : Amour Ndealbaye.
- Profession : Architecte.
- Pays : Tchad.
- Ville de résidence ou d'exercice : à confirmer.
- Présentation courte : à valider.
- Biographie longue : à fournir.
- Portrait professionnel : à fournir.

### Parcours

- Formations : à fournir.
- Diplômes : à confirmer.
- Expériences : à fournir.
- Collaborations : à confirmer.
- Distinctions : uniquement si documentées.

### Réalisations

Pour chaque projet :
- Nom.
- Localisation.
- Année.
- Type de projet.
- Client, uniquement si publiable.
- Surface, si confirmée.
- Mission réellement assurée.
- Description.
- Images.
- Plans et documents.

### Contact

- Email.
- Téléphone.
- Réseaux sociaux.
- Adresse professionnelle, si publique.

Tous les contenus doivent pouvoir être modifiés sans devoir intervenir dans les fonctions d'animation.

---

## 18. Critères de validation finale

Avant de considérer le travail terminé, vérifier :

1. Le résultat ressemble à un portfolio d'architecte haut de gamme, pas à un site de constructeur ou d'agence immobilière.
2. La direction artistique reste strictement noir et blanc.
3. Les photographies sont les éléments visuels dominants.
4. Le hero conserve le reveal vertical, les titres caractère par caractère, le scroll-scrubbing et la transition entre ses deux états.
5. La galerie conserve le scroll horizontal épinglé, les rotations 3D, le scramble des titres, la progression et les contrôles.
6. La section approche conserve les étapes verticales, la carte sticky et le wipe horizontal des images.
7. Le bandeau final conserve son effet parallax et son voile progressif.
8. Toutes les animations sont réversibles et fluides lorsque l'utilisateur remonte.
9. La navigation, les ancres et les CTA fonctionnent.
10. Le responsive mobile est conçu et testé, pas simplement réduit.
11. Les contenus non fournis ne sont jamais inventés.
12. Les images temporaires peuvent être remplacées depuis un seul objet de configuration.
13. Les coordonnées absentes ne génèrent aucun lien cassé.
14. Le mode reduced motion reste parfaitement utilisable.
15. Aucun contenu important n'est masqué derrière une animation ou un média qui pourrait échouer.

**Livrable attendu :** un portfolio complet, fonctionnel et responsive pour Amour Ndealbaye, avec la direction artistique monochrome décrite ici et en conservant les mécaniques d'animation du prompt de référence. Le code doit être propre, commenté aux endroits complexes et organisé pour faciliter le remplacement ultérieur des images, des projets, du parcours et des coordonnées.
