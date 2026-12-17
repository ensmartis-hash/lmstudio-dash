# lmstudio-dash

Live terminal dashboard for [LM Studio](https://lmstudio.ai) / [oMLX](https://github.com/jundot/omlx) logs. It follows `~/.lmstudio/server-logs` and, for each chat completion, shows MTP (multi-token prediction) accept rate, decode speed, and prefill cost. A sweet-spot panel, computed from the completions in the loaded window, shows where context size, parallel sessions, and the context cap move those numbers.

The script is one Python file and uses the standard library only. Python 3.9 or newer.

```bash
ln -sf "$PWD/lmstudio-dash" ~/.local/bin/lmstudio-dash
ln -sf "$PWD/lmstudio-dash-v2" ~/.local/bin/lmstudio-dash-v2
lmstudio-dash
lmstudio-dash-v2
```
lmstudio-dash

<img width="839" height="911" alt="lm-studio-mtp-sweet-spot-cli" src="https://github.com/user-attachments/assets/39c0dfcf-008d-4303-b54f-d99ba9932296" />

lmstudio-dash-v2

<img width="1715" height="1023" alt="lm-studio-mtp-sweet-spot-cli-grok-enhanced" src="https://github.com/user-attachments/assets/07c7982d-0e0e-44bf-b813-a73f06de925d" />


Server logs stay on the machine. This repo is the dashboard only.

## v2 cockpit

`lmstudio-dash-v2` is the fullscreen view. It uses the same log engine, sweet-spot math, and hit matrix, and spends every remaining row on a multi-vector reading of the loaded window. Open it in a tall, wide terminal.

Eight axes are scored from 0 to 100 against the best this window has actually measured. The short axis is the bind.

| Axis | 100 means |
| --- | --- |
| DEC | Decode matches the solo peak |
| ACC | MTP accept matches the solo peak |
| TPC | Tok/cycle matches the solo peak |
| PRE | New tokens per second of TTFT match healthy prefill under 100k. A suffix under 32 tokens stays unscored |
| ISO | The turn kept the solo decode of its own context bucket. With no solo baseline, the score falls as the session count rises |
| CAP | The prompt is under half the context cap and still under the decay knee |
| MEM | The turn is free of prefill throttle and hard memory pressure |
| TTF | Time to first token is under half a second |

The header carries three readings at once: `WINDOW` is the lowest median axis across the load, `LATEST` is the bind on the newest turn, and the regime is one of `SWEET`, `PARALLEL`, `WINDOW`, `PREFILL`, `PRESSURE`, `THIN`, or `MIXED`.

The left column is the latest turn as eight bars, with the window median beside each score. Under the bars: the measured solo decode in that same context bucket, the measured sweet bucket, and a cell line when this turn sits apart from peers that had the same session count and context size. The middle column is the sweet-spot table. The right column is the Pareto frontier (completions no other turn beat on both decode and accept), a concurrency ribbon, and the d1–d6 accept ledger.

Under that, the hit matrix and a vector field of recent turns. The turn table fills the rest of the screen: decode, accept, tok/cycle, joint score (geometric mean, so one collapsed axis pulls it down), bind, prefill, cap fill, and zone.

```bash
lmstudio-dash-v2
lmstudio-dash-v2 --once
lmstudio-dash-v2 --once --no-color
lmstudio-dash-v2 --plain
lmstudio-dash-v2 --self-test
lmstudio-dash-v2 --seed 24
```

Keys: `q` quit · `p` pause · `c` clear · `j` / `k` scroll · `g` / `G` top / end · `s` cycle sort · `1`–`8` emphasize an axis and bring its weakest turns to the top · `0` clear · `?` help.

## What the screen shows

The header names the model, `LIVE` or `PAUSED`, the log file being followed, how many turns are loaded, and how many sessions are in flight.

Rolling figures, over the turns kept in memory:

| Figure | Meaning |
| --- | --- |
| MTP accept | Drafted tokens the model kept, `accept=N/M (P%)`, weighted across turns |
| depth d1 d2 d3 | That same accept rate at each speculative depth |
| decode tok/s | Output tokens / time after TTFT. This is the tok/s written in the log |
| wall tok/s | The same output tokens / the full request. A gap under decode means prefill is most of the wait |
| TTFT | Time to first token, and its share of wall time |
| prompt | Total prompt tokens |
| cache hit / new | Prefix-cache tokens restored, and the uncached suffix that was prefilled |
| restore | Prefix-cache restore time. This is cache load, measured in milliseconds |
| SSD | SSD prefetch throughput |
| timing | Last step: backbone, MTP, sample, cache, and MTP's share of the step |

Sparklines under the panel track accept, decode tok/s, and TTFT across the window.

### Sweet spot

Solo completions are bucketed by prompt size:

`<40k` · `40–70k` · `70–100k` · `100–150k` · `150k+`

Each bucket with samples shows sample count, decode tok/s (token-weighted), MTP accept (count-weighted), median tok/cycle, median new-tokens per second of TTFT, and a zone:

| Zone | How it is assigned |
| --- | --- |
| sweet | Decode stays within 10% of the peak bucket, and accept has not fallen 8 points from that peak. At least two turns |
| decay | Decode is under 90% of the peak, or accept is down 8 points or more on a later bucket |
| cliff | New-tokens/TTFT is under 55% of the healthy prefill rate from buckets under 100k, on a bucket that starts at 100k or above |
| thin | Fewer than two turns in the bucket |
| busy | The turn shared the engine with another live session |

The headline is the measured place to tune toward. With a solo peak, that is the last sweet bucket that has at least two turns. When the window is all parallel work, the headline is the best-sampled session band and how full the context cap is.

A bend line appears when the curve has something to say: the first bucket after the peak that is decay or cliff, `corr(decode, context)` when that correlation is −0.45 or stronger, `corr(decode, accept)` when that correlation is 0.45 or stronger, and any long-context tok/cycle outliers held out of the curve (tok/cycle ≥ 8, prompt ≥ 100k, more than twice the median, and at least five cycle samples).

Parallel rows sit under the solo table. `2 sessions`, `3 sessions`, and so on report decode, accept, and new/TTFT for turns whose peak overlap was that deep. The comparison with solo uses solo turns in the same context buckets, and it waits for at least two of those solo turns.

Dials are ranked by how much they move decode. The largest is highlighted. Throttle and memory pressure are compared inside one session count, so a busy batch is kept on the sessions dial. A dial can also name KV bytes per token, a context cap that sits past the knee, or prompts filling that cap. `request_max_tokens` in the log is the cap. Prompts can run past it; the factors line shows that fill as a percent of the cap.

On a short terminal the sweet-spot table folds down to the headline and the top dials.

### Hit matrix

Under the sweet spot, MTP accept is drawn as a block grid.

Rows are peak parallel sessions: `1`, `2`, `3`, `4+`.

The left grid uses the same context buckets as the sweet spot. On a terminal 110 columns or wider, a second grid sits beside it: how full the context cap is.

`<50%` · `50–75` · `75–90` · `90–100` · `>cap`

`>cap` is a prompt larger than `request_max_tokens`.

Under the grids, draft depth `d1` through `d6` is drawn twice: once for solo generations and once for shared ones. The cascade shows whether the speculative hit holds as the draft looks further ahead, and how a shared batch compares with a solo one.

| Glyph | Accept |
| --- | --- |
| `██` | 88% and above |
| `▓▓` | 75% and above |
| `▒▒` | 60% and above |
| `░░` | 45% and above |
| `▁▁` | below 45% |
| `··` | no sample in that cell |

A single block, such as `█·`, is one turn. Two blocks are two or more turns, so the cell is past a one-off.

Yellow lines under the grid name the steepest slide the window actually contains: accept against context, accept against session count, and accept against draft depth. A slide is shown when both ends have at least two turns and accept falls by 8 points or more. The long-context tok/cycle outliers held out of the sweet spot are held out of the matrix too.

A short terminal shows the sessions × context grid. The cap-fill grid and the depth cascade join it once there is room.

### Recent turns

The table lists each completion:

`TIME` `PROMPT` `SES` `OUT` `DECODE` `TTFT` `ACCEPT` `T/CYC`

Wide terminals add `WALL`, `NEW`, `RESTORE`, and `FINISH`. The newest row is cyan. Other rows take the zone color.

The strip above the table is the latest turn: finish reason, depth breakdown, d0, cache hit and new tokens, lookup, restore, SSD, copy rate, emit mix (init / draft / bonus / verify), and a factors line. Factors include session count, zone, cap fill, prefill throttle with the chunk size and KB/token, KV size, memory pressure (`soft` or `hard`), late-join, and prefill that ran over the memory cap.

## How to read the columns that decide a tweak

**SES** is the peak number of generations alive at the same time. Overlap is wall-clock: a turn runs from `end − elapsed` to `end`, and two turns count as concurrent when they share more than two seconds. The engine's own batch size, Lightning sequence count, and a late-join handoff also raise the count. A long generation that meets many requests one after another stays at the depth that was actually live together.

**NEW/TTFT** is uncached prefill: suffix tokens divided by time to first token. Restore stays on its own column because a cache hit of a few hundred milliseconds is load time, while a small suffix that still takes seconds is per-token prefill cost growing with the cached context.

**Accept and tok/cycle** move together on this model. When accept falls as the prompt grows, decode falls with it: the speculative draft is landing less often, so each cycle yields fewer tokens.

When the solo curve is missing, the panel says to raise `--seed`. Each log file is large because prompts are written in full, and a short seed can contain only the latest parallel tail.

## Modes

```bash
lmstudio-dash                         # curses dashboard, follows the newest log
lmstudio-dash --once                  # print one snapshot and exit
lmstudio-dash --once --no-color       # snapshot with color off
lmstudio-dash --plain                 # one line per new completion
lmstudio-dash --self-test             # parse a built-in sample and exit
lmstudio-dash --seed 24               # load more recent files before following
lmstudio-dash --log-dir ~/logs        # server log root
lmstudio-dash --keep 300              # turns retained in memory
lmstudio-dash --rows 15               # table rows in --once output
```

`--seed` defaults to 12, the newest files in numeric order (`2026-12-17.99.log` is older than `2026-12-17.230.log`). `--keep` defaults to 300. If stdout is not a terminal, the tool follows in plain mode.

### Keys

`q` quit · `p` pause · `c` clear · `j` / `k` scroll · `g` / `G` top / end

## What it parses

Lines from the oMLX scheduler and MTP batch generator, matched out of the surrounding log:

- `Running chat completion` — model and message count
- `Prefix cache restore for <request-id>` — cached tokens, suffix, lookup, restore
- `SSD prefetch` — throughput
- `Reserved prefill capacity`
- `Prefill throttled for <request-id>` — chunk shrink and KB per token
- `Memory pressure level` — transition into `soft` or `hard`
- `Prefill above max_bytes`
- `MTP path activated for uid=N` — batch size and primed tokens
- `Lightning MTP batch activated for N sequences`
- `MTP[uid] finish=... accept=N/M depth[...] timing[...]`
- `Chat completion:` — prompt, output tokens, tok/s, TTFT, finish reason, `request_max_tokens`

Several requests can be in flight at once. A completion is bound to its prefix-cache request and its MTP uid. `finish=late-join-handoff` and `finish=batch-standard-calibration` stay on a per-uid shadow so they are kept off the request that is still prefilling. `finish=stop` is the accept rate for that generation.

## Color

Bright white and bold for titles and rolling stats, so the upper panel stays readable in macOS Terminal. Green is a healthy accept or a sweet bucket, yellow is decay, busy, or a mid accept, red is a cliff or a low accept, cyan is the newest row and the model name.
