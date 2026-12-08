# AGENTS.md : règles globales de gharel

Consignes communes à tous les projets, pour les agents de code (Claude Code, Codex, Copilot…). Export du `CLAUDE.md` global ; les consignes propres à un projet sont dans son propre `AGENTS.md`, et les demandes explicites de l’utilisateur priment.

- **Ce fichier est exporté dans `AGENTS.md` du dépôt `gharel/gharel.github.io`** (`C:\Users\gharel\www\gharel.github.io`). À chaque modification de ce fichier, reporter aussitôt les mêmes règles dans cet `AGENTS.md` (en gardant son en-tête), puis committer et pousser sur `main`, sans demander. `_config.yml` l'exclut de GitHub Pages.

- **Pas de pull request sans demande explicite**, dans tous les projets : par défaut, committer et pousser directement sur la branche principale ; n'ouvrir une PR que si l'utilisateur la demande.
- **À la fin de chaque tâche, toujours proposer la suite**, dans tous les projets, sans que l'utilisateur ait à le redemander : selon ce qui s'applique, demander s'il faut committer, pousser, fusionner, déployer, publier une version, puis nettoyer la branche et le worktree.

- **Tests et vérifications toujours muets.** Aucune voix ni aucun son ne doit sortir des haut-parleurs quand Claude lance des tests ou ouvre une appli pour vérifier : Playwright Chromium avec `launchOptions: { args: ['--mute-audio'] }` dans chaque `playwright.config`, scripts navigateur ponctuels lancés de même, et `speechSynthesis.speak` / `HTMLMediaElement.prototype.play` remplacés par des fonctions muettes (`page.addInitScript`) quand le navigateur ne peut pas être coupé (WebKit). Attention : sous Windows, `speechSynthesis` parle par la voix du système et passe outre `--mute-audio` ; dans le code de tout projet qui parle ou joue du son, ancien ou nouveau, ne jamais appeler `speak` ni créer de contexte audio quand `navigator.webdriver` est vrai (Acro, Braise, Horizon et Teatime le font). À prévoir dès la spec d'une nouvelle voix.
