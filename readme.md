# TAGADALIVE

AI de combat pour LeekWars écrite en LeekScript v4.

twitch : https://www.twitch.tv/ideesnoireslive
discord : https://discord.gg/7dpAPWqC
leek wars : https://leekwars.com/
topic sur le forum : https://leekwars.com/forum/category-6/topic-10261

## Architecture

```
tagadalive/
├── main                  # Point d'entrée (fixe AI.mode, lance le tour)
├── auto                  # Agrégateur d'includes
├── AI/
│   ├── AI                # Façade du tour
│   └── Algorithms/       # ComboExplorer (recherche multi-phase), ActionKnapsack (DP sur les PT),
│                         # ComboBuilder, BulbGreedy / BulbChain (tours des bulbes)
├── Model/                # Entity, Item, Cell, Combo, Action, Consequences, Summons, Tactical
├── Controlers/           # Fight, Board, BattleState, Items, Targets, EffectCache, Maps/ (Danger, Position, Action…)
├── Services/             # Benchmark (profiler, ligne affichée par les scripts tampermonkey)
├── HiddenKnowledges/     # Scoring (dépôt privé ; valeurs neutres dans ce dépôt public)
├── TESTS/                # Tests LeekScript (mainTest)
└── tampermonkey/         # Scripts de visualisation (voir README dédié)
```

## Recherche

`ComboExplorer` est le seul algorithme : des phases fixes (Stay, SAFE, T, I, R, A, P, AP, PIP, 1, 2, 3)
tronquées par le budget d'opérations du tour. MCTS, BeamSearch et Hybrid ont été supprimés le
2026-11-29 (récupérables depuis l'historique git).

Voir [docs/ALGORITHMS.md](../docs/ALGORITHMS.md) pour la documentation détaillée.

## Tampermonkey

Scripts de visualisation pour analyser les combats dans le navigateur.
Affiche les statistiques des algorithmes, le profiler, les combos, etc.

Voir [tampermonkey/README.md](tampermonkey/README.md) pour l'installation et l'utilisation.  
