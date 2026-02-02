## Hybra Finance
[Contest details](https://code4rena.com/audits/2025-10-hybra-finance)

### [Low-01] `collectProtocolFees` off-by-one pre-decrement strands protocol fee dust in `CLPool`

**Description**

`CLPool.collectProtocolFees(address recipient)` reads the accrued protocol fees from `protocolFees.token0/token1`, clears the accounting, then transfers `--amount0/--amount1` to the recipient:

```solidity
amount0 = protocolFees.token0;
amount1 = protocolFees.token1;
if (amount0 > 0) {
    protocolFees.token0 = 0;
    TransferHelper.safeTransfer(token0, recipient, --amount0);
}
if (amount1 > 0) {
    protocolFees.token1 = 0;
    TransferHelper.safeTransfer(token1, recipient, --amount1);
}
```

The pre-decrement transfers **one less** than the recorded amounts. Unlike `collectFees()` (gauge fees), where storage intentionally keeps a sentinel `1` to justify transferring `amount - 1`, protocol fees set storage to `0` but still subtract `1` from the transferred value. This permanently strands unaccounted dust inside the pool because the accounting is reset to zero.

**Attack Scenario**

1. The pool accrues protocol fees so that `protocolFees.token0 = N` (and/or `protocolFees.token1 = M`), where `N > 0` / `M > 0`.
2. The protocol (or authorized caller) calls `collectProtocolFees`.
3. The function sets `protocolFees.tokenX = 0` but transfers `N - 1` (or `M - 1`) to the recipient.
4. The missing `1` unit is no longer tracked (accounting is zeroed) and cannot be collected later, leaving dust stranded in the pool.
5. Repeated fee collections accumulate stranded dust over time.

**Recommendation**

Do not decrement the transfer amount for protocol fee collection. Transfer the full recorded amount and then clear storage, e.g.:

* `TransferHelper.safeTransfer(token0, recipient, amount0); protocolFees.token0 = 0;`
* `TransferHelper.safeTransfer(token1, recipient, amount1); protocolFees.token1 = 0;`

Alternatively, if a sentinel `1` gas pattern is desired, apply it consistently by retaining `1` in storage (as done for gauge fees) and only decrementing when storage keeps the sentinel.


### [Low-02] HYBR zero-address transfers desynchronize total supply

**Description**

`HYBR._transfer` does not guard against `_to == address(0)`. As a result, users can transfer tokens to the zero address, which reduces the sender’s balance but does **not** reduce `totalSupply`, effectively burning tokens without updating the supply counter.

**Attack Scenario**

1. Alice holds `X` HYBR.
2. Alice transfers `Y` HYBR to `address(0)` (where `Y <= X`).
3. Alice’s balance decreases by `Y` and `address(0)` now holds `Y`.
4. `totalSupply` remains unchanged even though `Y` tokens are now effectively out of circulation.
5. Any logic that depends on `totalSupply` (e.g., emissions, reward splits, staking ratios) now operates on an inflated supply and can misallocate value.

**Recommendation**

Reject transfers to the zero address and enforce burning through explicit burn methods, e.g.:

- Add `require(_to != address(0), "ZERO_ADDRESS");` in `_transfer`, and rely on `burn` / `burnFrom` for supply reduction.

Alternatively, if zero-address transfers are intended to burn:
- Treat `transfer(address(0), amount)` as a burn by **decreasing `totalSupply`** accordingly.

### [Low-03] Emissions minted when `totalWeight == 0` become permanently stuck

**Description**

`MinterUpgradeable.update_period()` mints emissions and forwards HYBR to `GaugeManager.notifyRewardAmount`. If `IVoter.totalWeight()` is `0`, then the distribution ratio remains `0`, so `index` does not increase and `claimable[gauge]` is not updated. The minted HYBR accumulates in `GaugeManager` with no mechanism to distribute it later or claw it back.

**Attack Scenario**

1. It is an epoch where nobody has voted (e.g., protocol launch week, or after many users call `reset`), so `IVoter.totalWeight() == 0`.
2. Any actor calls `MinterUpgradeable.update_period()`.
3. Emissions are minted and transferred to `GaugeManager` as normal, and the transaction succeeds.
4. Because `totalWeight == 0`, the distribution math produces `_ratio == 0`, leaving `index` unchanged and `claimable[gauge]` unchanged.
5. The newly minted emissions remain stuck in `GaugeManager` and cannot be distributed by subsequent calls (e.g., `distributeAll()`), starving gauges and breaking incentives while everything appears to function.

**Recommendation**

In `notifyRewardAmount`, handle the `totalWeight == 0` case explicitly by either:

- Refunding the minted emissions to the minter/treasury, **or**
- Queuing them in an “unallocated emissions” bucket and distributing later when voting resumes (retry next epoch once `totalWeight > 0`).

### [Low-04] gHYBR full withdrawals revert because `multiSplit` forbids zero weights

**Description**

`GovernanceHYBR.withdraw` constructs a weight array `[remainingAmount, userAmount, feeAmount]` and calls `VotingEscrow.multiSplit`. When a user withdraws **all** shares, `remainingAmount` becomes `0` (regardless of fees), causing `multiSplit` to hit:

- `require(amounts[i] > 0, "ZW")`

and revert. This makes the “withdraw all” path unusable.

**Attack Scenario**

1. A user deposits HYBR into gHYBR and receives shares.
2. Splitting is enabled for gHYBR via `VotingEscrow.toggleSplit(address(gHybr), true)`.
3. The user waits until the withdrawal window opens.
4. The user calls `withdraw(totalShares)` to fully exit.
5. `GovernanceHYBR.withdraw` computes `remainingAmount = 0` and calls `VotingEscrow.multiSplit` with a weights array containing a zero entry.
6. `multiSplit` reverts with `"ZW"`, preventing the user from completing a full withdrawal and trapping their exit path.

**Recommendation**

Before calling `multiSplit`, ensure no zero-weight buckets are passed:

- Filter out any `0` amounts from the `amounts[]` array, **or**
- Handle the “withdraw all” case separately (e.g., transfer the entire lock directly to the user and burn the protocol’s NFT).

In all cases, guarantee every value passed into `multiSplit` is strictly positive.

