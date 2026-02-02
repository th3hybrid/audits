## Reflector V3
[Contest details](https://code4rena.com/audits/2025-10-reflector-v3)

### [High-01] MEV fee-spike front-run can revert victim calls via unauthenticated fee schedule updates

**Summary**

Because `set_invocation_costs_config` lacks `require_auth`, any account can temporarily spike the invocation fee schedule (e.g., set the “Price” slot to `u64::MAX`) right before a victim transaction. The victim’s call then reverts when `charge_invocation_fee` attempts to burn an inflated fee that exceeds the victim’s balance. The attacker can immediately restore the original schedule, leaving minimal on-chain footprint while reliably griefing users.

**Finding Description**

The contract exposes `set_invocation_costs_config` without admin authorization. A frontrunner can exploit this by:

1. Writing a malicious fee vector that spikes a target complexity bucket (e.g., `InvocationComplexity::Price`) to an extreme value.
2. Allowing the victim’s transaction to execute next, where `charge_invocation_fee` burns the now-inflated fee amount.
3. Causing the victim call (e.g., `lastprice`) to revert due to insufficient balance.
4. Restoring the original vector immediately after, making the change transient and hard to attribute.

This turns fee configuration into a MEV-controlled knob that can be toggled mid-block/ledger to force failures.

**Attack Scenario**

1. Victim submits a transaction calling `lastprice(...)` and holds just enough balance to pay the baseline fee.
2. Attacker observes the pending victim transaction and front-runs it with a call to `set_invocation_costs_config`, setting the “Price” fee slot to `u64::MAX`.
3. Victim’s `lastprice(...)` executes next; `charge_invocation_fee` attempts to burn the inflated amount and the call reverts for insufficient balance.
4. Attacker back-runs with another `set_invocation_costs_config` call restoring the original fee vector.
5. Result: victim is denied service (or forced to overpay if they retry), while the attacker leaves no lasting configuration change.


**Recommendation**

Restrict who can update the invocation cost schedule and/or prevent mid-block toggling:

- Add admin authorization (`require_auth`) to `set_invocation_costs_config`, and/or
- Introduce a timelock/buffer so new schedules activate only after `N` ledgers (delayed activation), preventing MEV front-run fee spikes within the same block/ledger.


**Proof of Concept**

Copy the test below into `beam-contract/src/tests.rs` and run:

```bash
cargo test -p reflector-beam-contract fee_spike_front_run_reverts_victim -- --nocapture
```

```rust
#[test]
#[should_panic]
fn fee_spike_front_run_reverts_victim() {
    let (env, client, init_data) = init_contract_with_admin();

    let fee_asset = env
        .register_stellar_asset_contract_v2(init_data.admin.clone())
        .address();
    client.set_fee_config(&FeeConfig::Some((fee_asset.clone(), 1_000_000)));

    let victim = Address::generate(&env);
    let token = StellarAssetClient::new(&env, &fee_asset);
    token.mint(&victim, &15_000_000);
    assert_eq!(
        TokenClient::new(&env, &fee_asset).balance(&victim),
        15_000_000
    );

    let mut spike_costs = Vec::from_array(&env, [0u64; 5]);
    spike_costs.set(InvocationComplexity::Price as u32, u64::MAX);
    client.set_invocation_costs_config(&spike_costs);

    // Victim call will panic because burn exceeds available balance
    client.lastprice(&victim, &init_data.assets.first_unchecked());
}
```

### [High-02] Overflowing fee math can brick all paid Beam queries via unprotected `set_invocation_costs_config`

**Summary**

`BeamOracleContract::set_invocation_costs_config` is effectively public (no `panic_if_not_admin` / `require_auth`), allowing any Soroban address to write arbitrary `u64` fee parameters into instance storage. These values feed into `estimate_invocation_cost`, which performs multiplications inside an `i128` accumulator. If an attacker writes `u64::MAX`, the computation can overflow `i128::MAX`, triggering a Soroban arithmetic overflow trap and causing paid query entrypoints to panic before burning fees.

**Finding Description**

Although `set_invocation_costs_config` is documented as admin-only, it does not enforce authorization. Any user can push a malicious cost vector into storage.

Those raw `u64` costs are used directly by `estimate_invocation_cost`, which computes a term like:

- `cost * (SCALE + (periods - 1) * period_modifier)`

With attacker-controlled values (e.g., `cost = u64::MAX`), the multiplication can exceed `i128::MAX`, and the Soroban host raises an arithmetic overflow trap. Because the overflow occurs during fee estimation/charging, the call aborts immediately and the contract becomes unusable for paid queries.


**Attack Scenario**

1. The attacker calls `set_invocation_costs_config` and sets all cost slots to `u64::MAX` (or other overflow-inducing values).
2. Any user later calls a paid endpoint such as `prices`, `x_prices`, `twap`, or `x_twap`.
3. The endpoint calls into fee estimation (`estimate_invocation_cost`) and hits an `i128` overflow.
4. The Soroban host traps and the transaction panics before any fee burn occurs.
5. Result: the paid tier is effectively DoSed until governance/admin intervenes to restore safe configuration values. The attacker can repeat the write to keep the system bricked.


**Recommendation**

Harden both the setter and the arithmetic so a single malicious write cannot brick the contract:

- **Restrict the setter:** Require admin authorization (`require_auth` / `panic_if_not_admin`) on `set_invocation_costs_config`, or route updates through shared base logic that already enforces admin-only changes.
- **Bound or check arithmetic:** Clamp base costs and modifiers so `cost * (SCALE + ...)` is guaranteed to fit within `i128`, or use checked arithmetic and return a recoverable error instead of trapping on overflow.

Either approach prevents a single configuration write from permanently disabling paid queries.

**Proof of Concept**

The test writes `[u64::MAX; 5]` through the public setter, then calls `prices(..., 2)`. The overflow triggers the expected panic, demonstrating that one transaction can DoS all paid entrypoints.

Copy into `beam-contract/src/tests.rs` and run:

```bash
cargo test -p reflector-beam-contract overflowed_fee_schedule_dos -- --nocapture
```

```rust
#[test]
#[should_panic]
fn overflowed_fee_schedule_dos() {
    let (env, client, init_data) = init_contract_with_admin();

    let fee_asset = env
        .register_stellar_asset_contract_v2(init_data.admin.clone())
        .address();
    client.set_fee_config(&FeeConfig::Some((fee_asset.clone(), 1_000_000)));

    let caller = Address::generate(&env);
    let token = StellarAssetClient::new(&env, &fee_asset);
    token.mint(&caller, &100_000_000);

    let mut max_costs = Vec::new(&env);
    for _ in 0..5 {
        max_costs.push_back(u64::MAX);
    }
    client.set_invocation_costs_config(&max_costs);

    // Overflow inside estimate_invocation_cost should trap and panic
    client.prices(&caller, &init_data.assets.first_unchecked(), &2);
}
```

### [High-03] Unauthenticated fee schedule reset can zero fees and nuke Beam revenues

**Summary**

`BeamOracleContract::set_invocation_costs_config` is documented as admin-only but does not enforce authorization (`panic_if_not_admin` / `require_auth`). Any address can overwrite the stored fee vector with `[0, 0, 0, 0, 0]`, causing `estimate_invocation_cost` to return `0` for all paid queries and disabling fee burning across the paid tier.

**Finding Description**

The paid tier relies on `estimate_invocation_cost` and `charge_invocation_fee` to compute and burn fees for public query entrypoints (e.g., `lastprice`, `prices`, `twap`). However, the fee schedule is stored in instance storage and can be updated via `set_invocation_costs_config`.

Because `set_invocation_costs_config` lacks admin gating, any user can set the schedule to all zeros. After that:
- `estimate_invocation_cost(...)` returns `0`
- `charge_invocation_fee(...)` burns `0`
- paid queries still succeed, but the protocol’s fee sink/revenue mechanism is effectively disabled until governance restores a non-zero schedule.

**Attack Scenario**

1. Protocol enables fees for paid queries (fee asset configured).
2. Attacker calls `set_invocation_costs_config([0,0,0,0,0])` (no auth required).
3. Victims call paid endpoints (e.g., `lastprice`).
4. Calls succeed, but `charge_invocation_fee` burns nothing because estimated fee is `0`.
5. Result: the paid tier loses its revenue/token-sink mechanism until an admin/governance transaction restores the schedule. The attacker can repeat the reset.

**Recommendation**

Gate `set_invocation_costs_config` behind the same admin authorization used elsewhere (e.g., `auth::panic_if_not_admin` / `require_auth`), or route the update through `PriceOracleContractBase` (or shared governance logic) that already enforces admin-only changes.

**Proof of Concept**

Copy into `beam-contract/src/tests.rs` and run:

```bash
cargo test -p reflector-beam-contract anyone_can_zero_fee_schedule -- --nocapture
````

```rust
#[test]
fn anyone_can_zero_fee_schedule() {
    let (env, client, init_data) = init_contract_with_admin();

    let fee_asset = env
        .register_stellar_asset_contract_v2(init_data.admin.clone())
        .address();
    client.set_fee_config(&FeeConfig::Some((fee_asset.clone(), 1_000_000)));

    let caller = Address::generate(&env);
    let token = StellarAssetClient::new(&env, &fee_asset);
    token.mint(&caller, &100_000_000);

    // attacker overwrites cost schedule with zeros (no auth)
    let zero_costs = Vec::from_array(&env, [0u64; 5]);
    client.set_invocation_costs_config(&zero_costs);

    // query that normally charges a fee now burns nothing
    client.lastprice(&caller, &init_data.assets.first_unchecked());
    let balance_after = TokenClient::new(&env, &fee_asset).balance(&caller);
    assert_eq!(balance_after, 100_000_000, "fee schedule can be zeroed by anyone");
}
```

### [Medium-01] TWAP billing ignores requested history and never applies the period multiplier

**Summary**

`BeamOracleContract::twap` always calls `charge_invocation_fee(..., InvocationComplexity::Twap, 1)`, regardless of the user-requested `records` value. This prevents `estimate_invocation_cost` from applying the per-period modifier, so multi-period TWAP requests are billed as single-period requests.

**Finding Description**

The paid tier intends to charge more for more expensive queries by scaling fees with the number of requested periods/records. The fee calculation is implemented in `estimate_invocation_cost`, which applies a period multiplier based on the `periods` parameter.

However, `BeamOracleContract::twap` hardcodes `periods = 1` when charging the invocation fee:

- `charge_invocation_fee(..., InvocationComplexity::Twap, 1)`

As a result, even if a caller requests TWAP over many records (e.g., 20), the fee logic never sees that value and cannot apply the configured period modifier. This undercharges TWAP calls relative to the documented pricing model.

**Attack Scenario**

1. The protocol configures TWAP fees to scale with query depth (more records ⇒ higher fee).
2. An attacker/user calls `twap(..., records = N)` with a large `N` (e.g., 20 or higher).
3. The contract charges the TWAP fee using `periods = 1`, so only the base fee is burned.
4. The user repeatedly requests long-window TWAPs while paying only the single-period price, eroding the paid tier’s revenue assumptions and subsidizing expensive queries.

**Recommendation**

Ensure TWAP fee charging uses the actual requested history depth:

- Pass the real `records` value into `charge_invocation_fee(..., InvocationComplexity::Twap, records)`, **or**
- Derive the effective periods inside `estimate_invocation_cost` based on TWAP parameters so the per-period modifier is always applied.

Also document any caps/rounding rules for TWAP billing to avoid ambiguity.

**Proof of Concept**

Copy into `beam-contract/src/tests.rs` and run:

```bash
cargo test -p reflector-beam-contract twap_fee_undercharges_multi_period_requests -- --nocapture
```

```rust
#[test]
fn twap_fee_undercharges_multi_period_requests() {
    let (env, client, init_data) = init_contract_with_admin();

    let fee_asset = env
        .register_stellar_asset_contract_v2(init_data.admin.clone())
        .address();
    let fee_config = FeeConfig::Some((fee_asset.clone(), 1_000_000));
    client.set_fee_config(&fee_config);

    let caller = Address::generate(&env);
    // fund caller
    let token = StellarAssetClient::new(&env, &fee_asset);
    token.mint(&caller, &100_000_000);

    // request TWAP over 20 records; cost calc should scale but twap() passes periods=1
    let records = 20u32;
    client.twap(&caller, &init_data.assets.first_unchecked(), &records);

    let balance_after = TokenClient::new(&env, &fee_asset).balance(&caller);
    let actual_burn = 100_000_000 - balance_after;
    assert_eq!(actual_burn, 15_000_000, "burned amount should equal base TWAP fee");

    // expected fee per documented config: 15M * (1 + (records-1)*0.2) = 72M
    let expected_burn = 72_000_000i128;
    assert!(
        actual_burn < expected_burn,
        "undercharge confirmed: expected {} but burned {}",
        expected_burn,
        actual_burn
    );
}
```

### [Low-01] Cross-price can divide by zero for ultra-low quotes after decimal rescaling

**Description**

`fixed_div_floor` rescales the numerator and denominator based on `ashift`/`bshift`. Under very high precision settings (e.g., `decimals = 20`) and when the quoted asset price is extremely small, the rescaling step can truncate the divisor down to `0`:

- `vdivisor /= 10^bshift` floors an already-small value to zero

The subsequent division `vdividend / vdivisor` is then an unchecked divide-by-zero. This surfaces through cross-price helpers such as `x_price`, `x_prices`, and `x_twap`.

**Attack Scenario**

1. The oracle is configured with high precision (e.g., `decimals = 20`).
2. A quote asset price drifts into an ultra-low range (near zero in the chosen precision).
3. A user or integrator calls a cross-asset pricing function (`x_price`, `x_prices`, or `x_twap`).
4. During rescaling in `fixed_div_floor`, `vdivisor` is reduced to `0`.
5. The cross-price call panics due to divide-by-zero, reverting and breaking liveness for protocols relying on cross prices.

**Recommendation**

After the scaling step, handle underflowed divisors safely:

- If `vdivisor == 0`, return `None` / an error instead of dividing, **or**
- Clamp to a minimum non-zero divisor / minimum tick, **or**
- Perform the computation in wider precision (or use checked arithmetic) to preserve significant digits before flooring, avoiding truncation to zero.
