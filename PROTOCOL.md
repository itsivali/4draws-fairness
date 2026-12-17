# The 4draws draw protocol

This is what every 4draws draw follows, stated so that anyone can check a draw without trusting the platform's code.
The verifier in this repository implements it from this document alone. Earlier versions of this protocol described
a spinning wheel and per-player periods; the wheel is gone (December 2026) and those draws are no longer run.

## 1. Tickets and entries

A ticket costs a fixed price and is one entry in four draws: the day, the week (Monday to Sunday), the calendar month
and the calendar quarter in which it was bought, Nairobi time. Each ticket has a permanent **ticket number**
(`XXXX-XXXX-XXXX`) and, in each draw it is in, a **draw-entry number**. A refunded ticket leaves its draws.

Each draw has a **selection method**, fixed when the draw opens and never changed:

- **digital** (`drand`): the winners come from a sealed company seed and a public randomness beacon (section 2);
- **physical**: a presenter draws printed slips, one per entry, from a drum, and two officials record each (section 3).

The jackpot figures are fixed when a draw closes: its **pool base** (the jackpot as it stands, less what was added
after the cut-off), the **prize fund** = `floor(pool_base × payout_bps / 10000)` and the **company share** =
`floor(pool_base × company_bps / 10000)`; what neither takes stays in the jackpot. The prize fund is split by the
rule's **weights** (for example 75/50/25): each part `floor(fund × w / Σw)`, then the shillings left over one each to
the parts with the largest remainders (ties to the better rank); ranks worth nothing are dropped. **One prize per
player per draw**: a player who already holds a prize in a draw cannot win another in it.

Two different officials approve every draw's result before it stands. Certificates name winning **entries** and
ticket numbers, never players.

## 2. Digital draws

### 2.1 Close

When the period ends the draw is closed: its paid tickets are numbered `1 … N` in purchase order and the **entry list
hash** is published, the SHA-256 of the lines `entry_no|ticket_number|ticket_id|user_id`, each followed by `\n`, in
entry order. A **draw seed** (32 random bytes) is generated and only its commitment, `SHA-256(seed)`, is published.
The **beacon round** is fixed: the drand quicknet round published at 09:00 Nairobi time the next morning. Two
officials sign the closed draw before that round; a draw not signed in time is voided and re-run.

### 2.2 The beacon

The randomness comes from [drand](https://drand.love)'s quicknet chain (chain hash
`52db9ba70e0cc0f6eaf7803dd07447a1f5477735fd3f661792ba94600c84e971`). For round *r* the signature is a BLS signature
on BLS12-381 G1 of `SHA-256(r as 8 big-endian bytes)`, checked against the chain's public key on G2, which the
verifier pins and never takes from the certificate; the randomness is `SHA-256(signature)`.

### 2.3 The picks

```
key = SHA-256(randomness bytes || draw seed bytes || entry list hash bytes || draw id as ASCII)

pick i (from 0) over N entries:
  for round = 0, 1, 2, …:
    mac = HMAC-SHA256(key, "pick:" + i + ":" + round)                       # decimal numbers, ASCII
    for each of the 4 big-endian 64-bit words w of mac, in order:
      if w < 2^64 − (2^64 mod N):  the pick is entry (w mod N) + 1          # done
```

Rank 1 goes to pick 0's entry, each following rank to the next pick whose entry belongs to a player who has not won
in this draw; picks on a player who already won are skipped.

### 2.4 The certificate

A JSON document: the draw, its entries count and entry list hash, the seed commitment and the revealed seed, the
beacon and chain hash, the pool rule (version, payout and company basis points, weights), the pool base, prize fund
and company share, and the prizes (rank, weight, amount, winning entry number and ticket number). Its SHA-256 is the
draw's `certificate_hash`. `verifier draw` checks the hash, the beacon, the seed, the money and that each winner is
the algorithm's pick; with the entry list (`-entries`, given to the regulator) also that no player won twice.

## 3. Physical draws

### 3.1 The manifest

Each ticket in a physical draw takes its draw-entry number when it is paid for, from a counter for its period: never
reused, never renumbered (a refunded ticket leaves a gap). When the period ends the draw is closed and its
**manifest** is fixed, in format `pm1`:

```
pm1|<draw id>|<draw type>|<period start>|<period end>|<reference>|width=<w>|count=<n>
<entry number, zero-padded to w>|<participation id>|<ticket number>|<ticket id>|<player id>|<paid at, UTC, µs>|eligible
…one line per entry, in increasing entry-number order, each line ending in "\n"
```

`w` is 6, or the digits of the largest entry number if wider (never truncated). The **manifest hash** is the SHA-256
of those bytes. The manifest names players' ids, so it is given to the regulator and auditors, never published.

### 3.2 The slips

The slip PDF has one slip per manifest entry, carrying `ENTRY NUMBER`, the number and the draw reference, and nothing
about the player or the ticket. The same batch always gives the same bytes; its SHA-256 is recorded when it is
generated and checked at every download. The paper is printed once, counted by two officials against the manifest
(every slip once, none missing, damaged or extra), approved by an official who did not count it, folded alike and
placed in the drum; the preparation is witnessed by a second official. A batch with a problem is revoked by two
officials and its paper destroyed before two witnesses; a new batch is printed.

### 3.3 The selections

Two officials authorise the draw. Then, for each prize in turn, the presenter draws one slip and reads its number.
One official records it; the platform checks it is an entry of the manifest not drawn before; a **different**
official re-enters the number from the slip to confirm it. If the slip belongs to a player who already holds a prize
in this draw, it is **set aside** (also confirmed by two officials) and another slip is drawn for the same prize. A
mistyped record is rejected by the second official and kept as rejected. Anything else (an illegible, damaged,
duplicated or tampered slip) holds the draw until a second official resolves it under the published draw rules; a
cancelled draw is voided and re-run under a new manifest with the same entry numbers.

### 3.4 The certificate

Written when every prize is confirmed (`certificate_version: physical/v1`, `selection_method: physical_presenter`):
the draw and its reference; the manifest (format, count, first and last numbers, width, hash); the print batch
(reference, PDF hash, slips, slips counted, who counted, who approved); the session (location, drum, slips in the
drum, who prepared, who witnessed); the officials' authorisations; the pool rule and figures; every selection in the
order drawn (entry number, outcome `winner` or `set_aside`, status, rank, who recorded, who confirmed, the reason of a
rejection); the prizes (rank, amount, entry number, ticket number); the exceptions (kind and resolution). It is
published once two officials approve the draw; its SHA-256 is the draw's `certificate_hash`.

### 3.5 What the verifier checks, and what it cannot

`verifier draw` recognises a physical certificate and checks that the records agree: the certificate hash; the
manifest (`-manifest`, the official download: its hash, header, count and range); the slip PDF (`-pdf`: its hash);
that the batch, the count and the drum all hold the manifest's number of slips; that the batch was approved and the
drum witnessed by a second official and the draw authorised by two; that the prize fund and company share follow
from the pool base, and each prize from the weights; that every selection is confirmed by a second official, no
entry is drawn twice and each prize is held once; and, with the manifest, that every number drawn is an entry, no
player won twice and every set-aside slip belonged to a player already holding a prize.

**It cannot prove how the paper was printed, counted, folded, mixed or drawn.** That rests on the witnessed
procedure: the camera, the sealed evidence, the officials and the regulator's inspection.

### 3.6 The digital fallback

A physical draw also seals a draw seed at its freeze. It publishes the seed's commitment and fixes a quicknet round
24 hours later, exactly as a digital draw does (2.1). Nobody uses or knows either unless the ceremony cannot go ahead.
In that case, before the draw is authorised (so before any slip is drawn) and before that round, two different
officials can each record a reason and have the draw **fall back**. The decision is permanent.

A fallen-back draw is then drawn as in 2.3, with three differences:

- Its entries are the frozen manifest's entries, in entry-number order. Its `entry_list_hash` is the manifest's
  SHA-256 (3.1). Pick *i* gives a **position** `1 … N` in that order, not an entry number: a manifest's numbers have
  gaps (refunded tickets, numbers skipped so one ticket's four numbers differ).
- Each certified prize carries its `position` and the `entry_no` at that position: the raffle number on the ticket and
  the slip.
- The certificate has a `fallback` record (when, why, the manifest format) and names the fallback algorithm.

`verifier draw` recognises the `fallback` record. It checks the beacon, the seed and the picks by position. Given the
manifest (`-manifest`) it also checks the manifest's hash against `entry_list_hash`, and that each prize names the
entry at its position. The raffle numbers players hold never change when a draw falls back.

## 4. Reporting a problem

If the verifier reports `MISMATCH` for a published draw, keep the files and the output and write to
support@4draws.co.ke with the draw id; the regulator can also be told directly.
