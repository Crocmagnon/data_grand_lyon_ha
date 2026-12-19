# Type d'alerte TCL inconnu qui fait planter l'intégration

Source : `/home/gaugendre/pCloudSync/Home Assistant/diagnostic-coupures-data-grand-lyon.md`.
Branche `fix/unknown-alert-type`, PR https://github.com/Crocmagnon/data_grand_lyon_ha/pull/3.

- [x] Reproducteur : « Perturbation majeure inopinée » → `ValueError` (2026-12-19)
- [x] Correctif : membre `MAJOR_UNEXPECTED_DISRUPTION`, membre `UNKNOWN` pour une valeur
  inconnue ; version 0.9.2 dans `pyproject.toml` (2026-12-19)
- [x] Relecture indépendante : fusionnable ; état global du test isolé par `monkeypatch` (2026-12-19)
- [x] Typage tranché par Gabriel : membre `UNKNOWN` + `type_raw` / `type_severite_raw` ;
  implémenté, README et playground affichent `type_raw` (2026-12-19)
- [x] Re-relecture indépendante : fusionnable ; test `type_raw` ajouté (2026-12-19)
- [x] Journal retiré de la bibliothèque, relu : fusionnable (2026-12-19)
- [x] Commit, PR sur GitHub (2026-12-19)
- [x] PR #3 mergée par Gabriel (2026-12-19, 412185b)
- [x] Release 0.9.2 sur le go de Gabriel : tag `v0.9.2` signé, publiée sur PyPI (2026-12-19)
- [x] Release GitHub v0.9.2 : https://github.com/Crocmagnon/data_grand_lyon_ha/releases/tag/v0.9.2 (2026-12-19)
- [x] Branche Core `bump-data-grand-lyon-ha-0.9.2` (sur upstream/dev 642d3799b43) : manifest,
  `requirements_all.txt`, fixtures `TclAlert`, snapshot diagnostics ; commit c7c388231af, local,
  104 tests verts, hooks prek passés (venv Core recréée par `script/setup`) (2026-12-19)
- [x] Relecture indépendante de c7c388231af : fusionnable (2026-12-19)
- [x] Description PR 1 rédigée : `~/.cache/claude-tmp/claude-1000/s/960421898695/scratchpad/pr1-body.md`
  (scratchpad : la régénérer depuis le gabarit si perdue) (2026-12-19)
- [ ] PR Core 1 (montée de version) : push sur le fork + `gh pr create`, sur le feu vert de Gabriel
- [x] PR Core 2 implémentée : commit b0d5543555e (worktree `core-dgl-unknown-alert-type`), 109 tests,
  prek vert, tests d'abord vus échouer (2026-12-19)
- [ ] Relecture indépendante de b0d5543555e
- [ ] PR Core 2 ouverte, après fusion de la PR 1 (ou en brouillon « Depends on ») : calendrier sur `type_raw`, journalisation une fois par
  `type_raw` inconnu, filet `ValueError`/`KeyError` → `UpdateFailed` dans le coordinateur des alertes

**Next step** : feu vert de Gabriel sur le brouillon de la PR 1 (push fork + `gh pr create`) ;
résultat de l'implémenteur de la PR 2.

**Decisions**
- Release GitHub v0.9.2 créée par Gabriel (2026-12-19) ; la description de la PR 1 la lie.
- Pas de journal dans la bibliothèque (Gabriel, 2026-12-19) : HA signale les valeurs inconnues
  (`type == UNKNOWN`, `type_raw`), une fois par valeur, dans la PR Core 2.
- Champs `type_raw` / `type_severite_raw` obligatoires (Gabriel, 2026-12-19).
- Périmètre minimal : pas de saut alerte par alerte, pas d'enums ouvertes pour passages/Vélo'v.
- Découpage Core (Gabriel, 2026-12-19) : PR 1 = montée de version seule (règle Core) ; PR 2 =
  type_raw + journalisation + filet.

**En cours** : relecteur indépendant Opus sur b0d5543555e (worktree
`~/Projects/github.com/home-assistant/core-dgl-unknown-alert-type`). À sa fin : corriger dans le
périmètre (commit séparé), puis rédiger la description de la PR 2. Si perdu : relancer avec le skill
`relecture`. Choix de l'implémenteur à surveiller : un seul ensemble pour type et sévérité, clé =
valeur brute.

**Pour l'utilisateur, non lu** :
- Brouillon de la PR 1 présenté le 2026-12-19, en attente de son feu vert (push + ouverture).
  Cases « I understand the code » et « generated code reviewed » laissées à cocher par lui.
- Venv du clone Core recréée par `script/setup` (elle était en Python 3.14.5).

## Later
- Analyse alerte par alerte (date `debut`/`fin` vide → alerte sautée avec avertissement).
- `_parse_enum_or_unknown` suppose un membre `UNKNOWN` : à garder en tête si on l'étend.
- Même traitement pour `TclPassageType`, `VelovStationStatus`, `VelovAvailabilityLevel`.
