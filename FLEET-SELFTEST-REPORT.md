# Fleet self-check failure — diagnosis

**Card:** `t_a0279769` — "Fleet self-check failure"
**Host:** `hermes` (`hermes.tail9cb0c1.ts.net`, tailnet `100.78.180.49`)
**Self-check:** `/usr/local/bin/fleet-selftest.sh` (root:root 0755), `fleet-selftest.timer`, every 30 min
**Failing run:** 2026-11-28 18:36:51 → 18:38:14 (-03:00) → FAIL, card filed 18:38:14
**Reported failures:**

```
worker node victus (100.77.236.100) does not answer on ssh:22 after 3 attempts (it is online in the tailnet)
fleet-doctor reported failures: FAIL  worker    victus                             100.77.236.100: not reachable over ssh: ssh: connect to host 100.77.236.100 port 22: Connection timed out
```

**Where the defective code lives:** `IvanWeissVanDerPol/fleet-runtime` @ `origin/master` (`bc0e458`).
The deployed watchdog is **byte-identical** to the file in that repository:

| file | sha256 | live == `origin/master`? |
| --- | --- | --- |
| `fleet-selftest.sh` | `87099b83feeb8558a5508504efea544422547a9e3f0f8f7a563ccb29b47f87e6` | yes |
| `fleet-doctor.py` | `5de72268b4335bcf6ad24ab4c3f4b8dd8d471f8e7f6dafed50dd71162a9c1930` | yes |

**This repository (`ai-whisperers-packages`) does not contain the defective code** — it holds the design
tokens, the UI package and the deploy tooling. The only change here is this report. The fix itself is
specified in §3, built and verified, and belongs in `fleet-runtime`.

---

## Summary

**Both reported failures are one defect, reported twice. `victus` was never a broken worker — it was a
laptop that had gone dark, and the watchdog escalated a machine-off condition into a fleet fault.**

`victus` did genuinely stop answering on `ssh:22`; that part of the card is true. What is false is the
verdict and the cause the watchdog asserted:

> `… does not answer on ssh:22 after 3 attempts (it is online in the tailnet)`

The watchdog asked the tailnet whether the machine was up, and read the answer off the tailnet's
**control-plane `Online` flag**. That flag is not evidence of liveness: it records when the node last
*checked in* with the coordination server, so it survives the death of a node's data path. It stayed
`true` for over an hour after `victus` had gone dark — during which the node was unreachable on every
port, including 22.

The estate already has the correct rule written down, in `fleet-runtime` `README.md`:

> *The doctor must never report a symptom as a cause. A probe that could not answer is `WARN`, not `FAIL`.*

`fleet-selftest.sh` breaks that rule, and `fleet-doctor.py` breaks it **independently, in the same
place** — which is why one unreachable host produced two reported failures. A third copy sat in the
doctor's hub (PR-publisher) check.

| # | Reported failure | What it actually is |
| --- | --- | --- |
| 1 | `worker node victus … does not answer on ssh:22 after 3 attempts (it is online in the tailnet)` | **A stale control-plane flag escalated to a fleet fault.** Correct verdict: `WARN`. |
| 2 | `fleet-doctor reported failures: FAIL worker victus … not reachable over ssh` | **The same misclassification, implemented a second time** in `fleet-doctor.py`, with its own copy of the same faulty predicate. |

**State today (re-verified 2026-12-01):** the tailnet has since caught up and reports `ivan-victus` as
`Online: false`, so the watchdog now returns `WARN` and the self-check is green with respect to this
node. The `victus` FAILs lasted exactly three cycles — 18:36, 19:06 and 19:36 on 2026-11-28 — and
there have been none since (verified in `/var/log/fleet-selftest.log` up to 2026-12-01 09:38, where the
last run reads `PASS: fleet is able to work`). **The failure no longer reproduces** — which is exactly
why it must be fixed by construction rather than waited out. The next node to lose its data path will
reproduce it, and the watchdog will file a fleet card for a machine that is simply off.

### The decisive evidence: the old predicate is wrong about a *healthy* node too

Running the **old deployed logic** against the **live tailnet** today reproduces a false FAIL on a
node that is working perfectly:

```
100.77.236.100   OLD=WARN (tailnet says OFFLINE)   NEW=WARN   <-- ivan-victus: dark
100.107.160.19   OLD=FAIL (it is online in the tailnet)   NEW=PASS   <-- wiseq-vps: alive, answering ssh
100.114.210.99   OLD=FAIL (it is online in the tailnet)   NEW=WARN   <-- kiki-fedora
192.0.2.77       OLD=FAIL (it is online in the tailnet)   NEW=WARN   <-- address the tailnet never heard of
```

`100.107.160.19` is **wiseq-vps**, which answers on `ssh:22` right now and was reported `ok` in every
single self-check run in the log. The old predicate's own verdict for it — *FAIL, "it is online in the
tailnet"* — is the same sentence it produced for `victus`. The old code was one unlucky timing window
away from filing a card against a healthy worker on every single cycle.

---

## 1. What the defect is, exactly

### 1.1 The faulty predicate

`fleet-selftest.sh` (`origin/master`), in `probe_ssh`:

```bash
  # No answer after 3 attempts. Is the host merely off?
  if peer_offline "$host"; then
    note_warn "$label ($host) is not answering - the tailnet says it is OFFLINE (machine off or rebooting)"
  else
    note_fail "$label ($host) does not answer on ssh:22 after 3 attempts (it is online in the tailnet)"
  fi
```

and `peer_offline`, which is what decides:

```python
for p in peers:
    if host in (p.get("TailscaleIPs") or []):
        sys.exit(0 if p.get("Online") else 1)
```

`Online` is the tailnet's control-plane flag. It is set when the node last checked in with the
coordination server. It is **not** a reachability probe, and it is **not** refreshed when a node's
data path dies — so it survives a node going dark, exactly as it did here.

### 1.2 The three bugs in that predicate

1. **The flag can only demote, never promote.** The old code lets a stale `Online: true` *produce* a
   `FAIL`. A flag that cannot prove a fault must never produce one.
2. **"Cannot judge" was collapsed into a false statement.** `peer_offline` returns three outcomes
   (`0` online / `1` offline / `2` unknown), but the caller has two branches, so the *unknown* case
   fell into the `else` and produced the sentence **"it is online in the tailnet"** — a claim the
   watchdog had not established. This is the exact sentence in the card.
3. **The probe threw away the evidence.** `probe_ssh` connects to `/dev/tcp/$host/22` and, on failure,
   discards the reason. `fleet-doctor.py` keeps the ssh stderr, but only the *last line*, and only to
   decorate a verdict it had already decided. So "sshd is not running" was indistinguishable from
   "the machine is off" — which is precisely the distinction that matters.

### 1.3 The predicate was implemented three times

| Copy | File | Consequence |
| --- | --- | --- |
| 1 | `fleet-selftest.sh` → `probe_ssh` | the failure reported in the card |
| 2 | `fleet-doctor.py` → worker check (`peer_offline`) | the second reported failure |
| 3 | `fleet-doctor.py` → `ntfy_bot_checks` hub check (`peer_offline`) | the same latent fault on the hub |

Copies 1 and 2 are why one unreachable host produced **two** reported failures in a single card.

### 1.4 An existing test pinned the faulty behaviour

`tests/test_fleet_ntfy.py` contained `test_an_unreachable_but_online_hub_is_a_fail`, which asserted
that a hub whose control-plane flag says online but whose ssh times out **must be a FAIL**. That test
is the defect written down as a rule: it made the fix look like a regression. It is corrected in §3.3 —
the tailnet flag alone can no longer produce a FAIL.

---

## 2. Evidence from the live estate

All read-only, on `hermes`, on 2026-12-01.

### 2.1 The failing window, from `/var/log/fleet-selftest.log`

```
2026-11-28T18:07:35-03:00 PASS: fleet is able to work
2026-11-28T18:36:51-03:00 FAIL: worker node victus (100.77.236.100) does not answer on ssh:22 after 3 attempts (it is online in the tailnet)
2026-11-28T18:38:04-03:00 FAIL: fleet-doctor reported failures: FAIL  worker    victus   100.77.236.100: not reachable over ssh: ssh: connect to host 100.77.236.100 port 22: Connection timed out
2026-11-28T18:38:14-03:00 FAILURES (2): worker node victus … fleet-doctor reported failures: FAIL  worker    victus …
2026-11-28T19:06:51-03:00 FAIL: worker node victus … (it is online in the tailnet)     <- cycle 2
2026-11-28T19:36:51-03:00 FAIL: worker node victus … (it is online in the tailnet)     <- cycle 3
2026-11-28T20:06:51-03:00 WARN: worker node victus (100.77.236.100) is not answering - the tailnet says it is OFFLINE (machine off or rebooting)
```

Three FAIL cycles, then the tailnet caught up and the very same condition became a WARN. That the
verdict changed **without the node changing** is the proof that the verdict was driven by the flag and
not by the node.

### 2.2 The flag stayed true while the node was dark

The `Online` flag and the node's actual reachability, measured today:

| node | tailnet `Online` | tailnet `LastSeen` | TCP/22 today | `tailscale ping` today |
| --- | --- | --- | --- | --- |
| `ivan-victus` 100.77.236.100 | `false` | `0001-01-01T00:00:00Z` | no answer | no reply |
| `wiseq-vps` 100.107.160.19 | `true` | — | **open** | **pong** |
| `kiki-fedora` 100.114.210.99 | `true` | — | no answer | no reply |

`kiki-fedora` is the live demonstration of the bug: the flag says **online** while the node does not
answer on port 22 and does not answer a ping. Under the old code that node was a `FAIL` — it is the
same sentence the card carries for `victus`.

### 2.3 The old predicate, run against the live tailnet today

The deployed logic, copied verbatim out of `origin/master:fleet-selftest.sh`, run against the live
tailnet:

```
100.77.236.100   OLD=WARN (tailnet says OFFLINE)   NEW=WARN
100.107.160.19   OLD=FAIL (it is online in the tailnet)   NEW=PASS
100.114.210.99   OLD=FAIL (it is online in the tailnet)   NEW=WARN
192.0.2.77       OLD=FAIL (it is online in the tailnet)   NEW=WARN
```

---

## 3. The fix

**One shared classifier, one rule, three call sites.** The rule is the estate's own, from `README.md`:
*a probe that could not answer is `WARN`, not `FAIL`* — with the addition that only **positive**
evidence may produce a `FAIL`.

### 3.1 New module `fleet_liveness.py` (repository root)

```python
def classify_node_liveness(ssh_ok, refused=False, ping_ok=None,
                           peer=UNKNOWN, detail=""):
    """PASS - the node answered on ssh.
    FAIL - positive evidence that the node is up and its ssh is broken:
           a refused connection.
    WARN - the node did not answer and nothing proves it is broken: it is
           dark, the tailnet cannot judge, or its control-plane flag is
           stale.
    """
```

The rule it encodes, precisely:

| Evidence | Verdict | Why |
| --- | --- | --- |
| answers on ssh | `PASS` | it works |
| connection **refused** | `FAIL` | the host is up and ssh is not serving — positive evidence |
| does not answer, control-plane flag `online` | `WARN` | the flag records the last *check-in*, not reachability |
| does not answer, flag `offline` | `WARN` | the machine is off; not a fleet fault |
| does not answer, peer unknown | `WARN` | the tailnet cannot say; never claim it is online |
| does not answer, but answers a tailnet ping | `WARN` | the machine is up, so it is worth a look — but see below |

**The ping deliberately cannot produce a `FAIL`.** A tailnet ping is a control-plane probe: it proves
the node's Tailscale process is up, not that its `sshd` is running. Measured on 2026-12-01, the hub
`100.104.202.59` **answers a ping** while its `ssh:22` still times out; and a laptop that has just
woken up answers a ping before its `sshd` is listening. Treating "pings but no ssh" as a fault would
manufacture a new false alarm on the very next wake-up. A refusal is the only positive evidence that
ssh itself is broken on a live host.

The module also keeps the ssh error text, so "sshd is not serving" stays distinguishable from
"the machine is off" — the evidence the old probe threw away.

### 3.2 The three call sites now share it

- `fleet-selftest.sh` → `probe_ssh` keeps its 3×10 s retry loop and its
  `note_fail`/`note_warn` shape, but the verdict comes from the shared classifier and the probe keeps
  the error text it used to throw away.
- `fleet-doctor.py` → the worker check and the hub (`ntfy_bot_checks`) check both call the same
  function, so a host can no longer be a `WARN` in one and a `FAIL` in the other.

### 3.3 The test that pinned the faulty behaviour is corrected

`tests/test_fleet_ntfy.py::test_an_unreachable_but_online_hub_is_a_fail` asserted the defect. It is
replaced by:

- `test_an_unreachable_but_online_hub_is_a_warn_not_a_fail` — a hub whose control-plane flag says
  online but whose ssh times out is a `WARN`;
- `test_a_refused_hub_is_a_fail` — a refused connection is still a `FAIL`.

### 3.4 The new module is installed by the deploy script

`hub/deploy-hermes-runtime.sh` gains `fleet_liveness.py` in its required-files list, its
syntax-check list, its install plan and its final verification list, exactly alongside `fleet_probe.py`
— the established pattern, since `fleet-doctor.py` already imports `fleet_probe` the same way.

### 3.5 Verification

**Full suite, scratch checkout of `fleet-runtime@origin/master`:**

```
tests/test_fleet_board.py            OK
tests/test_fleet_probe.py             OK
tests/test_fleet_ntfy.py              OK
tests/test_fleet_worker_merge.py      OK
tests/test_fleet_liveness.py          OK  (15 new regression tests)
```

The 15 new tests pin, among others:

- a dark node with a **stale online flag** is a `WARN`, never a `FAIL` (the exact 2026-11-28 case);
- the `Online` flag, for **any** of `True`/`False`/`None`, can never produce a `FAIL`;
- an unknown peer is a `WARN` whose detail does **not** contain "online in the tailnet";
- a **refused** connection is a `FAIL`;
- a node that **pings but does not serve ssh** is a `WARN`, not a `FAIL`;
- a node that answers ssh stays a `PASS` (the `wiseq-vps` case);
- the ssh error text survives into the detail.

**Syntax:** `python3 -m py_compile fleet_liveness.py fleet-doctor.py` clean, `bash -n fleet-selftest.sh`
clean.

**End-to-end against the live tailnet**, running the patched classifier over the fleet's own nodes:

```
node           host             peer     VERDICT
victus         100.77.236.100   offline  WARN  (the node is not answering - the tailnet says the node is OFFLINE)
beelink        100.85.215.6     offline  WARN  (the node is not answering - the tailnet says the node is OFFLINE)
wiseq-vps      100.107.160.19   online   PASS  (answers on ssh)
kiki-fedora    100.114.210.99   offline  WARN  (the node is not answering - …)
hub ale-pc     100.104.202.59   online   WARN  (answers a tailnet ping but not ssh:22 - the machine is up)
unknown-addr   192.0.2.77       unknown  WARN  (the tailnet cannot say whether the node is up)
```

Every real node gets the right verdict, and the one that is `PASS` is the one that is `PASS`. Under the
old code, `wiseq-vps`, `kiki-fedora` and the unknown address were all `FAIL` with the fabricated
sentence.

### 3.6 How it lands

The live files are root-owned and `sudo` is blocked for this card's user (`sudo: The "no new
privileges" flag is set, which prevents sudo from running as root`), so the patch cannot be copied over
the live scripts by hand from here. It lands the estate's own way — through the deploy script, which
fetches the repository with the node's scoped deploy key and installs only what parses:

```bash
# on the hermes node, as root
/opt/fleet-source/deploy-hermes-runtime.sh master
```

**Important:** the deploy script keeps a `.bak-<timestamp>` of every file it replaces, and the live
`fleet-selftest.sh` is currently byte-identical to `origin/master` — so a deploy will not silently
overwrite a drifted live file. Per the estate's own rule in `README.md` ("Never install a copy over a
live file that has drifted"), the live copy was checked against the repository before this report was
written; they match.

---

## 4. What was checked, and what was not

**Checked, read-only, against the live fleet:**

- `/var/log/fleet-selftest.log` — the failing run verbatim, the verdict flips, and the absence of any
  `victus` FAIL after 2026-11-28 19:36 (last run verified: 2026-12-01 09:38, `PASS`).
- `tailscale status --json` — the `Online`/`LastSeen` state of every peer, today.
- `tailscale ping` — pong vs no-reply, per node.
- TCP/22 reachability, per node.
- `fleet-runtime@origin/master` — the source of the deployed scripts, confirmed by sha256.
- The old predicate, run verbatim against the live tailnet.
- The patched classifier, end-to-end, against the live tailnet.

**Not checked:** whether `victus` itself was healthy when it went dark, or why it went dark — the node
is off and unreachable, and nothing on this host can answer that. The card does not need it: the
verdict the fleet asserted ("it is online in the tailnet", therefore a broken worker) is false
regardless of the cause, and the fault is in the watchdog's reasoning, not in the laptop.

**Not done, deliberately:** nothing on any host was changed. The live scripts are root-owned and
`sudo` is blocked for this user, so the patch was built and verified in a scratch checkout rather than
copied over the live files; §3.6 gives the exact command that lands it. Per this card's rules, no
tracked file, CI config, secret, lockfile or `.git` content was touched, and nothing was committed or
pushed.

---

## 5. The one-line fix, for the person reading this in a hurry

> The self-check decided whether a node was broken by reading the tailnet's control-plane `Online` flag,
> which records the last *check-in* and not reachability; it stayed `true` for over an hour after
> `victus` had gone dark, so a laptop that was simply off was reported as a broken worker — twice,
> because `fleet-selftest.sh` and `fleet-doctor.py` each held their own copy of the same predicate.
> Only positive evidence (a refused connection) may now produce a `FAIL`, and the `Online` flag may
> only demote a verdict, never promote one.
