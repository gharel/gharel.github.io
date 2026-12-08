# gharel.github.io

La racine de https://gharel.github.io : deux icônes, rien d'autre.

| Icône | Lien |
| --- | --- |
| Skazy Formation (`skazy-formation.svg` : le logo de `design-skazy/assets/logo-color.png`, en vectoriel, sur une tuile blanche) | https://gharel.github.io/pro/ |
| « gh. » (`gh.svg`, copie de `perso/socle/icones/gh.svg`) | https://gharel.github.io/perso/ |

- Une seule page HTML, sans dépendance : pas de police, pas de script autre que la lecture du thème.
- Fond neutre du socle shadcn (`perso/socle/socle-shadcn.css`), en clair ou en sombre selon le système, ou selon le choix commun aux outils (clé `skazy-outils:theme` du `localStorage`).
- `<meta name="darkreader-lock">` contre le mode nuit de Brave iOS et Dark Reader.
- Les pages `/pro/` et `/perso/` sont servies par leurs propres dépôts (`gharel/pro`, `gharel/perso`) ; ce dépôt ne publie que la racine.

Publication : GitHub Pages depuis la branche `main`, dossier racine.

## Règles pour les agents de code

[`AGENTS.md`](AGENTS.md) : les règles globales communes à tous mes projets (export de mon `CLAUDE.md` global). Lisible dans le dépôt seulement : `_config.yml` l’exclut de GitHub Pages.
