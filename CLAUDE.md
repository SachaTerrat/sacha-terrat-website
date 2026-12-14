# Site officiel — sachamakesmusic.com (Astro 6)

**Source de vérité** de la direction artistique et des textes pour tous les projets OCEANIC.

## Repères
- `src/styles/global.css` : couleurs, polices, espacements · `src/layouts/Base.astro` : menu, pied de page.
- `src/pages/*.astro` : une page par fichier (textes dedans) · `public/` : images, presskit (ne pas ouvrir les médias).
- `npm run dev`, `npm run build`. Toujours depuis `OCEANIC\05_SITE` : l'ancien chemin (raccourci) fait échouer la compilation.
- En ligne par Netlify, avec une reconstruction chaque nuit : **mettre `master` en ligne change le site public**. Toujours demander à Sacha.

## Textes
- Français : « iel », écriture inclusive. Anglais : *they*. Ne rien inventer (dates, lieux, noms, chiffres).

## Synchronisation (obligatoire)
- `global.css` change → mettre à jour `../../_SHARED_CONTEXT/DA_VISUELLE.md`.
- Bio, formats ou parcours changent → mettre à jour `../../_SHARED_CONTEXT/IDENTITE_ET_DOSSIERS.md`.
- Fin de chantier : ligne « 05 Site » de la roadmap.
