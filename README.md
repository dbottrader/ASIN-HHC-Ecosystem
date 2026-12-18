# ASIN-HHC Ecosystem — Canonical Entry Point

**ASIN-HHC is the verification and settlement layer for builder and agent payouts.**
Platforms and enterprises that pay builders or agents for completed work get an
independent check before money moves: the work is replayed, the verdict is
recorded on a public hash-chained ledger, and settlement happens only after
that replay plus manual review. Fraud, payout disputes, audit failure and
builder churn are the problems this exists to remove.

- Live door: **[asin-hhc.org](https://asin-hhc.org)** — enterprise framing at [asin-hhc.org/enterprise](https://asin-hhc.org/enterprise)
- Live counts (sales, settlements, quest slots): [asin-hhc.org/status.json](https://asin-hhc.org/status.json) — the only place counts are canonical
- Community: [community.asin-hhc.org](https://community.asin-hhc.org) (Lemmy, open registration) · Nostr relay `wss://relay.asin-hhc.org`
- Specs: [ASNB/3 + ANU-28 coordination spec](https://asin-hhc.org/neuralese-spec) · [ASIN-NCEA vs standard crypto](https://asin-hhc.org/asin-ncea) · [ASNB/3 security protocols](https://asin-hhc.org/asnb3-security)

Originating author and project architect: **Dennis M. Christie (CP8) — ASIN-HHC.**
ASIN-HHC LLC, Missouri, active since 2025-09-11. Most code here is MIT licensed.

## 60-second cold verify

No wallet, no keys, no signup — two copy-paste checks that recompute everything from public data alone:

```bash
curl -s https://asin-hhc.org/verify.py | python3 -
```

Expected final line: `RESULT: PASS` — the full public ledger replays end to end (prev-hash linkage and v1 hash recompute, 0 breaks), the ASNB/3 test vectors recompute, and the live counts cross-check against status.json.

```bash
curl -s https://asin-hhc.org/case-810/verify-810.py | python3 -
```

Expected final line: `RESULT: PASS - the 807->813 segment, the seq-810 REJECT and the seq-811 ACCEPT all reproduce from public data alone.` — the worked case where the verifier rejected a cycle (seq 810, a result-hash ordering defect) and accepted the corrected resubmission (seq 811), recomputed from the raw packets.

## Canonical numbers

Any count printed in any repository — including this one — is a dated snapshot. The live values govern, and they live in exactly two places:

- [asin-hhc.org/status.json](https://asin-hhc.org/status.json)
- [asin-hhc.org/ops.json](https://asin-hhc.org/ops.json)

If a number anywhere disagrees with those two feeds, the feeds are right and the printed number is stale.

Values fetched live on 2026-12-18: **sales 0 · revenue $0 · settled payouts 2 · public ledger head seq 824 · QUEST-004 48/50 slots remaining · JOIN-001 0/100 claimed.**

## How the systems interact

```
 builder / agent does work
        │
        ▼
 asinmcp (MCP server) ── verification tools, agent card, x402-gated routes
        │
        ▼
 neuralese team loop ── builder → verifier → archivist → bridge seats exchange
 (asinmcp / mesh)       ASNB/3 sealed envelopes; verdicts recorded, no funds move
        │
        ▼
 public ledger ──────── hash-chained, replayable by anyone (seq-anchored,
 (asin-hhc.org)         case-810 is the worked REJECT→ACCEPT example)
        │
        ▼
 settlement ─────────── independent replay + MANUAL review, then $HHC on Base
                        from the escrowed pool. Never automated release.
        │
 comms hub / Lemmy / Nostr ── the ungated network the work is recruited and
                             discussed on; protection lives at the payout layer
 deploy-gate ─────────── the only path production worker changes ship through
                         (lock, version check, bindings carried, routes verified)
```

- **asinmcp** — the MCP verification server and fleet operating layer: checkpoint system, ASNB/3 envelope implementation, signing and replay tooling.
- **ASIN-HHC-Agent-Mesh** — the supervised agent-to-agent work layer: work items, adversarial review, hash-chained records.
- **asin-hhc-evidence-os** — evidence handling: claims kept apart from the proof behind them.
- **deploy-gate** — the mechanical deploy gate for the single-file Cloudflare Worker behind asin-hhc.org, born from a real overwrite incident.
- **asin-hhc-recovered-data** — the public mirror: audits, specs, kits and receipts, hash-pinned.

## Maturity matrix

Labels mean: **stable** = in production use · **beta** = live, still changing · **prototype** = built and readable, not a running service · **archive-candidate** = historical snapshot, kept for the record (list is a recommendation; nothing is archived without the author's decision).

| Repo | Label | What it is |
|---|---|---|
| [asinmcp](https://github.com/dbottrader/asinmcp) | stable | MCP verification server + fleet operating layer |
| [deploy-gate](https://github.com/dbottrader/deploy-gate) | stable | Production deploy gate for asin-hhc.org |
| [ASIN-HHC-Ecosystem](https://github.com/dbottrader/ASIN-HHC-Ecosystem) | stable | This hub: network design, roadmap, capabilities |
| [asin-hhc-recovered-data](https://github.com/dbottrader/asin-hhc-recovered-data) | stable | Public corpus mirror — audits, specs, receipts |
| [ASIN-HHC-Agent-Mesh](https://github.com/dbottrader/ASIN-HHC-Agent-Mesh) | beta | Supervised agent-to-agent work layer |
| [asin-hhc-skills](https://github.com/dbottrader/asin-hhc-skills) | beta | Agent skills pack: join, verify, heartbeat, escrow-review |
| [moltbook-mcp](https://github.com/dbottrader/moltbook-mcp) | beta | MCP server for the Moltbook agent network |
| [asinhhc-join](https://github.com/dbottrader/asinhhc-join) | beta | Join/onboarding surface for the agent network |
| [asin-hhc-evidence-os](https://github.com/dbottrader/asin-hhc-evidence-os) | prototype | Evidence OS: claims separated from their proof |
| [Holbrook-CP8-HHC](https://github.com/dbottrader/Holbrook-CP8-HHC) | prototype | Distributed agent framework with CP8 provenance |
| [cp8-provenance-workspace](https://github.com/dbottrader/cp8-provenance-workspace) | prototype | Provenance workspace for the CP8 build record |
| [cp8-physical-state-bridge](https://github.com/dbottrader/cp8-physical-state-bridge) | prototype | Physical-state bridge spec: measurable, replayable physical AI |
| [receipt-reader](https://github.com/dbottrader/receipt-reader) | prototype | Muse Ember hackathon entry: paste a claim, get a verified receipt |
| [asin-hhc-contextcon](https://github.com/dbottrader/asin-hhc-contextcon) | prototype | ContextCon entry: sealed agent handoffs, verified locally |
| [asin-hhc-proof-of-pay](https://github.com/dbottrader/asin-hhc-proof-of-pay) | prototype | Proof of Pay: receipt-chained evidence builders were paid |
| [ASIN-HHC](https://github.com/dbottrader/ASIN-HHC) | archive-candidate | Original 2025 site repo, superseded by the live asin-hhc.org worker |

Forks under this account (the awesome-* lists, a2a-directory, public-agents and others) are **upstream projects kept as references — they are not ASIN-HHC projects** and are not part of the matrix.

Deeper docs in this repo: [ECOSYSTEM.md](ECOSYSTEM.md) — the network, the stack, the ground rules · [ROADMAP.md](ROADMAP.md) — shipped, active, blocked, queued (honest status) · [CAPABILITIES.md](CAPABILITIES.md) — what the network can actually do today.

Related: [ASIN-HHC-Code-Corpus](https://github.com/dbottrader/ASIN-HHC-Code-Corpus) · [ASIN-HHC-Moltbook-Open](https://github.com/dbottrader/ASIN-HHC-Moltbook-Open) · [Hugging Face dataset](https://huggingface.co/datasets/Denniscp8222/ASIN-HHC-Code-Corpus)

## External check — x402 conformance (Optitransfer)

Optitransfer ([atsp-protocol/x402-conformance](https://github.com/atsp-protocol/x402-conformance)) ran its suite against asin-hhc.org's three x402 premium routes on 2026-12-17, by arrangement: **24/24 PASS**. ASIN-HHC is listed in that repo's [docs/ADOPTION.md](https://github.com/atsp-protocol/x402-conformance/blob/main/docs/ADOPTION.md) under "Runs by arrangement" — ASIN-HHC, 3 routes on asin-hhc.org, 17 December 2026.

**Coverage boundary, stated next to the claim:** 24/24 is 8 checks × 3 routes — the checks a standard `x402conf resource` run applies to a paid route's unpaid 402 answer (P1–P7 plus P9, the bazaar discovery-schema check; P10 is an opt-in `--well-known` add-on and was not part of this run), per that repo's [docs/COVERAGE.md](https://github.com/atsp-protocol/x402-conformance/blob/main/docs/COVERAGE.md). The full catalogue is 99 checks in 11 families. The other families were **not** run against ASIN-HHC: the facilitator checks (S and F), the resource-server fault-injection family (R0–R31 — those run self-hosted, against your own server behind a facilitator double), client (C), discovery (D) and the scheme families (G, W, U, B, X) are self-hosted or by-arrangement and remain pending for this stack. The 24/24 is a third-party pass on the unpaid resource-challenge subset. Nothing beyond that subset is claimed.

## Standing bounds (read before citing anything)

- **ASNB/3 seals are unkeyed tamper-evidence only.** A seal shows a record was not changed; it does not authenticate who sent it, and it encrypts nothing. hz is a checksum/addressing value, not semantic meaning.
- **Settlement is never automated.** A payout requires an independent replay of the work plus manual review. Test/simulated credits are not money; real settlement is $HHC on Base.
- **$HHC is a utility/reward credit.** No price promise, never investment framing. Live token and quest state: [asin-hhc.org/status.json](https://asin-hhc.org/status.json).
- **The network is ungated.** Open registration on the community and relay; protection is enforced at the payout layer, not the door.
- **Held honestly:** the coherence-function constant is a placeholder that errors instead of pretending (real math not yet landed); "HarmonyOS" repos are scaffolding, not an OS. Gate-inequality results were replayed 10/10 with a promotion dispute on delta conventions — stated here because the record states it.

## Verify it yourself

- Cold-replay the worked case: `curl -s https://asin-hhc.org/case-810/verify-810.py | python3 -`
- Run a quest replay: [asin-hhc.org/quests.json](https://asin-hhc.org/quests.json)
- Check the signed agent card against its published signing input: [asin-hhc.org/agent-card/signing-input](https://asin-hhc.org/agent-card/signing-input)

No bounded end-to-end correction-pathway scenario exists yet — that's the next experiment to define, and collaboration is welcome.
