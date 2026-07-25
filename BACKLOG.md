# Backlog

Known-but-unfixed items, carried out of the review pass on
`claude/game-area-border-tGA5P`. Each was investigated and reproduced (or
explicitly not reproduced) — the evidence is recorded here so nobody has to
re-derive it. Ordered by value.

---

## 1. Mute (key `5`) only silences music, not SFX

**Status:** confirmed defect · **Size:** medium · **User-facing:** yes

The splash screen labels key `5` as "mute" with no qualifier, but `toggleMute()`
only touches the music `<audio>` element. Everything synthesised through the
Web Audio graph keeps playing at full volume: paddle hits, the thunder hit
above rally 5, shield crackle, bullet impacts, score booms, warrior fire SFX,
and the whole defeat/victory cutscene soundtrack including the nuclear
explosion MP3.

**Why it is not a one-liner.** 45 nodes connect straight to
`audioCtx.destination`, so there is no single choke point to attenuate:

| File | `connect(…destination)` call sites |
|------|-----------------------------------|
| `index.html` | 17 |
| `cutscenes.js` | 13 |
| `warriors.js` | 13 |
| `warrior-select.js` | 2 |

**Suggested approach.** Create one master `GainNode` on the shared
`AudioContext` and expose it via a small helper (e.g. `sfxOut(ctx)`), then
mechanically rewrite every `connect(X.destination)` to `connect(sfxOut(X))`.
`toggleMute()` then sets that single gain alongside `applyMusicVolume()`. The
rewrite is repetitive but low-risk, and every module already receives the same
context from `Cutscenes.init()` / `WarriorSelect.init()`.

**Decide first:** should `5` mute *everything*, or should music and SFX get
separate keys? The current label implies everything.

---

## 2. `drawFrenzyEdgeText()` is dead code — and stale

**Status:** dead since before this review · **Size:** small · **User-facing:** no

`index.html:2481` clears the scrawl canvas with the comment
`// drawFrenzyEdgeText() suspended`. The function (`index.html:2400-2440`) is
never called.

**Recommend deleting rather than reviving.** It is not merely switched off, it
is stale: it draws into a canvas declared `width="912" height="582"` but walks
its perimeter using `SW = 832, SH = 532` (`index.html:601`). The scrolling text
would trace a rectangle 80px narrower and 50px shorter than the canvas — 
misaligned with the 14px gutter it is supposed to follow. That mismatch is a
plausible reason it was suspended in the first place.

Deleting it also retires `#scrawl-canvas` entirely, which is the element whose
unscoped border drew the stray rectangle fixed in `7a5899c`.

**Surface to remove:**

- `index.html:122` — `#scrawl-canvas` CSS rule
- `index.html:516` — `<canvas id="scrawl-canvas">` element
- `index.html:599-601` — `scrawlEl`, `sctx`, `SW` / `SH` / `SG`
- `index.html:1340` — `frenzyTextPerimPos`
- `index.html:2400-2440` — the function itself
- `index.html:2481` — the `sctx.clearRect(…)` call in `draw()`

Recoverable from git history if the effect is ever wanted back — in which case
fix the dimensions to match the canvas.

---

## 3. Possible stuck-key hazard on Shift release

**Status:** NOT reproduced — treat as unverified · **Size:** trivial

Input state is keyed on `e.key`: `keydown` sets `keys[e.key] = true`
(`index.html:1638-1640` for the `keyup` counterpart). For letter keys `e.key`
is case-sensitive and follows the modifier state, so the theoretical sequence
is:

1. hold `d` → `keys['d'] = true`
2. press `Shift` (still holding `d`)
3. release `d` → browser reports `e.key === 'D'` → clears `keys['D']`, leaves
   `keys['d']` stuck `true`

Since `tryPlayerShoot()` tests `keys['d'] || keys['D']`, a stuck `keys['d']`
would mean the paddle charges and fires forever.

**Caveat, and why this is unfixed:** this did *not* reproduce under Playwright —
`keyboard.up('d')` dispatches the literal key regardless of modifier state, so
the harness cannot exercise the real browser behaviour. Needs a manual check on
a physical keyboard before spending effort on it.

**If confirmed,** the fix is to normalise letter keys on both handlers (store
`e.key.toLowerCase()`), or lean on the already-populated `codeKeys[e.code]`,
which is modifier-independent.

---

## Housekeeping

- **Delete the stray `main` branch** — tracked in
  [#3](https://github.com/Edulus/space-pong/issues/3). `master` is the default
  and the branch actually in use; `main` is a leftover sitting 6 commits behind,
  and is a strict ancestor of `master` with 0 unique commits, so nothing is lost.
  Needs a human: ref deletion is blocked in the Claude Code sandbox (hard 403
  from the git proxy). One command: `git push origin --delete main`.

## Explicitly not worth doing

- **The ~33 background `404`s on load.** `loadLocalImages()` probes
  `background_1..160.jpg` and the filenames are genuinely sparse. The `onerror`
  path is part of the design, not a bug.
- **Ball velocity exceeding the speed cap.** Bullet deflection sets
  `ball.speed` from `Math.hypot(vx, vy)` capped at 14 without renormalising
  `vx`/`vy`, so actual travel can exceed it briefly. This is game feel, and a
  design call rather than a defect.
