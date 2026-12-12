# Orbits

Interchangeable governance modules for an unmodified
[Sputnik DAO](https://github.com/near-daos/sputnik-dao-contract) on NEAR.

A Sputnik DAO keeps its treasury and executes proposals. With Orbits, its
only member is an **orbit**: a contract that runs one governance model.
Members propose and vote in the orbit under its rules, and when a proposal
passes, the orbit's single vote executes it on the DAO. To change how the
DAO is governed, one proposal hands the DAO to a new orbit. The treasury
never moves, and stakes carry over.

Orbits powers [Protean on NEAR](https://github.com/replico-labs/protean-near),
which runs DAOs from Telegram and Discord groups. The contracts don't
depend on the bot: anyone can use them from any client.

> Status: live on NEAR testnet. Published code hashes are in
> [`deployments/testnet.json`](deployments/testnet.json).

## How it fits together

```
 Members
   │ stake                           │ propose, vote
   ▼                                 ▼
 ┌───────────┐   reads stake   ┌──────────────┐  its only member  ┌────────────┐
 │  Staking  │◀────────────────│    Orbit     │──────────────────▶│    Core    │
 │ (per DAO) │   by snapshot   │ (governance  │   adds + approves │ (Sputnik,  │
 └───────────┘                 │   module)    │   what passed     │  treasury) │
       ▲                       └──────────────┘                   └────────────┘
 ┌───────────┐                        ┊ optional
 │   Token   │                 ┌──────────────┐
 └───────────┘                 │    Guard     │  signers confirm what passed
                               └──────────────┘  before it reaches the core
```

| Piece | What it is |
| --- | --- |
| **Core** | An unmodified Sputnik DAO. It holds the treasury and executes proposals. Its one governance member is the orbit, so nothing reaches the treasury except what governance passed. |
| **Orbit** | The governance module: one contract per model, ten in all, all built from one engine. |
| **Staking** | One per DAO, owned by the core. Stake is voting weight. Every orbit reads it by snapshot, so stakes survive a model switch. |
| **Token** | The DAO's NEP-141 token. It has an initial supply and an optional cap on everything ever minted. Only the DAO can mint. |
| **Guard** (optional) | Signers between the orbit and the core. What passes runs only once enough of them confirm it. They can confirm or reject, but never start anything. |
| **Migrator** (after a token change) | Swaps the old token for the new one at a fixed ratio. |

## The governance models

| Module | Crate | How it decides |
| --- | --- | --- |
| Board | `orbit-board` | Named members propose and vote, one seat one vote |
| Token-weighted | `orbit-token-weighted` | One staked token, one vote; quorum, approval threshold, timelock |
| Quadratic | `orbit-quadratic` | Voting weight is the square root of stake |
| Liquid | `orbit-liquid` | Vote directly, or delegate; delegated weight follows the chain to whoever voted |
| Optimistic | `orbit-optimistic` | Passes after a challenge window unless someone posts a bond, which starts a vote |
| Conviction | `orbit-conviction` | Back one proposal at a time with locked stake; conviction builds over time |
| Delegate | `orbit-delegate` | Stakers elect a council for a term and can recall its members |
| Sortition | `orbit-sortition` | A council drawn at random from stakers who opt in |
| Sowellian | `orbit-sowellian` | Approve with success criteria, bet YES/NO on the outcome, resolve after measuring (oracle, or a bonded resolver open to dispute) |
| Decision markets | `orbit-decision-markets` | Pass and fail markets for each proposal; whichever prices the token higher over the window decides |

Each module is a thin crate that builds the `orbit` engine with one Cargo
feature (`token-weighted`, `quadratic`, …). The rules follow Protean's EVM
contracts ([Spaces](https://github.com/replico-labs/Spaces)).

## Life of a proposal

1. **Propose.** A member calls `propose` on the orbit with a Sputnik
   proposal kind (for example a `Transfer`). The orbit first checks that the
   proposal can't break the DAO (see *Safety*).
2. **Decide.** Members decide under the orbit's model. Each member's weight
   is their stake when the proposal was made.
3. **Timelock.** A passed proposal waits out a timelock before it can run.
4. **Execute.** Anyone calls `execute`. The orbit adds the proposal to the
   core and approves it with its single vote, and Sputnik executes it. A
   proposal reaches the core exactly once. If a send fails partway, it can
   be retried safely.

## The core policy

Each DAO is created with this Sputnik policy. Its only member is the orbit.

```json
{
  "roles": [{
    "name": "governance",
    "kind": { "Group": ["<orbit account>"] },
    "permissions": ["*:AddProposal", "*:VoteApprove", "*:VoteReject", "*:VoteRemove", "*:Finalize"],
    "vote_policy": {}
  }],
  "default_vote_policy": { "weight_kind": "RoleWeight", "quorum": "0", "threshold": [1, 1] },
  "proposal_bond": "0",
  "proposal_period": "604800000000000",
  "bounty_bond": "0",
  "bounty_forgiveness_period": "86400000000000"
}
```

There is no `Everyone` role, so the core's proposal list holds only what
governance passed. Spam protection belongs in each orbit.

## Changing how a DAO is run

Each change is one proposal under the current rules. The new contracts are
deployed first, with no power yet. Executing the proposal then hands over
the DAO in a single action.

- **Model switch:** a new orbit takes the core. Before handing over, the old
  orbit checks that the new one belongs to this DAO, and that its staking
  vault is this DAO's and holds its token.
- **Token change:** a new token, staking vault and orbit, plus a migrator
  that swaps old tokens for new ones at a fixed ratio.
- **Guard on or off:** the guard becomes the core's member, and the orbit
  governs the guard. Signers can be replaced only by governance, and only
  after their tenure ends.

Proposals still open in a replaced orbit can't execute. Their escrows
(bonds, positions, market units) stay claimable there.

## Safety

- **Nobody can change a DAO's contracts.** Contract accounts have no access
  keys, and code is shared by hash as NEAR global contracts. A new version
  is a new hash, which a DAO adopts only by switching orbit by proposal.
- **The treasury only does what governance passed.** The core's only member
  is the orbit.
- **Governance can't be broken by accident.** Every orbit refuses proposals
  that would replace the core's policy; remove or reshape its governance
  role, except by a proper swap to an orbit or guard bound to this DAO; or
  set a proposal bond or proposal period under an hour.
- **Votes can't count twice.** Stake is read at each proposal's snapshot,
  and conviction locks the stake that backs a proposal.

## Repository layout

```
orbit/              the engine the modules are built from (one feature per model)
modules/            the ten governance modules, one contract each
orbit-common/       which proposals may reach the core; the calls to it
orbit-staking/      a DAO's staking contract: stake history, locks
orbit-guard/        signers who confirm what passes before it runs
orbit-migrator/     swaps an old token for the new one after a token change
governance-token/   NEP-141 token: initial supply, optional cap, minted only by the DAO
core-tests/         checks against the real Sputnik contract
testing/mock-signer/  a stand-in Chain Signatures signer, for local sandboxes only
deployments/        published code hashes, per network
```

## Build and test

You need Rust 1.85+. Building wasm also needs
[cargo-near](https://github.com/near/cargo-near). The contracts use
near-sdk 5.29, so they need NEAR protocol 84 or later.

```bash
cargo test
```

Build the deployable contracts:

```bash
for c in modules/* orbit-staking governance-token orbit-migrator orbit-guard; do
  (cd $c && cargo near build non-reproducible-wasm)
done
```

The wasm lands in `target/near/`. The modules, staking, token, migrator and
guard are published once per network as global contracts (about 300 NEAR
of storage on testnet), and every DAO then uses them by code hash. Protean's
`publish-contracts.js` script does this and records the hashes in
`deployments/<network>.json`.

## Testnet deployments

[`deployments/testnet.json`](deployments/testnet.json) lists the code hash
(base58 and hex) and size of each published contract.

## Design spec

The full rules for the core policy, swaps, guards, token changes, each
model and staking are in Protean's
[SPEC.md](https://github.com/replico-labs/protean-near/blob/main/docs/SPEC.md).

## License

MIT. Copyright (c) 2026 Marvin Sunday.
