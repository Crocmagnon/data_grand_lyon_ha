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
- [x] PR Core 1 ouverte en brouillon : https://github.com/home-assistant/core/pull/199072 (2026-12-19)
- [ ] Gabriel relit la PR 1, coche ses deux cases et la passe en « ready »
- [x] PR Core 2 implémentée : commit b0d5543555e (worktree `core-dgl-unknown-alert-type`), 109 tests,
  prek vert, tests d'abord vus échouer (2026-12-19)
- [x] Relecture indépendante de b0d5543555e : fusionnable ; correctif ensembles séparés 55a80f84bce,
  entity_id en dur laissé (toléré par AGENTS.md) (2026-12-19)
- [ ] Re-relecture de 55a80f84bce (même relecteur)
- [x] Description PR 2 rédigée : `~/.cache/claude-tmp/claude-1000/s/960421898695/scratchpad/pr2-body.md` (2026-12-19)
- [ ] PR Core 2 ouverte, après fusion de la PR 1 (ou en brouillon « Depends on ») : calendrier sur `type_raw`, journalisation une fois par
  `type_raw` inconnu, filet `ValueError`/`KeyError` → `UpdateFailed` dans le coordinateur des alertes

**Next step** : résultat de la relecture de la PR 2 ; Gabriel relit la PR 1 (#199072).

**Decisions**
- Release GitHub v0.9.2 créée par Gabriel (2026-12-19) ; la description de la PR 1 la lie.
- Pas de journal dans la bibliothèque (Gabriel, 2026-12-19) : HA signale les valeurs inconnues
  (`type == UNKNOWN`, `type_raw`), une fois par valeur, dans la PR Core 2.
- Champs `type_raw` / `type_severite_raw` obligatoires (Gabriel, 2026-12-19).
- Périmètre minimal : pas de saut alerte par alerte, pas d'enums ouvertes pour passages/Vélo'v.
- Découpage Core (Gabriel, 2026-12-19) : PR 1 = montée de version seule (règle Core) ; PR 2 =
  type_raw + journalisation + filet.

**En cours** : re-relecture de 55a80f84bce par le relecteur de la PR 2 (worktree
`~/Projects/github.com/home-assistant/core-dgl-unknown-alert-type`). Si perdu : relancer une
relecture sur `b0d5543555e..55a80f84bce` avec le skill `relecture`.

**Pour l'utilisateur, non lu** :
- PR 1 en brouillon (#199072) : à relire ; cases « I understand the code » et « generated code
  reviewed » à cocher par lui.
- Venv du clone Core recréée par `script/setup` (elle était en Python 3.14.5).

## Later
- Analyse alerte par alerte (date `debut`/`fin` vide → alerte sautée avec avertissement).
- `_parse_enum_or_unknown` suppose un membre `UNKNOWN` : à garder en tête si on l'étend.
- Même traitement pour `TclPassageType`, `VelovStationStatus`, `VelovAvailabilityLevel`.
