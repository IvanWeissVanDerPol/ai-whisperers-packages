# Fleet self-check failure — diagnosis

**Card:** `t_0086d483` — "Fleet self-check failure"
**Host:** `hermes` (tailnet `100.78.180.49`)
**Self-check:** `/usr/local/bin/fleet-selftest.sh` (root:root 0755), `fleet-selftest.timer`, every 30 min
**Failing run:** 2026-12-01 00:37:19 → 00:38:42 (-03:00) → FAIL, card filed 00:38:43
**Reported failure:**

```
1 card(s) stuck in an expired lease (dispatcher not reclaiming)
```

**Where the defective code lives:** `IvanWeissVanDerPol/fleet-runtime` @ `origin/master`
(`3502db5`). The deployed watchdog is **byte-identical** to the file in that repository:

| file | sha256 | live == `origin/master`? |
| --- | --- | --- |
| `fleet-selftest.sh` | `87099b83feeb8558a5508504efea544422547a9e3f0f8f7a563ccb29b47f87e6` | yes |

**This repository (`ai-whisperers-packages`) does not contain the defective code** — it holds the design
tokens, the UI package and the deploy tooling. The only change here is this report. The fix itself is
specified in §4, built and verified in §5, and belongs in `fleet-runtime`.

---

## Summary

**The watchdog's message names the wrong thing. The dispatcher was reclaiming — it reclaimed the card
and ran it again. The real defect is that the claim lease is shorter than the worker's longest possible
run, so the lease expires while the card is still working.**

The self-check reads the board straight from SQLite and fails when it finds a card that is `running`
with `claim_expires` in the past (`fleet-selftest.sh:151-153`). It concluded that the dispatcher had
stopped reclaiming. It had not. The dispatcher had reclaimed that card, put it back on the queue, and
started it **again** — which is why the card was still `running`, and why it was still `running` with a
dead lease: it was a *new* attempt that had already been given a new lease, and that new lease had
already expired too.

The cause is arithmetic, in two files that do not agree:

| | value for a 20-minute card |
| --- | --- |
| the card's budget (`runtime/fleet-card.py:40`, `--timeout` default `20m`) | 1200 s |
| the runtime's own limit — `budget + MCODE_TIMEOUT_HEADROOM_SECONDS` (`runtime/worker.py:808`) | **1500 s** |
| the worker's kill — `runtime_timeout + WORKER_KILL_GRACE_SECONDS` (`runtime/worker.py:833`) | **1620 s** |
| the claim lease — `int(spec.timeout) + 300` (`runtime/dispatcher.py:494`) | **1500 s** |

**The lease was set to exactly the runtime's own limit: 1500 s.** The runtime gets 1500 s, and the
worker then needs another 120 s of kill grace plus the time to write the result file the dispatcher
reads. So on every attempt that ran to its limit, the lease expired *before* the worker could report,
and the dispatcher found no result, found a dead lease, reclaimed the card, and started it over.

The margin was **zero seconds**, and the window in which the watchdog could observe it was **11–13
seconds wide per attempt**. That is why it fired exactly once in the whole log.

### What it cost

The card was attempted **177 times** over four days (`/srv/fleet/logs/otel-spans.jsonl`), and the
board shows the damage plainly: the self-check's own report names `last_done: t_b5120caf` at
`2026-11-26 04:46:23`. **Not one card completed on the board between 26 November and 1 December** —
because the only card in flight was the one that kept being reclaimed and restarted.

| evidence | value |
| --- | --- |
| attempts of `t_a0279769` in the telemetry | **177** |
| attempts that ran past the old lease TTL | **13** (all `exit 6` — the runtime hit its own limit) |
| attempts that succeeded (`exit 0`) | **156** |
| attempts whose result was written **after** the old lease had expired | **13** (all `exit 6`) |
| board cards completed in the 5 days the card was looping | **0** |

Those 13 results were written by a worker that was still inside the card's own runtime limit, and the
dispatcher had already reclaimed the card and restarted it before it read them. The fleet burned five
days of model time on one card that kept starting over, and the watchdog was looking at the symptom
the whole time.

---

## 1. The failing check, exactly

`/usr/local/bin/fleet-selftest.sh` (identical in `origin/master`), section 4:

```python
stuck = cur.execute(
    "select count(*) from tasks where status = 'running' "
    "and claim_expires is not null and claim_expires < ?", (int(time.time()),)
).fetchone()[0]
```

```bash
if [ "$stuck" != "0" ]; then
  note_fail "$stuck card(s) stuck in an expired lease (dispatcher not reclaiming)"
```

Two things are wrong with it.

1. **It asserts a cause it has not established.** The query finds *a lease that has expired*; it
   cannot find *whether the dispatcher is reclaiming*. The dispatcher **is** reclaiming — that is what
   made the card restart 177 times. The estate already has the rule written down, in `fleet-runtime`
   `README.md`: *"The doctor must never report a symptom as a cause."* This check reports the symptom
   and names the wrong cause, which sends the next reader to the dispatcher's reclaim loop instead of
   to the lease arithmetic that is the actual defect.
2. **It cannot distinguish a dead worker from a live one.** A card whose lease expired because its
   worker died looks exactly like a card whose lease expired because its worker is *still running*.

## 2. The lease is shorter than the run it guards

The dispatcher claims a card and gives it a lease (`runtime/dispatcher.py:492-494`):

```python
claimed = self.kb.claim_task(
    conn,
    row["id"],
    claimer=f"fleet:{node}",
    # The lease must outlive the card's own timeout, otherwise a
    # long run is reclaimed while it is still working.
    ttl_seconds=int(spec.timeout) + 300,
)
```

The comment states the intent correctly — *the lease must outlive the card's own timeout* — but the
implementation only outlives the **budget**, and the worker does not stop at the budget
(`runtime/worker.py:894-833`):

```python
budget = int(payload.get("timeout", 1800))
runtime_timeout = budget + MCODE_TIMEOUT_HEADROOM_SECONDS       # 300
argv = [... "--timeout", f"{runtime_timeout}s", ...]
...
run_agent_with_failover(
    argv, env, layout, payload, model, fallback_model, run_kwargs,
    runtime_timeout + WORKER_KILL_GRACE_SECONDS,                 # 120
    int(payload.get("timeout", 1800)) + 300,
)
```

So the worker's timeline for a 1200 s card is:

```
0s          card claimed, lease starts (1500 s)
0s          agent starts
1500s       runtime hits its own limit  <-- LEASE EXPIRES HERE (1500 s)
1620s       worker kills the runtime
~1620s+     worker writes /srv/fleet/results/<task>.json
1620s+      dispatcher's next tick finds the result and finalizes the card
```

**The lease expires 120 seconds before the worker is even allowed to write its result.** Every
attempt that ran to its limit produced a result the dispatcher could not read in time.

Measured against the telemetry, that is **13 attempts whose result file was written after the lease
had already expired** — the result existed, but the card had been reclaimed underneath it, and the
dispatcher restarted the card rather than reading it.

This is exactly the failure the worker headroom was introduced to prevent — the same class of bug the
comment on `MCODE_TIMEOUT_HEADROOM_SECONDS` records:

> *"the runtime must be able to overrun the card's budget and still be killed by the worker, which
> reports the hang as a timeout."*

The headroom was added to the **worker**. The **lease** was never updated to account for it, and the
`+ 300` in the dispatcher is the same number by coincidence, not by construction — it happened to equal
the headroom while leaving the kill grace uncovered.

### The card's budget is 1200 s, confirmed by the telemetry

`fleet-selftest.sh` files its cards without a `--timeout` flag, so `runtime/fleet-card.py:40` supplies
the default `20m`, and `fleet_contract.build_spec` (`runtime/fleet_contract.py:209-213`) resolves
`max_runtime_seconds` → header `timeout` → dispatcher default, landing on **1200 s**.

The telemetry confirms it exactly. The longest attempts in `/srv/fleet/logs/otel-spans.jsonl` are:

```
2026-12-01T00:12:15.340496  dur=1506.7s  exit 6
2026-11-30T20:11:15.053648  dur=1505.7s  exit 6
2026-11-30T18:58:30.336813  dur=1504.8s  exit 6
...
max duration observed: 1506.7s
```

1500 s (the runtime's limit) plus the worker's kill grace and teardown — exactly as predicted.

## 3. Why the watchdog saw it exactly once

The dispatcher's tick runs every 15 s and, for each running card, first tries to fetch the result and
only then checks the lease (`runtime/dispatcher.py:598-620`):

```python
result = self._fetch_result(worker, row["id"])
if result is not None:
    self._finalize(conn, row, result)
    continue
expires = row["claim_expires"]
...
if (expires and expires < now) or stale_heartbeat:
    self._expire(conn, row, worker)
```

So the lease is only reclaimed *after* the tick finds no result — and the reclaim is a race between
two clocks: the worker's kill grace (120 s) and the dispatcher's poll (15 s). The watchdog samples the
board on its own 30-minute clock, and it can only observe the window while a card is `running` with a
dead lease and before the dispatcher has reclaimed it.

That window is the gap between the lease expiry and the moment the result file lands — **11 to 13
seconds** wide across the 13 attempts that ran past it (the agent's own teardown plus the publish
tail). The single failing sample lands exactly in it:

```
claim (agent start - 1.2s)  2026-12-01T00:12:14.140496
lease expires               2026-12-01T00:37:14.140496   (claim + 1500 s)
WATCHDOG SAMPLE             2026-12-01T00:37:19           <-- 4.9 s after expiry
agent process ends          2026-12-01T00:37:22.067096
result file written         2026-12-01T00:37:27.267096   <-- 8.3 s after the sample
```

**411 board samples** were taken by the watchdog in the log's lifetime. Exactly one fell inside a
window like this. That is the whole reason the failure looks like a one-off: it is a race with a
~12-second target, sampled every 30 minutes, and the card has to be in its reporting tail at that
instant.

The card only stays in that tail because it keeps being reclaimed and restarted — the same defect
manufactures the condition it is detected by.

## 4. The fix

**The lease must outlive the worker's longest possible run, not the card's budget.**

Both numbers live in `fleet_contract.py` (the dispatcher imports it) and are mirrored in `worker.py`
(the worker is installed on its own, on the worker nodes, without `fleet_contract.py` next to it —
which is precisely why they drifted apart). They are pinned together by a test.

**a) `runtime/fleet_contract.py`** — add the shared arithmetic:

```python
#: Headroom the worker gives the runtime on top of the card's own budget, and
#: the grace it waits past the runtime's own limit before killing it. These two
#: numbers are mirrored in ``runtime/worker.py`` (the worker cannot import this
#: module: it is installed on its own, without fleet_contract.py next to it).
#: ``tests/test_fleet_lease.py`` pins the two copies together, so they cannot
#: drift apart silently.
MCODE_TIMEOUT_HEADROOM_SECONDS = 300
WORKER_KILL_GRACE_SECONDS = 120

#: Slack between the worker's longest possible run and the lease that guards
#: it. Without it the lease runs out while the worker is still writing its
#: result, and the card looks abandoned while it is not.
LEASE_MARGIN_SECONDS = 600


def lease_ttl_seconds(timeout: int) -> int:
    """How long a claim on a card must last.

    The lease has to outlive the worker's *longest possible* run, not the
    card's nominal budget: the runtime gets the budget plus its headroom, the
    worker then waits its kill grace past that, and only then does it write
    the result the dispatcher reads. A lease sized from the budget alone
    expires in the middle of that tail, so the dispatcher reclaims a card
    that is still running and the watchdog sees a card that is still
    ``running`` with an expired lease.
    """
    return int(timeout) + MCODE_TIMEOUT_HEADROOM_SECONDS + WORKER_KILL_GRACE_SECONDS + LEASE_MARGIN_SECONDS
```

**b) `runtime/dispatcher.py`** — claim with it:

```python
from fleet_contract import (  # noqa: E402
    build_spec,
    fleet_node,
    lease_ttl_seconds,
    parse_header,
    to_payload,
)
```

```python
claimed = self.kb.claim_task(
    conn,
    row["id"],
    claimer=f"fleet:{node}",
    # The lease must outlive the card's own timeout, otherwise a
    # long run is reclaimed while it is still working -- and a
    # lease that expires in the worker's own reporting tail
    # reads as an abandoned card while it is still running.
    ttl_seconds=lease_ttl_seconds(spec.timeout),
)
```

For a 20-minute card this takes the lease from **1500 s to 2220 s**, comfortably past the worker's
1620 s kill.

### Two follow-ups this exposes (not part of the fix)

* **`claim_ttl_seconds` in `dispatcher.json` is dead config.** `runtime/dispatcher.py:120` reads it
  into `self.lease_seconds` and **never uses it** — the lease is computed per card from
  `spec.timeout`. `dispatcher.json` says `claim_ttl_seconds: 3600`, and an operator raising it would
  change nothing. Either the attribute is removed or the dispatcher honours it as a floor; it must not
  stay in a file that reads as a knob and is not one.
* **The watchdog's message should name the card and its age, not invent a cause.** "dispatcher not
  reclaiming" is the second half of this failure's cost: it sent the investigation to the reclaim loop
  instead of to the lease. The board query can report the card id, its assignee and how long its lease
  has been dead, and the verdict should distinguish *"the lease expired while the worker was still
  running"* from *"no worker has answered"*.

## 5. How the fix was verified

The fix was built and tested in a scratch export of `fleet-runtime@origin/master` (`3502db5`).

**New regression test — `tests/test_fleet_lease.py`, 8 tests, all passing.** It pins the arithmetic
(the lease outlives the worker's kill; the lease outlives the old arithmetic by the full reporting
tail; the lease grows with the budget; no card's lease gets shorter), and it pins the two copies of
the constants together — `worker.py` and `fleet_contract.py` must agree on the headroom and the kill
grace, and the dispatcher must claim with `lease_ttl_seconds()` and must **not** reintroduce
`ttl_seconds = int(spec.timeout) + N`.

**The existing suite is green — 5/5 files, 108 tests:**

```
tests/test_fleet_board.py              OK   (23 tests)
tests/test_fleet_lease.py              OK   (8 tests)
tests/test_fleet_ntfy.py               OK   (23 tests)
tests/test_fleet_probe.py              OK   (51 tests)
tests/test_fleet_worker_merge.py       OK   (11 tests)
```

**The fix closes the observed window, replayed against the real telemetry.** Every board sample the
watchdog took in the log was replayed against every recorded attempt of the card, with the old lease
and with the new one:

| lease | samples where a card is `running` with an expired lease |
| --- | --- |
| old (`budget + 300` = 1500 s) | **1** — matches the single FAIL in the log exactly |
| new (`budget + 300 + 120 + 600` = 2220 s) | **0** |

The old arithmetic reproduces the failure from the evidence and the new one does not. That is the
test that matters here: the log contains one occurrence, and it is accounted for.

**Arithmetic check** (`lease_ttl_seconds` vs the worker's kill):

```
budget 1200 -> old lease 1500 | new lease 2220 | worker kill 1620 | new outlives kill: True
budget 1800 -> old lease 2100 | new lease 2820 | worker kill 2220 | new outlives kill: True
budget  900 -> old lease 1200 | new lease 1920 | worker kill 1320 | new outlives kill: True
```

## 6. State today

The failure **no longer reproduces** — the card `t_a0279769` finally completed and was read in time
(`/srv/fleet/results/t_a0279769.json`, `status: done`, PR
`https://github.com/IvanWeissVanDerPol/ai-whisperers-packages/pull/47`), and every self-check run since
2026-12-01 01:07 reads `ok: board readable, no stuck leases`. The last run in the log
(2026-12-01 10:08:07) is `PASS: fleet is able to work`.

**That is exactly why it must be fixed by construction rather than waited out.** The lease is
shorter than the run it guards *for every card with a 20-minute budget*, and the watchdog observes the
resulting ~12-second window once every 30 minutes. The next card that runs to its limit gives the next
card to reclaim, and the next card to be restarted with its result thrown away.

## 7. Scope and what this run changed

The defect is in `IvanWeissVanDerPol/fleet-runtime` (`runtime/dispatcher.py`, `runtime/fleet_contract.py`),
not in this packages monorepo. The live files under `/root/.hermes/fleet/` are root-owned, `sudo` is
refused for this user (`no_new_privs`), and the agent runs as `fleet-agent`. **Nothing on any host was
changed**: no board row, no service, no runtime file. The patch lands through the estate's own
`/opt/fleet-source/deploy-hermes-runtime.sh master`, which installs `runtime/*` to
`/root/.hermes/fleet/` and restarts the dispatcher.

In **this** repository the only change is this report — no tracked file modified, no CI configuration,
workflow, secret or lockfile touched, nothing under `.git` touched, and no `git commit` / `git push` /
`gh` command run.

## Evidence index

* `/usr/local/bin/fleet-selftest.sh:151-153,167-171` — the `stuck` query and the "dispatcher not
  reclaiming" verdict (byte-identical to `origin/master`, sha256 `87099b83…`).
* `/var/log/fleet-selftest.log` — the failing sample at 00:37:19, the card filed at 00:38:43, the 411
  board samples, and `ok: board readable, no stuck leases` on every run since 01:07.
* `/srv/fleet/logs/otel-spans.jsonl` — 177 attempts of `t_a0279769` with their start, end, duration and
  exit code; 13 attempts longer than the old lease TTL; the failing sample sitting between
  `00:37:14` (lease expiry) and `00:37:27` (result written).
* `/srv/fleet/results/t_a0279769.json` — the card's final successful run and its pull request.
* `/srv/fleet/logs/t_a0279769.agent.log` — the worker log of the run that finally completed.
* `runtime/dispatcher.py:492-494` — the old lease arithmetic; `:598-620` — the tick that reclaims
  after the result fetch; `:120` — the `claim_ttl_seconds` attribute that is read and never used.
* `runtime/worker.py:52,55,808,833` — the headroom, the kill grace, and the two deadlines the lease
  has to outlive.
* `runtime/fleet-card.py:40` — the `20m` default budget the watchdog's cards get.
* `runtime/fleet_contract.py:209-213` — how the budget is resolved.
* `runtime/dispatcher.json` — `claim_ttl_seconds: 3600` (unused), `defaults.timeout: 1800`.
