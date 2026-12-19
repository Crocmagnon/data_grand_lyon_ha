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
- [ ] PR Home Assistant Core : montée de version, calendrier sur `type_raw`, fixtures avec les
  champs `_raw`, filet `ValueError` → `UpdateFailed`

**Next step** : PR Home Assistant Core (voir ci-dessous), dans
`~/Projects/github.com/home-assistant/core`.

**Decisions**
- Pas de journal dans la bibliothèque (Gabriel, 2026-12-19) : HA signale les valeurs inconnues
  (`type == UNKNOWN`, `type_raw`), une fois par valeur, dans la PR Core.
- Champs `type_raw` / `type_severite_raw` obligatoires (Gabriel, 2026-12-19) : seules les
  fixtures de test HA construisent `TclAlert`, adaptées dans la PR Core.
- Périmètre minimal : pas de saut alerte par alerte, pas d'enums ouvertes pour passages/Vélo'v.

**En cours** : rien.

**PR HA, ce qu'elle doit couvrir** (relecteur) : `manifest.json` épinglé sur 0.9.0 → 0.9.2 +
`script.gen_requirements_all` ; `conftest.py` l. 179-225, trois `TclAlert` à compléter ;
snapshot `test_diagnostics.ambr` (`asdict(alert)`) à régénérer ; `calendar.py:42` → `type_raw` ;
journalisation une fois par `type_raw` inconnu ;
filet `ValueError`/`KeyError` → `UpdateFailed` dans le coordinateur des alertes (même PR ou à
part : à décider avec Gabriel).

**Pour l'utilisateur, non lu** : rien.

## Later
- Analyse alerte par alerte (date `debut`/`fin` vide → alerte sautée avec avertissement).
- `_parse_enum_or_unknown` suppose un membre `UNKNOWN` : à garder en tête si on l'étend.
- Même traitement pour `TclPassageType`, `VelovStationStatus`, `VelovAvailabilityLevel`.
