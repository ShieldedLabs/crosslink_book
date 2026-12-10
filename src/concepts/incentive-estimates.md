# First-Order Incentive Estimates

This chapter puts rough `ZEC` amounts on the choices listed in [Participant Behaviors by Scenario](./participant-behaviors.md). For each choice it asks three questions:

1. **How much?** What does the player gain or lose inside the protocol, in `ZEC` or `ZEC` per unit of time?
2. **How uncertain?** Is the result fixed by the rules, or does it depend on chance or on other people?
3. **How direct?** Does the player's own choice settle the result, or is it only one contribution among many?

**Status:** This is a first draft. The amounts are first-order: each choice is considered alone, with everyone else's behavior held fixed. The assumptions and scenario names are those of the previous chapter.

## What Counts as In-Band

An incentive is _in-band_ if the protocol itself pays it, withholds it, or locks it. Three kinds appear:

| Kind | Unit | Example |
|---|---|---|
| Income | `ZEC` per block or per day | Staking returns, or losing them during a _Stall_ |
| Principal | `ZEC`, once | A bond burned by a slash fork |
| Locked funds | `ZEC` × days | A bond that cannot be withdrawn until finality resumes |

The first two match the "rate" and "gauge" types in [Penalty for Failure to Defend](./penalty-for-failure-to-defend.md), and they cannot simply be added together. Locked funds are not lost, and the protocol sets no price for waiting. We therefore report the amount and the time, and do not convert them to a loss.

Operating costs such as energy and servers are paid outside the protocol, so they are named but not estimated.

## Reference Values

| Symbol | Meaning | Value used | Basis |
|---|---|---|---|
| | Block spacing | 25 seconds, or 3,456 blocks per day | [ZIP 218](https://zips.z.cash/zip-0218) |
| | Block subsidy | 0.5208 `ZEC` | [ZIP 218](https://zips.z.cash/zip-0218). It halves at the next halving. |
| | Dev fund | 20% | [ZIP 1016](https://zips.z.cash/zip-1016) |
| | Transaction fee | 0.00002 `ZEC`, of which the miner keeps 40% | Minimum in [ZIP 2009](https://zips.z.cash/zip-2009), and [ZIP 235](https://zips.z.cash/zip-0235) |
| `S` | Total bonded stake | 2,000,000 `ZEC` | Illustrative |
| `b` | One staker's bond | 100 `ZEC` | Illustrative |
| `w` | One finalizer's share of active-roster stake | 5% | Illustrative |
| `h` | One miner's share of hashpower | 1% | Illustrative |

We also assume that all bonded stake is on the active roster, and that finalizer commission is shared in proportion to stake. The second point is [not settled](./participant-behaviors.md#rules-that-are-not-settled).

## Income by Scenario

With the [proposed issuance split](./participant-behaviors.md#who-gets-paid-and-when), the reference values give these totals for each role as a whole:

| Recipient | Per paying block | Per day, if every block pays |
|---|---|---|
| Miner subsidy | 0.2000 `ZEC` | 691.2 `ZEC` |
| Miner bounty | 0.0167 `ZEC` | 57.6 `ZEC` |
| Bonds | 0.1800 `ZEC` | 622.1 `ZEC` |
| Finalizers | 0.0200 `ZEC` | 69.1 `ZEC` |

| Scenario | Miners, per day | Bonds, per day | Finalizers, per day | Burned, per day |
|---|---|---|---|---|
| **Steady** and **Thin Quorum** | 748.8 `ZEC` | 622.1 `ZEC` | 69.1 `ZEC` | 0 |
| **Stall**, **Catch-Up**, and **Withheld Pointer** | 691.2 `ZEC` | 0 | 0 | 748.8 `ZEC` |

The overlays do not change these totals by themselves. They change who receives the income, or whether the chain it was paid on survives.

### Even _Steady_ Does Not Pay Every Block

A block pays only if it cites a new certificate. If the next PoW block arrives before finalizers have decided a certificate and miners have picked it up, that block goes unpaid. Block arrival is random, so if this takes `t` seconds, the share of blocks that pay is roughly `e^(-t/25)`:

| Time from a block to its certificate reaching miners | Share of blocks that pay |
|---|---|
| 1 second | 96% |
| 2 seconds | 92% |
| 5 seconds | 82% |
| 10 seconds | 67% |

The amounts in this chapter assume that every block pays, so they are upper bounds. Multiply the finality-dependent ones by this share for a better estimate.

## Uncertainty

| Label | Meaning |
|---|---|
| **Certain** | The rules fix the result once the scenario is known. |
| **Random** | The result depends on chance with known odds, such as finding a block. |
| **Strategic** | The result depends on what other players choose. |
| **Unknown** | The result depends on human judgment or coordination, and we have no basis for odds. |

## Directness

| Label | Meaning |
|---|---|
| **Direct** | The player's own choice settles their result, apart from chance. |
| **Threshold** | The result changes only if enough players choose the same way. Each one's choice usually makes no difference, and occasionally makes all of it. |
| **Social** | The result depends on people coordinating outside the protocol. |
| **None** | Nothing the player does in this role changes their own result. |

Uncertainty and directness are separate questions. A miner who publishes a new block at once has a direct effect on their reward, even though chance decides whether they find one. A finalizer who skips a voting round has only a threshold effect, because finality continues if enough others vote and fails if they do not.

### Estimating a Threshold Incentive

For threshold choices, a rough expected value is:

> expected incentive = amount at stake × chance that this player's choice decides the result

The second factor is the _pivot chance_. It is close to 1 for a direct choice and close to 0 for a small player in a large group, so it can serve as a numeric measure of directness.

For finality, a player is pivotal if voting stake is above 2/3 with them and not above 2/3 without them. Suppose we know only that voting stake is somewhere between 2/3 and all of it, with every value equally likely. Then the pivot chance is three times the player's share of stake:

| Player | Share of stake | Pivot chance |
|---|---|---|
| Finalizer with `w` = 5% | 5% | 15% |
| Bond of 1,000 `ZEC` | 0.05% | 0.15% |
| Bond of 100 `ZEC` | 0.005% | 0.015% |

The "equally likely" assumption is only a placeholder. In _Steady_ the true chance is lower, because voting stake is well above 2/3. In _Thin Quorum_ it is higher, and it is near 1 for any finalizer larger than the remaining margin.
