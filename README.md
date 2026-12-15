# Portfolio : Abdou Hadi Zato

Site one-page bilingue (EN / FR) présentant mes projets numériques réalisés avec l'appui de l'IA.

Site : https://hadzat69-arch.github.io/hadi-portfolio/

## Structure

```
index.html          page unique : accueil, à propos, projets, compétences, formation, contact
css/style.css       palette Midnight / Navy / Ivory / Amber / Sage, responsive, animations discrètes
js/translations.js  textes EN et FR (clés data-i18n)
js/main.js          sélecteur de langue, apparition au défilement (désactivée si reduced-motion)
assets/
  profile/          portrait.jpg (à ajouter)
  projects/         captures de chaque projet
  cv/               CV (à ajouter quand il sera prêt)
```

## Modifier le contenu

- Un texte visible : modifier la clé correspondante dans `js/translations.js` (EN et FR).
- Un projet : modifier sa carte dans `index.html`, section `#projects`.
- Le statut d'un projet suit l'état réel : Opérationnel, En développement, En test, Concept.

## Ressources encore attendues

- Photo de profil : `assets/profile/portrait.jpg`
- Captures de 406 Control, TrustAudit et 406 AI Assistant
- Lien GitHub de chaque projet (seul Desktop-Alert est relié pour l'instant)
- CV : le bouton reste désactivé tant que le fichier n'est pas fourni

## Principes

- Aucun faux fichier, aucun bouton sans destination.
- Aucune donnée confidentielle de client dans les captures.
- Les projets en développement sont présentés comme tels, sans être présentés comme des produits finis.
