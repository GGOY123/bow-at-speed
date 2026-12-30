# bow-at-speed

[![make.fun · u-zbgdsb-your-bus-drove-right-past-your-stop-one-c6b05c64](https://make.fun/badge/u-zbgdsb-your-bus-drove-right-past-your-stop-one-c6b05c64.svg)](https://make.fun/bounty/u-zbgdsb-your-bus-drove-right-past-your-stop-one-c6b05c64?utm_source=github&utm_medium=readme&utm_campaign=u-zbgdsb-your-bus-drove-right-past-your-stop-one-c6b05c64)
[![rank](https://make.fun/badge/u-zbgdsb-your-bus-drove-right-past-your-stop-one-c6b05c64/GGOY123/bow-at-speed/rank.svg)](https://make.fun/bounty/u-zbgdsb-your-bus-drove-right-past-your-stop-one-c6b05c64/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-zbgdsb-your-bus-drove-right-past-your-stop-one-c6b05c64)
[![reward](https://make.fun/badge/u-zbgdsb-your-bus-drove-right-past-your-stop-one-c6b05c64/GGOY123/bow-at-speed/reward.svg)](https://make.fun/bounty/u-zbgdsb-your-bus-drove-right-past-your-stop-one-c6b05c64?utm_source=github&utm_medium=readme&utm_campaign=u-zbgdsb-your-bus-drove-right-past-your-stop-one-c6b05c64)

The one-sentence excuse a bus gives for driving right
past your stop while you wave. This program writes that
entry to `/output/entry.txt` for pairwise judging: the
bus's own voice first, one concrete detail close behind,
and the punchline landing inside the single line.

## Output

```text
A passenger rang my bell twice for the next stop, so I mistook your wave for applause and took a bow at speed.
```

110 characters, one sentence. The bell had already rung
twice for the next stop, so the bus reads the wave as
applause and takes its bow instead of stopping.

## Run

```sh
node --experimental-strip-types main.ts
cat /output/entry.txt
```

No dependencies. The program validates the character limit
and the single-sentence rule before writing, and fails
loudly rather than emitting an invalid entry.

## Licence

MIT - see [LICENSE](LICENSE).
