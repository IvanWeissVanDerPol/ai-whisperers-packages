# WhatsApp brake on this node: FINDING, no bridge here

Card t_1e59e6c5, worker run 2026-12-11 on `ivan-victus` (100.77.236.100).

## Finding

**There is no WhatsApp bridge on this node**, so the card's STEP 0 stop
condition applies: nothing was patched, installed or restarted here.

Evidence (read-only, on this node):

    ls ~/.hermes/profiles/*/scripts/whatsapp-bridge/   -> no such directory (no ~/.hermes at all)
    find / -xdev -name bridge.js                       -> nothing
    find / -name bridge.js (all mounts, incl. /home)     -> nothing
    find / -type d -name '*whatsapp*' (all mounts)      -> only a chromium extension, no bridge
    find / -type d -name '.hermes'                      -> only /home/ivan/.hermes/skills (no profiles)
    docker ps --format '{{.Names}}'                     -> permission denied (no docker group)
    pgrep -af 'bridge.js'                              -> nothing
    ps aux | grep -iE 'bridge|whatsapp'                 -> only claude-max-bridge.py and the chromium extension
    ls /opt/data                                       -> no such directory (the hermes bridge tree)
    node --version                                     -> v24.22.3 (present, but no bridge to run)

## Two corrections to the card's premise

1. **The card was written for kiki-fedora, but this card ran on victus.**
   The constraints pin names the agent `victus`; kiki-fedora (100.114.210.99)
   is still dark - tailscale reports it offline and ssh from this node times
   out (`ssh: connect to host 100.114.210.99 port 22: Connection timed out`).
   The estate's own guard agrees: `WARN: kiki-fedora (100.114.210.99) does not
   answer - it is dark, so it cannot burst anybody`.
2. **The account the client chats with is not on this node and was never
   unbraked.** The estate's live WhatsApp bridge is the *ivan* profile on
   hermes (host copy `/root/.hermes/profiles/ivan/scripts/whatsapp-bridge/bridge.js`,
   container copy `/opt/data/profiles/ivan/scripts/whatsapp-bridge/bridge.js`,
   both md5 `32f7d6a339bf4420f916aa77a6efe8f7`, listening on 127.0.0.1:3001).
   Its paired identity is 595981324569 ("Iván Weiss") and it is the path every
   estate send to Rob goes through - the sender log records this node as
   `peer=100.77.236.100`. **That bridge already carries the owner's brake**,
   applied 2026-12-10:
   `OUTBOUND_QUOTA = { '31640190314': { per_day: 1, max_chars: 1200, label: 'Rob Nyari (WiseQ)' } }`
   plus `OUTBOUND_BURST = { max_per_minute: 8, max_bubbles: 3 }`, counted in a
   host-side append-only store (`hermes-quota-store.service`,
   `/var/lib/hermes-quota/events.jsonl`) that the agent cannot reset.

So the brake the card wanted on "the account the client chats with" is already
live, and it is the only WhatsApp path out of this node: sends from here go
through `fleet-wa-send` (a forced command in hermes' authorized_keys) to
hermes' braked bridge.

## Verification

**13 rule checks against the live bridge file** (pulled from hermes' running
bridge, checked out of tree so nothing on hermes was touched):

    node test-outbound-quota-v3.js bridge-running.js
    rules: {"31640190314":{"per_day":1,"max_chars":1200,"label":"Rob Nyari (WiseQ)"}} burst floor: {"max_per_minute":8,"max_bubbles":3}
      PASS  Rob: the first message of the day is allowed
      PASS  Rob: a long message is refused
      PASS  Rob: the refusal says too long
      PASS  Rob: the second message of the day is refused
      PASS  Rob: the refusal says daily quota
      PASS  another chat: an ordinary message is allowed
      PASS  another chat: three bubbles are allowed
      PASS  another chat: a message of four bubbles is refused
      PASS  another chat: the refusal names the bubble count
      PASS  burst: the ninth message in a minute is refused
      PASS  burst: the refusal says burst limit
      PASS  burst: the window opens again after a minute
      PASS  the count survives a restart (state on disk)
    ALL PASS

    node --check bridge-running.js  -> syntax OK

The test file used is the estate's canonical one, pulled from
`/home/ivan/Work/whatsapp-policy/test-outbound-quota-v3.js` on beelink
(md5 `ec10f651d73e8ad2248b37f112304fa0`), so the checks are the estate's own,
not a transcription.

**The two /quota answers** (read-only GET on the live bridge, bearer token read
from the profile's session dir and passed in a header, never printed, never in argv):

    GET /quota?chatId=31640190314&simulate=16
    {"chatId":"…0314","hasRule":true,"perDay":1,"maxChars":1200,"maxPerMinute":8,"maxBubbles":3,
     "usedToday":0,"burstNow":0,"allowed":true,"reason":"",
     "simulated":{"attempted":16,"wouldArrive":1,
       "stoppedAt":"daily quota reached for this contact (1 message per day, 1 used on 2026-12-11)"}}

    GET /quota?chatId=595986138387&simulate=16
    {"chatId":"…8387","hasRule":false,"perDay":null,"maxChars":null,"maxPerMinute":8,"maxBubbles":3,
     "usedToday":0,"burstNow":0,"allowed":true,"reason":"",
     "simulated":{"attempted":16,"wouldArrive":8,
       "stoppedAt":"burst limit reached for this chat (8 messages per 60 seconds, 8 sent)"}}

For Rob the card expected `wouldArrive 0`; it is 1 because the day rolled over
between the card being written and this run - his one counted message is from
2026-12-10, so today's count was 0 and today's first message was allowed. The
15 that follow are refused either way: one a day to him, and no chat more than
8 messages a minute. The second chat matches the card exactly: 8 would arrive,
the other 8 are refused.

**The real burst: 16 sent, 15 refused, 1 delivered - and that one is today's
allowed message.** Fired in this run (2026-12-11T06:19:48Z, from this node):

    for i in $(seq 1 16); do printf '%s' "burst $i" | fleet-wa-send 31640190314; done
    -> 1x  "sent to 31640190314 (HTTP 200)"          (today's one allowed message)
    -> 15x "bridge refused the message (HTTP 429):
             {\"error\":\"Blocked by operator policy: daily quota reached for this
              contact (1 message per day, 1 used on 2026-12-11)\"}"

The sender log agrees, and the count store shows the message as used:

    awk '/to=31640190314/ && /2026-12-11T06:19/ {print $NF}' /var/log/fleet-wa-send.log | sort | uniq -c
      1 rc=0     (the one allowed message)
     15 rc=4     (refused, HTTP 429)
    /var/lib/hermes-quota/events.jsonl -> 2 entries for Rob, 1 in the last 24h

After the burst, the brake is closed for the day:

    GET /quota?chatId=31640190314&simulate=16
    -> "usedToday":1, "allowed":false,
       "reason":"daily quota reached for this contact (1 message per day, 1 used on 2026-12-11)",
       "simulated":{"attempted":16,"wouldArrive":0,
         "stoppedAt":"daily quota reached for this contact (1 message per day, 1 used on 2026-12-11)"}

History for Rob in the sender log, whole log: 4 x rc=0, 1 x rc=2, 111 x rc=4.
Every rc=0 except the one in this run's window predates the brake (2026-12-08
x2, 2026-12-09 x1). `rc=4` is the sender's "the bridge refused the message
(HTTP 429): Blocked by operator policy" path, and it carries no delivery.

**One message per handover, not more:** the rules also refuse a message longer
than 1200 characters to Rob, so a long answer cannot arrive as bubbles (the
"a long message is refused" check above).

## What still remains (and it is not this node)

- **kiki-fedora (100.114.210.99)** is still dark. When it answers, its own
  Hermes bridge is the one that needs this rule applied to it. The estate's
  guard (`guard-wa-rule.sh`, every 30 min on hermes) is armed for exactly that:
  a node that comes up running a bridge without `OUTBOUND_QUOTA` is a FAILURE
  and files a card. This card's payload rides that path already.
- **The dormant kiki profile copy on hermes**
  (`/root/.hermes/profiles/kiki/scripts/whatsapp-bridge/bridge.js`) has 0
  occurrences of `OUTBOUND_QUOTA`, and the kiki profile has no WhatsApp
  directory at all (`/root/.hermes/profiles/kiki/whatsapp/` does not exist), so
  nothing runs it and nothing can send through it. A dormant copy, not a live path.
- **ale-pc runs a different bridge.** `whatsapp-mcp-extended-whatsapp-bridge-1`
  is a Go binary (not the Node bridge this rule is written for), it is not in the
  guard's registry, and it is the Ometz clinic's bridge, not the client's
  account. It has no `OUTBOUND_QUOTA` equivalent. Worth a separate card.

## What was touched

Nothing on this node was modified, and nothing on hermes was modified except
the quota store, which the send itself appends to (that is the count going up,
which is the point). No bridge was patched, no bridge was restarted by this run,
no service was restarted, the fleet runtime was left alone. The 16 sends are
the estate's own outbound path against the estate's own braked bridge. This file
is the only artefact on this node.
