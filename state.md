# Type d'alerte TCL inconnu qui fait planter l'intégration

Source : `/home/gaugendre/pCloudSync/Home Assistant/diagnostic-coupures-data-grand-lyon.md`.
Branche `fix/unknown-alert-type`, PR https://github.com/Crocmagnon/data_grand_lyon_ha/pull/3.

- [x] Reproducteur : « Perturbation majeure inopinée » → `ValueError` (2026-12-19)
- [x] Correctif : membre `MAJOR_UNEXPECTED_DISRUPTION`, membre `UNKNOWN` pour une valeur
  inconnue, avertissement une fois par valeur ; version 0.9.2 dans `pyproject.toml` (2026-12-19)
- [x] Relecture indépendante : fusionnable ; état global du test isolé par `monkeypatch` (2026-12-19)
- [x] Typage tranché par Gabriel : membre `UNKNOWN` + `type_raw` / `type_severite_raw` ;
  implémenté, README et playground affichent `type_raw` (2026-12-19)
- [x] Re-relecture indépendante : fusionnable ; tests warn-once et `type_raw` ajoutés (2026-12-19)
- [x] Commit, PR sur GitHub (2026-12-19)
- [ ] Merge de la PR (par Gabriel)
- [ ] Release 0.9.2 (tag `v*` → PyPI) : **seulement sur le go de Gabriel**
- [ ] PR Home Assistant Core : montée de version, calendrier sur `type_raw`, fixtures avec les
  champs `_raw`, filet `ValueError` → `UpdateFailed`

**Next step** : selon la réponse sur le journal, l'adapter sur la PR #3 ; puis Gabriel relit et merge la PR, puis donne (ou non) le go de la release 0.9.2 ;
ensuite PR Home Assistant Core.

**Decisions**
- Pas de release sans le go explicite de Gabriel (donné le 2026-12-19, ne survit pas à un `/clear`).
- Champs `type_raw` / `type_severite_raw` obligatoires (Gabriel, 2026-12-19) : seules les
  fixtures de test HA construisent `TclAlert`, adaptées dans la PR Core.
- Périmètre minimal : pas de saut alerte par alerte, pas d'enums ouvertes pour passages/Vélo'v.

**En cours** : rien.

**PR HA, ce qu'elle doit couvrir** (relecteur) : `manifest.json` épinglé sur 0.9.0 → 0.9.2 +
`script.gen_requirements_all` ; `conftest.py` l. 179-225, trois `TclAlert` à compléter ;
snapshot `test_diagnostics.ambr` (`asdict(alert)`) à régénérer ; `calendar.py:42` → `type_raw` ;
filet `ValueError`/`KeyError` → `UpdateFailed` dans le coordinateur des alertes (même PR ou à
part : à décider avec Gabriel).

**Pour l'utilisateur, non lu**
- Question : retirer le journal (et son `set` global) de la bibliothèque, et laisser HA journaliser
  une fois chaque `type_raw` inconnu (le consommateur a `type == UNKNOWN` + `type_raw`) ?
  Recommandation : oui, en commit séparé sur la PR #3. CI de la PR #3 : verte.

## Later
- Analyse alerte par alerte (date `debut`/`fin` vide → alerte sautée avec avertissement).
- `_parse_enum_or_unknown` suppose un membre `UNKNOWN` : à garder en tête si on l'étend.
- Même traitement pour `TclPassageType`, `VelovStationStatus`, `VelovAvailabilityLevel`.
