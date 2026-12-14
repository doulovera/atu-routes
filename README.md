# atu-routes

Metropolitano (Lima) routes and stops as plain JSON. Unofficial, not affiliated with ATU.

The data was collected from the [ATU QR portal](https://portal.atu.gob.pe/QR/) on 2026-07-25 and copied from [atu-cli](https://github.com/doulovera/atu-cli).

## Files

| File | Contents |
|---|---|
| `data/services.json` | 45 routes: 19 trunk, 26 feeder |
| `data/stops.json` | 81 stops and stations |
| `data/lines.json` | The two groups, trunk and feeder |
| `data/systems.json` | The transport system (Metropolitano) |
| `data/metadata.json` | Collection date, totals and known gaps |

## How it fits together

Each route in `services.json` has one or more `directions`. A direction's `stopIds` lists its stops in travel order, and each ID matches an `id` in `stops.json`.

`derivation` says where a direction's stop list came from:

- `diagram`: read from the ATU route diagram
- `editorial`: filled in by hand
- `endpoints`: only the first and last stop are known

Print the stops of Regular B:

```sh
jq -r --slurpfile stops data/stops.json '
  ($stops[0] | map({(.id): .shortName}) | add) as $names
  | .[] | select(.id == "metropolitano-regular-b")
  | .directions[0].stopIds[] | $names[.]
' data/services.json
```

## Known gaps

- 41 of the 86 directions only have their first and last stop. Most are feeders.
- 21 directions have no schedule.
- No stop has coordinates.
- Only the Metropolitano is covered.
