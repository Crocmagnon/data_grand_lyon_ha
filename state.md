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
- [x] PR 1 relue par Gabriel, passée en « ready » (2026-12-19)
- [x] PR Core 2 implémentée : commit b0d5543555e (worktree `core-dgl-unknown-alert-type`), 109 tests,
  prek vert, tests d'abord vus échouer (2026-12-19)
- [x] Relecture indépendante de b0d5543555e : fusionnable ; correctif ensembles séparés 55a80f84bce,
  entity_id en dur laissé (toléré par AGENTS.md) (2026-12-19)
- [x] Re-relecture de 55a80f84bce : fusionnable (2026-12-19)
- [x] Description PR 2 rédigée : `~/.cache/claude-tmp/claude-1000/s/960421898695/scratchpad/pr2-body.md` (2026-12-19)
- [x] PR Core 2 ouverte en brouillon avant la fusion de la PR 1 : https://github.com/home-assistant/core/pull/199073 (2026-12-19)
- [ ] PR 2 en « ready » après fusion de #199072 : calendrier sur `type_raw`, journalisation une fois par
  `type_raw` inconnu, filet `ValueError`/`KeyError` → `UpdateFailed` dans le coordinateur des alertes

Conversation précédente : `claude --resume 083be2f6-1f0b-46c9-bc0b-b1f2fc76e608` (lancée depuis
`~/Projects/github.com/home-assistant/core`).

**Next step** : à la fusion de #199072, mettre la branche de #199073 à jour par un merge de
`upstream/dev` (pas de rebase : PR ouverte), retirer de sa description la phrase « This PR contains
its commit… » (`gh pr edit`), et la proposer à Gabriel pour passage en « ready ».

**Decisions**
- Release GitHub v0.9.2 créée par Gabriel (2026-12-19) ; la description de la PR 1 la lie.
- Pas de journal dans la bibliothèque (Gabriel, 2026-12-19) : HA signale les valeurs inconnues
  (`type == UNKNOWN`, `type_raw`), une fois par valeur, dans la PR Core 2.
- Champs `type_raw` / `type_severite_raw` obligatoires (Gabriel, 2026-12-19).
- Périmètre minimal : pas de saut alerte par alerte, pas d'enums ouvertes pour passages/Vélo'v.
- Découpage Core (Gabriel, 2026-12-19) : PR 1 = montée de version seule (règle Core) ; PR 2 =
  type_raw + journalisation + filet.

## Sous-sujet : attestations PEP 740 (bot « Check requirements » de Core)

Branche `ci/pypi-attestations` (non commitée) : job `publish` séparé, environment `pypi`
(déclaré sur PyPI par Gabriel), `pypa/gh-action-pypi-publish` v1.14.3 épinglé par SHA,
`id-token: write` limité à ce job ; CLAUDE.md mis à jour ; prek vert.
- [x] Relecture indépendante : fusionnable (2026-12-19)
- [x] Commit, PR (2026-12-19)
- [x] PR #4 fusionnée par Gabriel (2026-12-19, f9f32cd)
- [x] PR d'épinglage : tous les `uses` épinglés par SHA + `renovate.json` (github-actions seul, comme
  fatcontext) ; validateur Renovate et prek verts ; relecture indépendante : fusionnable ; PR ouverte
  (2026-12-19)
- [x] PR #5 fusionnée par Gabriel (2026-12-19, 3aff269) ; app Renovate ajoutée par Gabriel, PR d'onboarding #6 ouverte par Renovate avant la fusion (à fermer si Renovate ne le fait pas)
- [x] Dependency Dashboard Renovate apparu (#8) ; case « Create all awaiting schedule PRs » cochée (2026-12-19)
- [ ] Mises à jour d'actions avant la release (Gabriel, 2026-12-19) : Renovate #9 (checkout v6.1.0),
  #10 (setup-uv v8.3.2), #11 (checkout v7.0.1), #12 (setup-uv v10.4.2). Majeures lues : sans effet ici ;
  CI verte, SHA conformes. Recommandé : fusionner #11 et #12, #9/#10 se ferment seules. Gabriel fusionne.
- [ ] PR #7 `release/0.9.3` (version + uv.lock) ouverte ; relecture indépendante : fusionnable (bc27726) ; à fusionner après les mises à jour d'actions
- [ ] Release 0.9.3 pour tester les attestations (Gabriel a changé d'avis, 2026-12-19), après la PR
  d'épinglage : bump `pyproject.toml`, tag signé, release GitHub ; puis vérifier la provenance sur PyPI
Une 0.9.3 sera faite pour tester (Gabriel, 2026-12-19) ; le go de release reste à redemander au moment de taguer.
Pas de liens de changelog dans #199073 (Gabriel : c'est le suivi, pas une montée de version).

**En cours** : rien.

Environment GitHub `pypi` protégé par une règle tag `v*` (fait par Gabriel, 2026-12-19).

**Pour l'utilisateur, non lu** :
- Venv du clone Core recréée par `script/setup` (elle était en Python 3.14.5).

## Later
- Analyse alerte par alerte (date `debut`/`fin` vide → alerte sautée avec avertissement).
- `_parse_enum_or_unknown` suppose un membre `UNKNOWN` : à garder en tête si on l'étend.
- Même traitement pour `TclPassageType`, `VelovStationStatus`, `VelovAvailabilityLevel`.
