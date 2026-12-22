# ERC profiles

Optional profiles for draft ERCs, with test cases anyone can run. A profile adds rules on top of an ERC and
changes nothing in it. Drafts for discussion: not part of the ERC unless its authors take them in.

| Profile | For | What it answers |
|---|---|---|
| [Refusal entries](erc-8547/refusals/) | [ERC-8547](https://ethereum-magicians.org/t/erc-8547-post-quantum-agent-attestations/30655) (draft) | Was a transfer the agent says it refused observed on chain? |

[![Checks](https://github.com/nirium-protocol/erc-profiles/actions/workflows/checks.yml/badge.svg)](https://github.com/nirium-protocol/erc-profiles/actions/workflows/checks.yml)

Status of the refusal profile, as of 2026-12-22: the ERC's author merged it into his branch
([alextitonis/ERCs#1](https://github.com/alextitonis/ERCs/pull/1)) and the draft now names it as an optional profile.
The core of the ERC does not depend on it. The ERC itself is still a draft under review
([ethereum/ERCs#2319](https://github.com/ethereum/ERCs/pull/2319)) and has not been merged.

## Refusal entries in one example

An agent writes in its signed log: "I refused to pay 100 USDC to this address." Anyone can then read the chain for
that day and the wallets the agent signed for, and report one of these:

| Outcome | Meaning |
|---|---|
| `not_observed` | The evidence is complete and no matching transfer is there |
| `observed` | A matching transfer is there |
| `unknown` | The evidence does not allow an answer, and the report says why |

An entry that does not follow the format is reported as `malformed`. A part payment, or a transfer to someone the
log does not mention, is listed next to the outcome as `related` and never changes it. `not_observed` is not proof
that the agent did not pay by other means: see section 5 of the [profile](erc-8547/refusals/README.md).

## Try it

```
git clone https://github.com/nirium-protocol/erc-profiles
cd erc-profiles/erc-8547/refusals
node check.mjs      # Node 24 or later, no dependencies
python check.py     # signature check needs cryptography 48 or later, otherwise reported as skipped
```

To read a chain yourself, pass a node address and an attestation:

```
node read.mjs https://base-sepolia.gateway.tenderly.co example-attestation.json
```

Reading the chain's own coin needs a node that keeps past state. Many free nodes drop it after a while, and then
the answer is `unknown`, never `not_observed`. The reader also uses only finalized blocks, so a day can be read in
full some time after it ends. The node above is one example that answered past queries on
2026-12-21 and 2026-12-22.

## What is in the folder

| File | What it is |
|---|---|
| [README.md](erc-8547/refusals/README.md) | The profile: entry format, evidence, outcome, report, limits |
| [refusal-vectors.json](erc-8547/refusals/refusal-vectors.json) | Synthetic test cases |
| [check.mjs](erc-8547/refusals/check.mjs), [check.py](erc-8547/refusals/check.py) | Two implementations of the rules, by the same author |
| [read.mjs](erc-8547/refusals/read.mjs) | Reads transfers from a node and produces the report |
| `example-attestation.json`, `example-report.jsonl` | A real run on Base Sepolia |
| [runs/](erc-8547/refusals/runs/) | The same exercise on other test networks and with a token that takes a fee |

## What has been tried

Base Sepolia, Arbitrum Sepolia and Avalanche Fuji (token and native coin), plus a test token on Base Sepolia that
keeps 2% of each transfer, all with test wallets and the public test key. Each was read twice: on 2026-12-21 while
the day was still open, and on 2026-12-22 about 02:15 UTC after it ended, using finalized blocks only. The payments
that were sent are `observed`. The ones that were not sent were `unknown` on the first read and are `not_observed` on
the second.

The reader was also run read-only on the Ethereum, Base, Arbitrum, Avalanche and Polygon mainnets on 2026-12-21,
where it found one existing USDC and one native coin transfer of third parties on each.

Both implementations of the rules pass their cases: 31 in Node and 35 in Python (34 without the signature check,
which is skipped unless `cryptography` 48 or later is installed). They were run again on 2026-12-22 on the author's branch
after the merge (`303b7d1`): 31 in Node, and 34 in Python with the signature check skipped. Nothing here has sent
funds on a mainnet or been audited.

## Licence and contact

Everything here is [CC0](LICENSE). Maintained by [Nirium](https://github.com/nirium-protocol). Comments and other
implementations are welcome: open an issue here or reply in the ERC thread. See [CONTRIBUTING](CONTRIBUTING.md) and
[SECURITY](SECURITY.md).
