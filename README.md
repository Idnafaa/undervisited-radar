# Undervisited Radar

Entry for the make.fun "Undervisited Radar" bounty: rank the games
under 25,000 visits most likely to pass 100,000 visits within 30 days
of a snapshot.

`main.py` (Python 3.13, standard library only) reads every
`/input/<id>.in` snapshot and writes `/output/<id>.out` with a JSON
object `{"ranked": [...]}` of at most 10 eligible game ids.

Method: a gradient-boosted tree ensemble (150 shallow trees, fitted
offline on the 12 public practice snapshots and embedded as constants)
scores each eligible game from trajectory features — recent visit
levels, log-linear growth slopes over several windows, growth
consistency, spike/fade shape, favorites share, session length, age,
and the headroom still needed to reach 100,000. A platform-drift gate
(median eligible-game slope and the fraction of growers) detects
"nothing broke out" weeks and answers with an empty list there.
Fully deterministic; runs in well under the 2 s cap.
