# Leçons

Erreurs commises (par une personne ou un agent IA) et ce qui les empêche désormais. Format :
`AAAA-MM-JJ — ce qui s'est mal passé — comment c'a été détecté — ce qui l'empêche désormais`.

- 2026-10-24 — Après le merge de la PR d'infra, `gh pr merge` a basculé le dépôt sur l'ancien
  `main` puis l'a mis à jour : les dossiers suivis ont été supprimés puis recréés, et tous les
  montages bind des conteneurs sont devenus périmés (healthcheck du dashboard en échec) — détecté
  par l'échec de `--wait` dans le déploiement CI — `scripts/deploy.sh` recrée les services de
  chaque stack modifiée ; runbook dans `docs/operations.md`.
- 2026-10-24 — Un réseau nommé `default` dans `dashboard/compose.yml` (inclus) a remplacé le réseau
  par défaut du projet — détecté au déploiement (conflit de labels) — convention dans
  `docs/architecture.md` ; le réseau privé s'appelle `internal`.
- 2026-10-24 — Le dashboard (uid 1000) ne lisait pas ses secrets (root, 600) — détecté au premier
  démarrage — `scripts/bootstrap.sh` fait le `chown` ; runbook dans `docs/operations.md`.
- 2026-10-24 — Le mot de passe Authelia initial a été filtré de la sortie et perdu — détecté
  aussitôt — `scripts/bootstrap.sh` l'écrit dans `secrets/authelia_initial_password` au lieu de
  l'afficher.
- 2026-10-24 — `cap_drop: [ALL]` empêchait Caddy de démarrer (capacité de fichier) — détecté par
  le redémarrage en boucle — convention `cap_add: [NET_BIND_SERVICE]` dans `docs/architecture.md`.
- 2026-10-24 — Le lockfile du front de pixel_quest est désynchronisé (Tailwind 3 contre 4) et
  casse `npm ci` — détecté au build — `npm install` dans son Dockerfile ; problème ouvert dans le
  dépôt pixel_quest (régénérer le lockfile).
- 2026-10-25 — Des modifications non commitées dans `~/my-infra` ont été effacées : chaque push sur
  `main` lance `scripts/deploy.sh`, qui fait `git reset --hard origin/main` dans ce même dossier —
  détecté quand un changement de `docs/README.md` a disparu entre l'édition et le commit — ne
  jamais pousser tant qu'il reste des modifications locales dans `~/my-infra` (commiter tout
  d'abord), ou travailler dans un autre clone ; attendre la fin du déploiement avant d'éditer.
- 2026-12-22 — Tous les sons de l'app de chinois étaient décalés d'environ un mot (是 disait 她) : un
  outil de publication avait ajouté une étiquette C2PA de 5 822 octets en tête de chaque paquet MP3,
  alors que l'index découpe par position — détecté par Aurélien — le serveur refuse désormais de
  démarrer si un découpage est faux (`controlerSons`), et `essais/sons.mjs` écoute chaque son. Vérifier
  qu'un média dit la bonne chose, pas seulement qu'il se lit.
