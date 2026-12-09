# Notes de config (Herdr, sdelage)

Config partagee entre thinkarch (portable) et ArchSam (tour) via ~/.dotfiles
(update.sh, ITEMS) : keys.json, settings.json, themes/gruvbox-material.json,
ce fichier. Apres un changement : `update.sh --copy`, commit, push, puis
`git pull` + `update.sh --upgrade` sur l'autre machine.

- Look : theme `gruvbox-material` (meme palette Gruvbox Material Medium que
  kitty/noctalia, accent vert #a9b665), police JetBrainsMono Nerd Font 15 px.
- Raccourcis choisis un par un (2026-12-08). La personne n'aime PAS hjkl :
  ne pas en proposer.
  - ctrl-alt-fleches : aller au panneau voisin (pane.go)
  - ctrl-shift-fleches : echanger avec le panneau voisin (pane.swap)
  - ctrl-shift-" (et variantes ctrl-shift-', ctrl-", ctrl-shift-2) : split a droite
  - ctrl-shift-% (et variantes ctrl-shift-5, ctrl-%) : split en bas
    (inverse volontaire de tmux ; ctrl-shift-o / ctrl-shift-e gardes aussi)
  - Tout le reste = defauts Herdr.
- keys.json est edite : Herdr ne le met plus a jour, ajouter a la main les
  nouveaux raccourcis par defaut des futures versions.
- Ligatures activees (font_ligatures: true, 2026-12-08). Connu et accepte :
  sur la ligne de commande fish, `->` et `<=` ne se lient pas, car fish colore
  `<`/`>` (redirections) autrement que les arguments et Herdr coupe les
  ligatures aux changements de couleur (kitty non). Ne pas "corriger".
