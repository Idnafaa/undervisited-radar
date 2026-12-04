# Undervisited Radar

Entry for the make.fun "Undervisited Radar" bounty: given a snapshot
of a game platform, rank the games still under 25,000 visits that are
most likely to pass 100,000 visits within 30 days.

## Running it

```
python3 main.py [input_dir] [output_dir]
```

The defaults are `/input` and `/output`. For every `<id>.in` snapshot
in the input directory the program writes `<id>.out` containing a JSON
object `{"ranked": [...]}` with at most 10 eligible game ids, best
first. Python 3.13, standard library only, no randomness: the same
input always produces byte-identical output, and a snapshot of a few
hundred games is processed in a few hundredths of a second.

## How it decides

Each eligible game is summarised by 26 trajectory features: recent
visit levels, log-linear growth slopes over the last 14, 7 and 5 days,
window-over-window momentum, favorites share, average session length,
game age, the spike-versus-ramp shape of its curve, and how much daily
traffic it still needs to reach 100,000 in time.

Those features feed a gradient-boosted tree ensemble (150 depth-3
trees, logistic loss) that was fitted offline on the twelve public
practice snapshots and is embedded in `main.py` as data. Games whose
predicted breakout probability reaches 0.25 are listed, highest
probability first.

One extra rule sits on top of the model: a quiet-week gate. When the
median eligible game is shrinking (14-day slope below -0.010) and
fewer than 17% of eligible games are growing (slope above 0.05), the
snapshot is one of the weeks where nothing breaks out at all, and the
program answers with an empty list instead of naming sure losers.

## Edge cases

Short histories are fine: a game with fewer than 14 days of records
(the sponsor's example has 7) is treated as having had no traffic
before its first recorded day, and fields a snapshot omits fall back
to neutral defaults. On the public examples the program reproduces
the sponsor example exactly and clears the pass bar on every practice
snapshot, including the three quiet weeks, where it correctly
answers with an empty list.
