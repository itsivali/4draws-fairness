# 4draws fairness

[4draws](https://4draws.co.ke) is an M-Pesa raffle for Kenya: KES 50 tickets, each in a daily, weekly, monthly and
quarterly draw. This repository is the public half of its fairness story: the **protocol** every draw follows
([PROTOCOL.md](PROTOCOL.md)) and a **verifier** that checks real draws against it, using only what the platform
publishes. The verifier shares no code with the platform; it re-implements the protocol from the document, which is
the point.

A draw is either **digital** (the winners come from a sealed company seed and a public drand beacon) or **physical**
(a presenter draws printed slips, one per entry, from a drum, and two officials record each). The certificate says
which; the verifier checks either.

## Install

```sh
go install github.com/itsivali/4draws-fairness/cmd/verifier@latest
```

or clone and `go run ./cmd/verifier …`.

## Check a draw

Every approved draw publishes a certificate and its hash:

```sh
curl -s https://api.4draws.co.ke/v1/draws/<id> | python3 -m json.tool       # selection_method, certificate_hash, results
curl -s https://api.4draws.co.ke/v1/draws/<id>/certificate -o cert.json    # the exact bytes that were hashed
verifier draw -certificate cert.json -hash <certificate_hash>
```

**Digital draw:** the verifier checks that the certificate hashes to the published hash; that the randomness is a
genuine [drand quicknet](https://drand.love) beacon (a BLS signature verified against the chain's pinned public key);
that the revealed seed matches the commitment made when the draw closed, before the beacon existed; that the prize
fund, the company share and every prize follow from the pool base and the rule; and that every winner is exactly the
algorithm's pick, in rank order. You can fetch the beacon yourself:
`https://api.drand.sh/52db9ba70e0cc0f6eaf7803dd07447a1f5477735fd3f661792ba94600c84e971/public/<round>`.

**Physical draw:** the verifier checks that the records agree: the certificate hash, the slip and official counts,
the two-official rules (batch approval, drum preparation, authorisation, every confirmation), the money, and that no
entry was drawn twice. Given the manifest (`-manifest manifest.txt`, an official or regulator download) it also checks
the manifest's hash and that every number drawn is an entry and no player won twice; given the slip PDF (`-pdf`), its
hash. **It cannot prove how the paper was handled**: that rests on the witnessed procedure, the camera and the
regulator.

**Physical draw drawn digitally instead (fallback):** when a physical draw's ceremony cannot go ahead, two officials
can, before anything is drawn, have it drawn from the seed it sealed at its freeze and a drand round 24 hours later
(PROTOCOL.md 3.6). Its certificate has a `fallback` record. The verifier checks it like a digital draw, by position
over the manifest's entries. With `-manifest` it also checks the manifest's hash and that each prize names the entry at
its position.

Certificates name winning **entries** and ticket numbers, never players. Without the full entry list (digital) or the
manifest (physical), which are not public, the verifier cannot confirm that no player won twice; it says so.

## What is where

- `PROTOCOL.md`: the specification, in full.
- `cmd/verifier`: the tool, with the golden certificate and entry list (`testdata/`) the platform's own tests use.

Licensed under the MIT License. The platform itself is not open source.
