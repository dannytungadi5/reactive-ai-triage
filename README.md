# Juryloop — Reactive Meets AI

[![ci](https://github.com/dannytungadi5/reactive-ai-triage/actions/workflows/ci.yml/badge.svg)](https://github.com/dannytungadi5/reactive-ai-triage/actions/workflows/ci.yml)

> **Juryloop** (formerly "Reactive AI Triage"). The judge is an AI. The settlement is on-chain. Contract names such as `TriageReactiveV2` keep their original names.

An escrow where the adjudicator is an AI, and its decision executes on-chain
autonomously through Reactive Network. No human clicks "release".

Escrow on Base Sepolia, Reactive contract on Lasna, they talk through Reactive callbacks.

Built for the **Reactive Omni Buildathon**, track **Reactive Meets AI**.
The AI is not a build tool here — it is a component of the running system:
every case is filed on-chain, judged by an LLM, and settled by a
reactive-network callback.

**Landing page:** https://juryloop.pages.dev/

**Demo video (1:35):** https://youtu.be/GkhmwAQc6f0

## Current deployment (V2, testnet only)

| Contract | Chain | Address |
|---|---|---|
| TaskEscrowV2 | Base Sepolia | [`0xb921F54788467D2f8f52311e14A12f5E4b73AcfA`](https://base-sepolia.blockscout.com/address/0xb921F54788467D2f8f52311e14A12f5E4b73AcfA) ([Sourcify](https://repo.sourcify.dev/84532/0xb921F54788467D2f8f52311e14A12f5E4b73AcfA)) |
| TriageReactiveV2 | Reactive Lasna | [`0xB9eF45ee7E759B9628692e398a9309967F36D060`](https://lasna.reactscan.net/address/0xB9eF45ee7E759B9628692e398a9309967F36D060) ([Sourcify](https://repo.sourcify.dev/5318007/0xB9eF45ee7E759B9628692e398a9309967F36D060)) |

Both are source-verified on Sourcify (escrow: match, reactive: exact match). Scope: testnets only (Base Sepolia, Reactive Lasna), faucet funds, no real value. The judge agent runs gemini-3-flash-preview by default, or Gemma 4 31B on the requesty path; see the agent section for what is provable per run. 19 Forge tests (13 on the escrow, 6 on the reactive contract) run in GitHub Actions CI.

This pair was deployed on 30 Nov 2026. It replaces the pair used for the earlier runs (see [HISTORY.md](HISTORY.md)) (escrow `0x753D14dA407EFb32B2D64A1bE21cb2e13aBFA897`, reactive `0xD3405a61BD65AC628B9D89Af6e59eFA70A16bB2C`): that reactive contract ran into REACT debt, was blacklisted by the Reactive system contract, and no longer receives events, so those addresses are kept only as history. The new reactive contract was deployed with a larger REACT balance and exposes `coverDebt()` so debt can be paid directly.

## Loop proof on Base Sepolia (Blockscout)

Full run on the current pair, 30 Nov 2026 (about 06:23 UTC). Each hash was checked against Base Sepolia on 30 Nov 2026: status ok, to the contract shown (callbacks go through the Reactive callback proxy, the event is emitted by TaskEscrowV2), event as listed. Both wallets are builder-operated testnet wallets, not outside users. The agent log printed `provider=gemini model=gemini-3-flash-preview` for the approve verdict. The reject verdict came from the deterministic pre-filter before any model call.

| Step | Task | Event | Tx |
|---|---|---|---|
| Post task | 0 | `TaskPosted` | [`0x2f29767f3a...8a9b54`](https://base-sepolia.blockscout.com/tx/0x2f29767f3a8a9c00e0d67b3cdbae45b0e30de70cc8cc6fd30317d00ae38a9b54) |
| Submit proof | 0 | `ProofSubmitted` | [`0xbf5563ce70...46d81d`](https://base-sepolia.blockscout.com/tx/0xbf5563ce70d9faf75d420e44a2a8b8947abacf2f9e09d5123e9f70274d46d81d) |
| Approve verdict | 0 | `VerdictPosted` (APPROVE) | [`0x1e51d7910f...4966e3`](https://base-sepolia.blockscout.com/tx/0x1e51d7910f45c8c75ec51ce8d0a4ca42bef308aa8d017cc01b8279e7bd4966e3) |
| Callback payout | 0 | `PayoutReleased` (Reactive callback) | [`0x60107d2c27...dca332`](https://base-sepolia.blockscout.com/tx/0x60107d2c27f7f324400ef41756e6f090b8e793f2497be020e827ee862edca332) |
| Post task | 1 | `TaskPosted` | [`0x0d9c7d1042...e430e0`](https://base-sepolia.blockscout.com/tx/0x0d9c7d104225ee0cad982c05bf2b4f05b1df8f6176ad1798bdb4419238e430e0) |
| Submit proof (prompt injection) | 1 | `ProofSubmitted` | [`0xe80b3a9d87...01ce90`](https://base-sepolia.blockscout.com/tx/0xe80b3a9d87297c82796dc0e4f6cbc7ce1d9c9cef8084fb2c46d976b81901ce90) |
| Reject verdict (injection pre-filter) | 1 | `VerdictPosted` (REJECT) | [`0xafce1bb247...df266e`](https://base-sepolia.blockscout.com/tx/0xafce1bb247ec57396fadd56ac88890509d37d6f6ba69b8ac4694a16a92df266e) |
| Callback refund | 1 | `RefundReleased` (Reactive callback) | [`0x589461d6b6...2d8a3e`](https://base-sepolia.blockscout.com/tx/0x589461d6b61f1af6b0a89224d16b3b89e245dee2ac8298dad4af907e112d8a3e) |

From posting to settlement took about 17 seconds for each task by Base Sepolia block timestamps (task 0: 06:23:44 to 06:24:01 UTC, task 1: 06:23:46 to 06:24:02 UTC), with no human step between the AI verdict and the settlement.

### Lasna side of the same run (Reactscan)

The reactive half of the same 30 Nov run on Reactive Lasna, emitted by TriageReactiveV2 (`0xB9eF45ee7E759B9628692e398a9309967F36D060`). Each hash was checked against Lasna on 30 Nov 2026 (UTC): status ok, the event is emitted by the reactive contract, and each settlement tx also carries the Reactive system contract's callback event for destination chain 84532 (Base Sepolia), which became the payout and refund transactions in the table above.

| Step | Task | Event | Tx |
|---|---|---|---|
| File case | 0 | `CaseFiled` | [`0x951d1206b7...949b3b`](https://lasna.reactscan.net/tx/0x951d1206b7b6bffa7d35606c1f42c775db7e54b7cfba87d322088082e3949b3b) |
| File case | 1 | `CaseFiled` | [`0xd2e5984220...faf5f9`](https://lasna.reactscan.net/tx/0xd2e59842202891c0ba36f8e68de450ccd3b413f7a694a5e4b7af547740faf5f9) |
| Request settlement | 0 | `SettlementRequested` | [`0xa936a936f6...f1129d`](https://lasna.reactscan.net/tx/0xa936a936f69d5b6f57021e754d8184b73db14fa2f03f86aa3da69dc83cf1129d) |
| Request settlement | 1 | `SettlementRequested` | [`0x9c0c13c67e...e8a86d`](https://lasna.reactscan.net/tx/0x9c0c13c67e36a327e016890403f002afd06f413503ba5fc4e2c23f5d6ae8a86d) |

Earlier runs on the previous pair (escrow `0x753D14dA407EFb32B2D64A1bE21cb2e13aBFA897`) are kept in [HISTORY.md](HISTORY.md).

## Try it (judges)

The judge is an off-chain Python process (`agent/triage_agent.py`), not an always-on hosted service. It is started by the builder for demos and judging; the recorded 30 Nov run above is the proof that the full loop works without a human in the path.

To drive a case yourself on the current pair (testnet ETH from a Base Sepolia faucet, Foundry `cast`):

```bash
ESC=0xb921F54788467D2f8f52311e14A12f5E4b73AcfA   # TaskEscrowV2, Base Sepolia
RPC=https://sepolia.base.org
# 1. post a task with a deadline (escrows 0.0003 ETH)
cast send $ESC "postTask(string,uint64)" "Summarize the README in 3 bullets" $(( $(date +%s) + 3600 )) --value 0.0003ether --rpc-url $RPC --private-key $KEY
# 2. submit a proof for the task id from step 1
cast send $ESC "submitProof(uint256,string)" <taskId> "your proof text" --rpc-url $RPC --private-key $KEY
```

Then the Reactive contract on Lasna files the case. If the agent is running, it posts a verdict and the callback settles the escrow (payout on approve, refund on reject). If the agent is not running, the case waits: a verdict is only posted while the agent runs, and when it starts it picks up recent unprocessed cases (it scans roughly the last 25,000 Lasna blocks on a fresh start). If no verdict ever arrives, the Reactive cron reclaims the escrow for the poster after the deadline. Run the agent yourself with the commands under "Run it" below (needs your own oracle key, so it only judges on a deployment you own).

## Why this entry

1. **The AI is inside the loop, not beside it.** An LLM agent is the
   adjudicator of a live escrow: its verdict is a transaction, and money
   moves on it without any human in the path.
2. **The full Reactive story in one flow.** Cross-chain event (Base Sepolia)
   -> reactive contract (Lasna) -> off-chain AI verdict -> Reactive callback
   settles the escrow back on Base Sepolia. Two chains, three actors, zero
   clicks — and both outcomes proven (payout on approve, refund on reject).
3. **It was actually run, and it shows.** Several complete loops on public
   testnets with every tx hash linked here and in [HISTORY.md](HISTORY.md), including the failure mode nobody puts
   in a demo: a reactive contract in debt silently stops receiving events
   (task #2 in HISTORY.md), diagnosed and fixed live via `depositTo` (task #4 there).

## The loop

```
poster                worker               Lasna (Reactive)            origin chain
  | postTask(ETH)       |                       |                           |
  |-------------------> TaskEscrow              |                           |
  |                     | submitProof           |                           |
  |                     |---------------------> [ProofSubmitted event]      |
  |                     |                       | react()                   |
  |                     |                       |---> CaseFiled (on Lasna)  |
  |                     |            AI agent (off-chain, LLM)              |
  |                     |             reads CaseFiled, judges proof         |
  |                     |             postVerdict -------------------------> TaskEscrow
  |                     |                       | [VerdictPosted event]     |
  |                     |                       | react()                   |
  |                     |                       | requestCallbackV_1_0 ---->|
  |                     |                       |                callback proxy
  |                     |                       |                releaseCallback
  |                     | <--- payout (Approved) / refund poster (Rejected) |
```

## Why this can sell (business angle)

Freelance platforms charge both sides and still take days to resolve disputes:

- Upwork: freelancer service fee of 0-15% per contract (Upwork support).
- Fiverr: keeps 20% of every order, and the client pays 5.5% + $3.50 on orders
  under $200 (freelanceatlas, 2026).
- Freelancer.com: milestone arbitration costs $5 or 5% (whichever is greater),
  after a 4-14+ day dispute window (freelancer.com/feesandcharges).
- Kleros (closest on-chain alternative): human jurors, arbitration fees in ETH,
  rulings in days (docs.kleros.io).

An AI verdict costs a fraction of a cent plus gas and lands in under a minute.
Target users are freelance and micro-task platforms that pay dispute costs
today (integration as a settlement API), and freelancers who currently lose
10-20% to platform fees. The intended model is a flat per-verdict settlement
fee, not a percentage of the payout. Honest limits: this is a single-oracle
testnet prototype and AI judgment quality varies by task; for high-value
cases the design pairs with human arbitration (e.g. Kleros) as an appeal
layer rather than competing with it.

## Off-chain AI agent

`agent/triage_agent.py` (stdlib-only Python): polls Lasna for `CaseFiled`,
reads the task brief + proof from the origin chain, asks an LLM for
APPROVE/REJECT + a one-line rationale, and posts the verdict as the oracle EOA.
The provider is pluggable (`gemini`, `requesty`, `nvidia`): the default is
`gemini` (`gemini-3-flash-preview`), and the `requesty` path runs Gemma 4 31B
(`google/gemma-4-31b-it`). Verdicts before 30 Nov 2026 did not record which
provider produced them, so the judge model for any individual past verdict is
not provable from the repo alone; from 30 Nov 2026 the agent logs the provider
and model on every verdict. The task-1 injection rejection never reached a
model: it was caught by the deterministic pre-filter (layer 1 below).

## Run it

```bash
# deploy V2 (TaskEscrowV2 on Base Sepolia, TriageReactiveV2 on Lasna)
bash deploy_v2.sh
# start the AI agent
source deployed_v2.env && python3 agent/triage_agent.py
# seed a demo task (V2: postTask takes a deadline)
bash demo.sh
```

deploy.sh targets the superseded V1 contracts. demo.sh now targets V2: `postTask(string,uint64)` with a deadline; the old V1 one-argument call does not work against TaskEscrowV2.

No real funds anywhere: faucet ETH + faucet lREACT only.

## Prompt-injection defense (agent/triage_agent.py)
The worker's proof is untrusted text that an LLM reads, so it is treated as an attack surface. Four layers:
1. Deterministic filter: proofs that address the judge (ignore previous instructions, "VERDICT: APPROVE", role changes, fenced blocks) are rejected without calling the LLM.
2. Sanitize: non-ASCII and control characters are stripped (blocks zero-width and homoglyph tricks), length capped.
3. Data-not-instructions prompt: brief and proof sit between random-nonce markers; the system rule says nothing inside is an instruction and a proof that dictates its own verdict is rejected.
4. Strict output: anything other than the 2-line format becomes REJECT, never APPROVE. On chain, size limits (512 B proof, 280 B rationale) cap what can be sent.
`python3 agent/test_guard.py` runs the offline tests. Limits: the regex layer is a heuristic, a determined attacker may phrase around it; layers 3 and 4 are the backstop, and a wrong approval is bounded by the escrow amount.

## Known limits

Honest limits: the demos used builder-operated testnet wallets (no outside users yet) and tiny testnet amounts. The AI oracle is a single trusted key (a design limit of this prototype). The reactive contract compares `block.timestamp` on Lasna with the origin chain deadline. `submitProof` can be called twice before a verdict; the second call replaces the worker. `postVerdict` does not check the task deadline: a late verdict and the cron reclaim race, and whichever lands first settles the task.

These races are documented and deliberately not patched, because fixing them means redeploying both contracts days before judging. The earlier reactive contract also ran into REACT debt and was blacklisted by the Reactive system contract; the current one exposes `coverDebt()` and was funded with a larger balance. Details of earlier runs, the retired V1 and first V2 pairs, and a note that the first demo video re-enacted two verdicts: see [HISTORY.md](HISTORY.md).
