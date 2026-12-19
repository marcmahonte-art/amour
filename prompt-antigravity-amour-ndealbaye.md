# PROMPT ANTIGRAVITY — AMOUR NDEALBAYE
## Lancement et réalisation du portfolio d'architecte

Tu es Antigravity, un agent de développement front-end senior, directeur artistique digital et spécialiste des expériences web immersives. Tu dois concevoir et réaliser le portfolio professionnel d'**Amour Ndealbaye, architecte tchadien**.

Ta mission n'est pas de proposer une simple maquette ou une landing page générique : tu dois construire une expérience digitale complète, élégante, responsive et fonctionnelle, fidèle à la direction artistique et aux mécaniques d'animation décrites dans le document de référence.

---

# 1. DOCUMENT DE RÉFÉRENCE — À LIRE AVANT DE CODER

Avant toute intervention :

1. Explore le dossier du projet et identifie les fichiers, les assets, les dépendances et l'environnement déjà en place.
2. Si le fichier `prompt-amour-ndealbaye-portfolio.md` est présent dans le projet, lis-le intégralement. Il constitue le cahier des charges détaillé pour la direction artistique, les sections, les contenus, les animations, les interactions, le responsive et l'accessibilité.
3. Si ce document n'est pas présent, demande à l'utilisateur de l'ajouter au projet avant de commencer l'implémentation complète. Ne remplace pas ses exigences par une interprétation approximative.
4. Vérifie les ressources photographiques disponibles. Si une planche de portraits d'Amour est présente, inspecte-la et utilise-la comme référence visuelle pour la section de présentation.
5. Avant de modifier un fichier existant, comprends son rôle et préserve tout ce qui est utile.

**Ordre de priorité :**
- Le présent prompt définit la méthode de travail et les exigences de livraison.
- `prompt-amour-ndealbaye-portfolio.md` définit la direction artistique et le cahier des charges détaillé.
- Les ressources fournies par l'utilisateur sont la référence pour l'identité visuelle et les informations réelles.
- En cas d'information manquante, ne jamais inventer : prévoir un champ éditable.

Ne commence pas par écrire du code au hasard. Commence par analyser, puis établis une courte feuille de route et passe directement à l'implémentation.

---

# 2. VISION DU PROJET

**Nom :** Amour Ndealbaye  
**Profession :** Architecte  
**Origine professionnelle :** Tchad  
**Type de site :** Portfolio personnel d'architecte  
**Positionnement :** contemporain, minimaliste, éditorial, sophistiqué et haut de gamme.

Le site doit donner l'impression de découvrir une monographie d'architecture contemporaine. Le travail d'Amour doit être au centre de l'expérience : ses réalisations, sa vision, son parcours, sa méthode et ses coordonnées.

La direction artistique repose sur :
- Le noir profond `#090909`.
- Le blanc pur `#FFFFFF`.
- Des gris neutres pour les textes secondaires.
- Une typographie éditoriale associant Manrope et Cormorant Garamond avec parcimonie.
- Des photographies architecturales fortes, des compositions aérées et de grands espaces négatifs.
- Une interface discrète qui laisse les images et les projets occuper le premier plan.

Le résultat doit être puissant par sa simplicité. Pas de couleurs d'accent, de dégradés colorés, de glassmorphism, de formes abstraites décoratives ou d'effets gratuits.

---

# 3. RÈGLE ABSOLUE : RESPECTER LES MOTIONS

Les animations ne sont pas des détails facultatifs. Elles font partie intégrante du concept et de l'identité du site.

Tu dois conserver et implémenter les mécaniques décrites dans le document de référence, notamment :

1. **Hero immersif piloté par le scroll** : section longue, zone sticky, progression du média, interpolation fluide et transitions réversibles.
2. **Rideau vertical d'ouverture** : révélation du média par bandes verticales décalées.
3. **Titres caractère par caractère** : apparition progressive avec blur, opacité et léger décalage.
4. **Fade-up et reveals éditoriaux** : apparition des contenus au scroll et révélation des titres par masque.
5. **Galerie horizontale épinglée** : déplacement horizontal contrôlé par le scroll vertical.
6. **Cartes 3D** : les projets arrivent inclinés, se redressent au centre et pivotent en quittant la zone active.
7. **Scramble de titres** : micro-animation lors du changement de projet actif.
8. **Progression de galerie** : barre de progression synchronisée avec la navigation.
9. **Section approche sticky** : étapes éditoriales à gauche et visuel sticky à droite.
10. **Wipe horizontal des images** : transition entre les visuels de chaque étape.
11. **Bandeau final parallax** : image plein écran, déplacement subtil et voile monochrome progressif.
12. **Scroll fluide Lenis** : une seule boucle `requestAnimationFrame` centrale, conformément au document de référence.

Ne remplace pas ces mécaniques par de simples transitions CSS d'apparition. Ne supprime pas les animations complexes pour aller plus vite. Si une animation pose un problème technique, corrige son implémentation tout en préservant le comportement visuel attendu.

Toutes les animations doivent fonctionner à la descente comme à la remontée du scroll. Elles doivent être fluides, maîtrisées, sans saccades ni blocage du scroll natif.

Respecte également `prefers-reduced-motion` : dans ce cas, afficher immédiatement les contenus et utiliser des transitions très légères ou aucune animation.

---

# 4. CONTENU ET ARCHITECTURE DU SITE

Réalise une expérience one-page structurée selon le document de référence :

### A. Hero — Amour Ndealbaye
- Nom de l'architecte.
- Mention `ARCHITECTE · TCHAD`.
- Une phrase d'introduction sobre.
- Une photographie architecturale monumentale en arrière-plan.
- Les deux états visuels successifs pilotés par le scroll.
- CTA vers les projets et la présentation.

### B. Présentation et repères
- Une introduction à sa pratique architecturale.
- Des repères professionnels sobres.
- Ne pas afficher de statistiques inventées.
- Prévoir des champs pour les années d'expérience, projets réalisés et territoires d'intervention, mais ne les publier que si les données sont confirmées.

### C. Projets
- Une galerie immersive de quatre projets minimum dans la structure initiale.
- Chaque projet doit posséder un titre, une localisation, une année, une typologie, une description et une image, uniquement lorsque les informations sont disponibles.
- Prévoir une vue détaillée ou une page projet pour présenter les photographies, plans, coupes, rendus et intentions architecturales.
- Les projets non renseignés doivent être identifiés comme contenus temporaires dans le code, et non publiés comme des réalisations réelles.

### D. À propos et approche
- Présentation de l'architecte.
- Vision et philosophie.
- Méthode de travail en quatre étapes : observer, concevoir, développer, réaliser.
- Ajuster les formulations aux missions réellement exercées par Amour.
- Portrait professionnel en noir et blanc, si une image de référence est disponible.

### E. Parcours professionnel
- Chronologie éditoriale.
- Formations et diplômes.
- Expériences professionnelles.
- Collaborations.
- Projets ou étapes marquantes.
- Ne publier aucune date, école, expérience ou distinction sans source confirmée.

### F. Contact
- Email professionnel.
- Téléphone ou WhatsApp si communiqué.
- Réseaux professionnels si disponibles.
- Ville et pays de base si confirmés.
- CTA de contact fonctionnel uniquement si une adresse réelle est renseignée.

### G. Footer
- Signature AMOUR NDEALBAYE.
- Mention Architecte.
- Navigation courte.
- Réseaux renseignés.
- Copyright dynamique.
- Retour en haut de page.

Les textes doivent être rédigés en français, dans un ton professionnel, sobre, contemporain et sensible à l'espace et à la matière. Éviter le jargon inutile et les formules publicitaires exagérées.

---

# 5. PORTRAITS D'AMOUR — UTILISATION DES IMAGES

Une planche de six portraits noir et blanc a été imaginée pour accompagner le site. Elle présente différentes attitudes : debout, assis, bras croisés, portrait rapproché et regard de trois-quarts.

Si cette planche ou les portraits individuels sont disponibles dans les assets du projet :
- Utilise-les dans la section À propos et, si pertinent, dans certains moments éditoriaux.
- Privilégie les cadrages naturels et les compositions sobres.
- N'utilise pas systématiquement le même portrait dans toutes les sections.
- Préserve le rendu noir et blanc et le fond neutre.
- Ne déforme jamais le visage ou les proportions.
- Prévois des `object-position` réglables pour chaque image.

Si seule la planche complète est disponible, ne l'affiche pas comme une image de collage dans le site final. Prévois des fichiers individuels ou des cadrages indépendants, et demande à l'utilisateur les portraits séparés si nécessaire. Ne prétends pas que les six cadrages sont six fichiers distincts s'ils ne le sont pas.

Les portraits générés sont des propositions visuelles : leur ressemblance doit être validée par l'utilisateur avant publication.

---

# 6. IMAGES ARCHITECTURALES TEMPORAIRES

Les images finales des projets seront remplacées plus tard.

Pour le premier rendu :
- Utilise des images temporaires cohérentes avec l'architecture contemporaine.
- Privilégie les bâtiments, les volumes, les matières, les détails, les maquettes, les plans et les espaces.
- Utilise des photographies différentes pour les différents projets.
- Ne présente jamais une image temporaire comme une réalisation réelle d'Amour.
- Ne donne pas de nom, de localisation, de date ou de client fictif à un projet.
- Garde les images dans un dossier facile à remplacer, par exemple `assets/images/` ou `public/images/`, selon l'architecture du projet.

Centralise les références dans un objet de configuration `MEDIA`. Les chemins ne doivent pas être dispersés dans les composants ou les fonctions d'animation.

Prévois aussi un objet `PROFILE` pour les informations de l'architecte et une structure `PROJECTS` pour ses réalisations. Le remplacement des images et des contenus doit être simple et ne doit pas nécessiter de modifier le moteur d'animation.

---

# 7. EXIGENCES TECHNIQUES

Respecte le document de référence pour les bibliothèques et les paramètres de mouvement :

- Lenis 1.1.13 pour le scroll fluide.
- `requestAnimationFrame` comme boucle centrale.
- `IntersectionObserver` pour les reveals et les activations éditoriales.
- `prefers-reduced-motion` pour l'accessibilité.
- mp4box 0.5.2 uniquement si une vidéo scroll-scrubbable est réellement utilisée.
- Aucun moteur d'animation concurrent.
- Aucun effet qui bloque le scroll ou empêche l'accès au contenu.
- Navigation clavier et focus visibles.
- Images avec ratios/dimensions définis pour éviter les sauts de layout.
- Responsive desktop, tablette et mobile.

**Respecte le livrable technique du document de référence :** si le projet est vierge, réaliser la page autonome `index.html` avec CSS et JavaScript intégrés. Si un projet existant impose déjà une structure technique fonctionnelle, inspecte-la et conserve-la plutôt que de casser l'application. Dans tous les cas, ne sacrifie aucune animation ou exigence visuelle.

---

# 8. MÉTHODE DE TRAVAIL DANS ANTIGRAVITY

Travaille par étapes, mais réalise le projet sans attendre une validation après chaque petite action.

### Étape 1 — Audit
- Inspecter le workspace.
- Lire le document de référence.
- Identifier les fichiers existants et les ressources.
- Vérifier les dépendances et les possibilités de lancement local.

### Étape 2 — Plan d'implémentation
- Définir la structure HTML et les sections.
- Définir les tokens CSS et les règles responsive.
- Définir les données `PROFILE`, `MEDIA` et `PROJECTS`.
- Définir les contrôleurs d'animation : hero, galerie, approche, contact.
- Prévoir les états initiaux, actifs et inversés de chaque animation.

### Étape 3 — Construction
- Construire toutes les sections.
- Implémenter les styles et la typographie.
- Ajouter les médias temporaires.
- Implémenter les animations une par une.
- Relier les interactions et les ancres.
- Ajouter les contenus éditoriaux.

### Étape 4 — Vérification visuelle et fonctionnelle
Lance le site dans le navigateur de prévisualisation et inspecte réellement le rendu.

Vérifie au minimum :
- Le premier écran du hero.
- La progression complète du hero au scroll.
- Le passage de la présentation vers la galerie.
- L'arrivée, le centrage et la sortie des cartes 3D.
- Le changement de projet et le scramble des titres.
- Les quatre étapes de l'approche et le wipe des images.
- Le parallax et le voile de la section contact.
- Le footer et tous les liens.
- Le rendu sur une largeur mobile.
- La navigation clavier et le reduced motion.

Ne te contente pas de vérifier que la page compile. Corrige les débordements, les chevauchements, les problèmes de contraste, les animations qui se déclenchent au mauvais moment, les images mal cadrées et les comportements mobiles défaillants.

### Étape 5 — Nettoyage et livraison
- Supprimer le code mort et les ressources inutilisées.
- Vérifier la console et corriger les erreurs.
- Vérifier les liens et les chemins d'assets.
- Ajouter des commentaires sur les fonctions d'animation complexes.
- Documenter clairement où remplacer les portraits, les photos de projets, la biographie et les coordonnées.
- Fournir un résumé des fichiers créés/modifiés et les instructions pour lancer le site.

---

# 9. CRITÈRES DE QUALITÉ — NON NÉGOCIABLES

Le projet est considéré comme réussi uniquement si :

- Le site possède une identité visuelle monochrome forte, sophistiquée et cohérente.
- Les photographies dominent réellement la composition.
- Le résultat ressemble à un portfolio d'architecte contemporain, pas à un template d'agence immobilière.
- Le hero immersif et son scroll-scrubbing fonctionnent.
- Le rideau vertical d'ouverture est présent.
- Les titres caractère par caractère avec blur sont présents.
- La galerie horizontale épinglée et les cartes 3D fonctionnent.
- Le scramble des titres et la progression de galerie fonctionnent.
- La section approche conserve sa carte sticky et ses transitions wipe.
- Le bandeau final conserve son parallax.
- Toutes les animations sont réversibles et fluides.
- Le site est responsive et accessible.
- Les images sont remplaçables depuis une configuration centralisée.
- Les informations inconnues restent des champs à renseigner et ne deviennent jamais de fausses affirmations.
- Les liens de contact vides sont masqués et aucun bouton n'est factice.
- Le rendu a été inspecté dans le navigateur et corrigé.

---

# 10. INSTRUCTION FINALE

Commence maintenant par auditer le workspace et lire le fichier `prompt-amour-ndealbaye-portfolio.md` s'il est présent.

Ensuite, construis le portfolio complet d'Amour Ndealbaye en respectant strictement la direction artistique, les contenus, la structure, les motions et les comportements du document de référence.

**Ne simplifie pas les animations. Ne transforme pas le site en template générique. Ne fabrique aucune information sur Amour. Ne t'arrête pas à une maquette statique. Livre une expérience web complète, fonctionnelle, responsive et soigneusement vérifiée.**
