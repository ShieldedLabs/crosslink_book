# Participant Behaviors by Scenario

This chapter lists what each participant in [The Five Component Model](./five-component-model.md) can do in each scenario they can encounter. It is raw material for a more rigorous incentives model: it names the players, the states of the system, the moves, and who gets paid. It does not claim which moves are rational or which outcomes are stable.

**Status:** This is a first draft. The choice of scenarios and behaviors is a best estimate.

## Choosing the Granularity

Two rules decide what gets its own entry:

- Two **behaviors** are separate only if they can lead to different scenarios, or if they pay somebody differently.
- Two **scenarios** are separate only if some role has different moves available, or gets a different result from the same move.

For example, a finalizer whose server crashed and a finalizer who refuses to vote are the same behavior in this model, because the rest of the system sees and pays the same thing. A finality stall and miners refusing to cite finality are different scenarios, because retargeting a bond changes the roster in one and not in the other.

## Simplifying Assumptions

1. **Scores are nominal `ZEC`.** This follows the [Incentives Model](./incentives-model.md) outline. Price effects, outside positions, and attack profits are excluded.
2. **Each role is a separate player.** Someone who mines, stakes, and runs a finalizer is modeled as a coalition of three players.
3. **Players differ only by size.** A miner has a share of hashpower and a finalizer has a share of active-roster stake. What matters is whether a player or coalition crosses a threshold: 1/2 of hashpower, or 1/3 or 2/3 of active-roster stake.
4. **Invalid messages count as silence.** Nodes reject a block or proposal that breaks consensus rules, so producing one is the same as producing nothing.
5. **Everyone sees the same public data promptly**, except during a network partition, which is part of the _Unfinalized Rollback_ scenario.
6. **Votes are not provable.** Nodes agree that a certificate was decided, but not on exactly who voted for it (see [§6](../crosslink-design-overview-20260914.md#section-6)). No move can depend on proving that a finalizer did not vote.
7. **No side payments.** Bribes, commission kickbacks, and similar deals are excluded.
8. **The rules are those of the [Design Overview](../crosslink-design-overview-20260914.md)**, plus the withdrawal rule selected in [#11](https://github.com/ShieldedLabs/crosslink_book/issues/11) ("Rule B"): a bond can be withdrawn only once its unbond action is final.

## Who Gets Paid, and When

The direct payoffs below all come from the proposed issuance rule in [§14](../crosslink-design-overview-20260914.md#section-14). We call a PoW block a _paying block_ if it cites a new certificate, and that certificate finalizes a block close to the tip.

| Recipient | Share of issuance after dev fund | Paid in |
|---|---|---|
| Miner subsidy | 48% | Every block |
| Miner bounty | 4% | Paying blocks only |
| Bonds, pro rata by size | 43.2% (90% of 48%) | Paying blocks only |
| Active finalizers | 4.8% (10% of 48%) | Paying blocks only |

In any other block, the 52% that depends on finality is burned. It is not paid back later. Transaction fees are handled as in Zcash today and do not depend on finality.

## Scenarios

The system is always in exactly one _base scenario_, which describes how finality is progressing. Any number of _overlays_ can apply on top of it.

### Base Scenarios

| Scenario | Defining condition | Paying blocks? | Does the roster update? |
|---|---|---|---|
| **Steady** | Certificates are decided and cited promptly, and voting stake is comfortably above 2/3. | Yes | Yes |
| **Thin Quorum** | As _Steady_, but losing one more sizable finalizer would stop finality. | Yes | Yes |
| **Stall** | 1/3 or more of active-roster stake is not voting, so no new certificates are decided. | No | No, it is frozen at the last certificate |
| **Catch-Up** | New certificates are decided, but they finalize blocks too far behind the tip to pay. | No | Yes, following the lagging certificates |
| **Withheld Pointer** | Certificates are decided promptly, but a hashpower majority keeps them from being cited. | No | Yes, because the roster follows certificates rather than citations |

The roster column follows from [§10](../crosslink-design-overview-20260914.md#section-10): the roster for each BFT height is read from the block finalized by the previous certificate.

```mermaid
graph TD
    Steady(["Steady"]):::output
    Thin(["Thin Quorum"]):::compute
    Stall(["Stall"]):::storage
    CatchUp(["Catch-Up"]):::compute
    Withheld(["Withheld Pointer"]):::storage

    Steady -->|"some finalizers stop voting"| Thin
    Thin -->|"they return, or stakers retarget"| Steady
    Thin -->|"one more stops voting"| Stall
    Steady -->|"1/3 or more stop at once"| Stall
    Stall -->|"voters return, or a slash fork removes them"| CatchUp
    CatchUp -->|"gap to the tip closes"| Steady
    CatchUp -->|"voters drop out again"| Stall
    Steady -->|"hashpower majority stops citing"| Withheld
    Withheld -->|"a prompt certificate is cited"| Steady

    %% Styles defined in mermaid-common-styles.js and mermaid-styles.md
    classDef compute fill:#fff3e0,stroke:#e65100,stroke-width:2px,color:#000
    classDef output fill:#e8f5e9,stroke:#1b5e20,stroke-width:3px,color:#000
    classDef storage fill:#fce4ec,stroke:#880e4f,stroke-width:2px,color:#000
```

Green means blocks are paying with margin to spare. Orange means finality is progressing, but with thin support or too late to pay. Pink means finality is not progressing on the PoW chain.

### Overlays

| Overlay | Defining condition |
|---|---|
| **Censorship** | A hashpower majority keeps chosen transactions out of the chain. |
| **Unfinalized Rollback** | A heavier branch replaces blocks that were not yet final, because of an attack or a healed network partition. |
| **Finality Conflict** | Two groups of nodes hold finalized blocks on incompatible branches. This is the failure Crosslink exists to prevent. |
| **Pending Slash Fork** | A [slash config](../crosslink-design-overview-20260914.md#section-16) naming finalizers and an activation height is circulating, and has not yet activated. |

### The Staking Calendar

Staking days are not a scenario. They limit when some staker moves are available: creating, unbonding, and withdrawing a bond are possible only on a staking day, while retargeting is always possible ([§12](../crosslink-design-overview-20260914.md#section-12), [§13](../crosslink-design-overview-20260914.md#section-13)).
