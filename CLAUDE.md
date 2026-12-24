# Instructions pour Claude sur FletchApps

Pour notre façon de travailler ensemble (commune aux trois projets
frères -- fletchapps/fletchscore/fletchtime), voir le `CLAUDE.md` global
(`~/.claude/CLAUDE.md`), toujours chargé automatiquement. Ce fichier-ci
reste volontairement court : FletchApps est un projet simple.

## Contexte en une phrase

FletchApps est le portail statique (une seule page, `index.html` +
`theme.css`, cartes décrites dans `projets.json`, aucune dépendance/build) qui présente et relie les projets
Fletch : FletchScore, FletchTime, FletchLog, FletchGames et
FletchStock.

## Conventions techniques

- HTML/CSS pur, pas de framework ni d'étape de build -- garder ça ainsi
  sauf besoin réel et discuté.
- `theme.css` définit les tokens visuels (couleurs dont `--gold`,
  typographie) réutilisés par la page -- toute modification de palette
  ici a des chances de devoir être répercutée dans l'identité visuelle
  des deux autres projets (`branding/` côté FletchScore,
  `docs/_static/logo.svg` et assets côté FletchTime) : vérifier plutôt
  que de supposer que c'est isolé à ce dépôt.
- **Cartes de projet** (issue #7) : une entrée dans `projets.json` + un
  dessin `logos/<id>.svg`, rien à toucher dans `index.html`. JSON plutôt
  que YAML : le navigateur le lit sans bibliothèque. Sans `depot`, la carte
  n'a ni bouton GitHub ni version (projet dont le dépôt n'existe pas).
- Pas de suite de tests ni de CI pour l'instant -- vérifier un
  changement en servant le dossier (`python3 -m http.server` : ouvert en
  `file://`, `projets.json` est bloqué par le navigateur) (rendu, liens vers les
  deux autres projets, focus clavier vu le `:focus-visible` déjà en
  place) plutôt que par relecture du HTML/CSS seule.

## Erreurs déjà commises, à ne pas répéter

- **Pas de version de secours dans la page** (issue #10) : elles étaient
  toutes périmées. La pastille reste vide tant que GitHub n'a pas répondu.
- **Ne présenter que ce qui existe** : ce qui n'est pas codé s'écrit
  « Prévu », avec le badge « Projet ». Relire les cartes à chaque release
  d'une appli.
- **`padding` raccourci sur une section `.page`** : garder les `1rem`
  latéraux, sinon le texte touche les bords sur téléphone.
- **Pousser sur `master` publie tout de suite** (GitHub Pages depuis la
  branche, pas de release), contrairement à fletchlog/fletchgames.
