## Brix Money
[Contest details](https://code4rena.com/audits/2025-11-brix-money)

### [Low-01] Whitelist-only transfer mode allows minting to non-whitelisted recipients

**Description**

When `transferState == WHITELIST_ENABLED`, `_beforeTokenTransfer` in both `iTry.sol` and `iTryTokenOFT.sol` permits mints from `MINTER_CONTRACT` as long as the recipient is **not blacklisted**. It does **not** require the recipient to have `WHITELISTED_ROLE`. Additionally, `iTryIssuer.mintFor` enforces whitelist checks on the **caller only**, not on the recipient.  

Together, a whitelisted minter can mint iTRY (and iTRY-OFT) to **any** non-whitelisted address while the system is intended to be whitelist-gated.

**Attack Scenario**

1. The protocol enables whitelist-only transfer mode (`transferState = WHITELIST_ENABLED`) during rollout/incident containment.
2. Governance/operator whitelists a minter address (or a caller authorized to mint via `iTryIssuer`).
3. The whitelisted minter calls `iTryIssuer.mintFor(recipient, amount, ...)` using a **non-whitelisted** `recipient`.
4. The mint succeeds because:
   - `mintFor` checks the caller’s whitelist status but not the recipient’s, and
   - `_beforeTokenTransfer` allows minting without requiring recipient `WHITELISTED_ROLE`.
5. The non-whitelisted recipient accumulates iTRY/iTRY-OFT while whitelist mode is active and can later move it once restrictions are relaxed, breaking whitelist containment assumptions.

**Recommendation**

Enforce recipient whitelist checks for **mint paths** while `WHITELIST_ENABLED`:

- In `_beforeTokenTransfer` (hub and OFT), require `WHITELISTED_ROLE` on the **recipient** when `transferState == WHITELIST_ENABLED`, including minting.
- Additionally (defense-in-depth), enforce recipient whitelist inside `iTryIssuer.mintFor` and the OFT mint handler so both hub and spoke reject mints to non-whitelisted recipients when whitelist mode is active.

### [Low-02] Cooldown unstake ignores `FULL_RESTRICTED_STAKER_ROLE` after cooldown has started

**Description**

After a user starts cooldown, their shares are burned and the underlying assets are held in `iTrySilo`. The final withdrawal paths (`StakediTryCooldown.unstake` and `StakediTryCrosschain.unstakeThroughComposer`) only gate on the cooldown timestamp and then pay out via `iTrySilo.withdraw`, without re-checking staker restriction/blacklist status.

This means a staker who is granted `FULL_RESTRICTED_STAKER_ROLE` *after* initiating cooldown can still withdraw the underlying assets (locally or via composer), because the earlier restriction guards in `_withdraw` / `_beforeTokenTransfer` no longer apply once shares have already been burned.

**Attack Scenario**

1. Alice deposits iTry into the staking vault and starts cooldown (shares are burned; assets move into `iTrySilo`).
2. During the cooldown period, an admin flags Alice with `FULL_RESTRICTED_STAKER_ROLE` (intended freeze/containment).
3. After the cooldown duration elapses, Alice calls `unstake` (or `unstakeThroughComposer`).
4. The call succeeds because the unstake path only checks timestamps and executes `iTrySilo.withdraw` without enforcing the restriction role.
5. Alice exits and recovers her underlying stake despite being fully restricted, breaking the protocol’s intended freeze behavior.

**Recommendation**

Enforce restriction/blacklist checks in the final unstake paths before calling `iTrySilo.withdraw`:

- In `unstake` and `unstakeThroughComposer`, reject if the redeemer/receiver (and optionally the caller) has `FULL_RESTRICTED_STAKER_ROLE` (or equivalent blacklist state).
- Ensure cross-chain/hub handlers mirror the same checks so hub/spoke behavior remains consistent.

### [Low-03] Cross-issuer redemption allows external iTRY to drain this issuer’s collateral

**Description**

In a deployment with multiple `MINTER_CONTRACT`/issuer instances (each backed by its own collateral), `redeemFor`/`redeemITRY` burns iTRY and checks only that `iTRYAmount <= _totalIssuedITry` before paying out collateral (DLF) and decrementing `_totalIssuedITry`.  

However, `_totalIssuedITry` is incremented only when **this issuer** mints. This means iTRY minted by a **different** minter/issuer (even if fully backed elsewhere) can still be redeemed against **this issuer’s** collateral pool, as long as this issuer’s `_totalIssuedITry` is non-zero. In effect, redemption accounting is not scoped to the provenance of minted iTRY.

(If the system is strictly single-issuer, this is not reachable.)

**Attack Scenario**

1. Issuer A mints 100 iTRY backed by 100 DLF, so Issuer A has `_totalIssuedITry = 100` and holds 100 DLF in custody/vault.
2. A second minter/Issuer B (or any address with mint rights) mints 100 iTRY outside Issuer A. Issuer A’s `_totalIssuedITry` remains unchanged.
3. The attacker approves Issuer A and calls `redeemITRY(100)` using the iTRY minted externally.
4. Issuer A burns the attacker’s iTRY and pays out 100 DLF from Issuer A’s vault, decrementing Issuer A’s `_totalIssuedITry` to 0.
5. Now Issuer A’s original holders (who minted through Issuer A) are blocked from redeeming because `_totalIssuedITry` is 0, leaving them effectively unbacked while the attacker has drained the collateral.

**Recommendation**

Scope redemptions to the supply minted by this issuer, or make accounting globally consistent. Options include:

- Enforce a **single issuer/minter** model (cannot have multiple independent collateral pools behind the same token).
- Track **issuance provenance** per issuer/minter and reject redemption of iTRY minted by other issuers.
- Move to a **global accounting model** where redemption unlocks collateral strictly corresponding to this issuer’s backing and `_totalIssuedITry` cannot be used as a local cap for a globally fungible token.

Avoid sharing `MINTER_CONTRACT` privileges across independent collateral pools without provenance-aware redemption checks.
