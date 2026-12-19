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
- [x] #199072 passée en 0.9.3 : commit b18359680eb (pas de réécriture), titre et description mis à
  jour ; mergé dans #199073 (746dc9f60b1), description de #199073 ajustée ; 104 et 109 tests verts (2026-12-19)
- [x] Relecture indépendante de b18359680eb et du merge 746dc9f60b1 : fusionnable, merge propre,
  wheels 0.9.2 et 0.9.3 identiques hors version (2026-12-19)
- [x] #199072 fusionnée (2026-12-19, a08a6c81d1f)
- [x] #199073 reconstruite sur upstream/dev sur le feu vert de Gabriel (« on la refait de zéro si
  besoin ») : cherry-pick des deux commits → bed275188b2, 03076c35789, push --force-with-lease ;
  ancienne tête sauvée dans la branche locale `backup/dgl-unknown-alert-type-746dc9f` ; description
  réécrite (phrase d'empilement et case « wait for #199072 » retirées) ; 109 tests, prek vert (2026-12-19)
- [x] Relecture indépendante de 03076c35789 et de la description : fusionnable ; remarques corrigées :
  exemple de test inventé (279f4a5e327, poussé), intro de la description reformulée (2026-12-19)
- [x] Re-relecture de 279f4a5e327 : fusionnable après le nit du bot Core Reviewer (2026-12-19)
- [x] Nit du bot (fil 4987681402) : test sur `ligne_cli` au lieu de `ligne_com`, prouvé par mutation ;
  commit 84e8180bc9d poussé (2026-12-19)
- [ ] Re-relecture de 84e8180bc9d ; fil du bot à résoudre par Gabriel
- [x] #199073 passée en « ready » (constaté le 2026-12-19)

Conversation précédente : `claude --resume 083be2f6-1f0b-46c9-bc0b-b1f2fc76e608` (lancée depuis
`~/Projects/github.com/home-assistant/core`).

**Next step** : résultat de la relecture de #199073, puis proposer à Gabriel le passage en « ready ».

**Decisions**
- Release GitHub v0.9.2 créée par Gabriel (2026-12-19) ; la description de la PR 1 la lie.
- Pas de journal dans la bibliothèque (Gabriel, 2026-12-19) : HA signale les valeurs inconnues
  (`type == UNKNOWN`, `type_raw`), une fois par valeur, dans la PR Core 2.
- Champs `type_raw` / `type_severite_raw` obligatoires (Gabriel, 2026-12-19).
- Périmètre minimal : pas de saut alerte par alerte, pas d'enums ouvertes pour passages/Vélo'v.
- Découpage Core (Gabriel, 2026-12-19) : PR 1 = montée de version seule (règle Core) ; PR 2 =
  type_raw + journalisation + filet.

## Sous-sujet terminé : attestations PEP 740 (bot « Check requirements » de Core)

Fait le 2026-12-19 : publication par `pypa/gh-action-pypi-publish` dans l'environment `pypi`
protégé par tag `v*` (#4), actions épinglées par SHA + Renovate (#5, dashboard #8), actions mises à
jour (#11 checkout v7.0.1, #12 setup-uv v10.4.2), 0.9.3 publiée (#7, tag signé) avec attestations
vérifiées sur PyPI (environment `pypi`, workflow `ci.yml`) ; release
https://github.com/Crocmagnon/data_grand_lyon_ha/releases/tag/v0.9.3.
Pas de liens de changelog dans #199073 (Gabriel : c'est le suivi, pas une montée de version).

**En cours** : relecteur Opus sur 84e8180bc9d + CI. À sa fin : rendre compte à Gabriel. Si perdu :
relancer avec le skill `relecture`.

Environment GitHub `pypi` protégé par une règle tag `v*` (fait par Gabriel, 2026-12-19).

**Pour l'utilisateur, non lu** :
- Question en attente : masquer les deux commentaires « Check requirements » périmés de #199073
  comme « Outdated » ? (Ils décrivent la montée de version qui n'est plus dans la PR.)
- Fil du bot sur `test_init.py:139` : corrigé par 84e8180bc9d ; réponse proposée dans la conversation,
  à envoyer et résoudre par Gabriel.
- Venv du clone Core recréée par `script/setup` (elle était en Python 3.14.5).

## Later
- Champ `null` dans une alerte (ex. `debut: None`) → `TypeError` non intercepté par #199073
  (« Unexpected error fetching ») : à traiter côté bibliothèque ou coordinateur si ça arrive.
- Analyse alerte par alerte (date `debut`/`fin` vide → alerte sautée avec avertissement).
- `_parse_enum_or_unknown` suppose un membre `UNKNOWN` : à garder en tête si on l'étend.
- Même traitement pour `TclPassageType`, `VelovStationStatus`, `VelovAvailabilityLevel`.
