## Kinetiq
[Contest details](https://code4rena.com/audits/2025-04-kinetiq)

### [Medium-1] Missing `whenWithdrawalNotPaused` Modifier in `confirmWithdrawal` and `batchConfirmWithdrawals` Allows Withdrawals During Pause

**Description:**
The `confirmWithdrawal` and `batchConfirmWithdrawals` functions in the `StakingManager` contract allow users to finalize queued HYPE token withdrawals after a mandatory delay. However, neither function includes the `whenWithdrawalNotPaused` modifier, which is intended to block withdrawals when the contract’s withdrawal functionality is paused. While both functions use the `whenNotPaused` modifier (for general contract pauses), the lack of `whenWithdrawalNotPaused` enables users to bypass withdrawal-specific restrictions.
This vulnerability undermines the protocol’s ability to enforce withdrawal pauses, which may be activated during emergencies (e.g., security incidents or liquidity issues).

**Impact:** 
The absence of the `whenWithdrawalNotPaused` modifier allows users to confirm and withdraw HYPE tokens even when withdrawals are paused, violating the protocol’s security controls. This could lead to:

Unauthorized Fund Drains: Users withdrawing HYPE during a pause intended to protect the contract (e.g., during a suspected exploit).

**Proof of Concept:**
The following scenario demonstrates the vulnerability:

1. A user stakes 1 ETH in the `StakingManager` contract and queues a withdrawal request for the equivalent HYPE tokens.

2. During the withdrawal delay (e.g., 7 days), the manager pauses withdrawals by calling `pauseWithdrawal()`.

3. After the delay ends (e.g., 8 days), the user calls `confirmWithdrawal` or `batchConfirmWithdrawals`, successfully withdrawing HYPE despite the pause.

Test Case: Add the following test to `StakingManager.t.sol` and run `forge test --mt test_ConfirmWithdrawalAfterWithdrawalPause -vvv` to verify the issue.

```solidity
function test_ConfirmWithdrawalAfterWithdrawalPause() public {
        // Setup initial stake and withdrawal
        uint256 stakeAmount = 1 ether;
        vm.startPrank(manager);
        validatorManager.activateValidator(validator);
        validatorManager.setDelegation(address(stakingManager), validator);
        vm.stopPrank();

        vm.deal(user, stakeAmount);
        vm.prank(user);
        stakingManager.stake{value: stakeAmount}();

        // Approve and queue withdrawal
        vm.startPrank(user);
        kHYPE.approve(address(stakingManager), stakeAmount);
        // Store the withdrawalId (should be 0 for first withdrawal)
        uint256 withdrawalId = 0;
        stakingManager.queueWithdrawal(stakeAmount);
        vm.stopPrank();

        // Add ETH to the StakingManager contract to process the withdrawal
        vm.deal(address(stakingManager), stakeAmount);

        vm.prank(manager);
        stakingManager.pauseWithdrawal();

        // Move to after withdrawal delay
        vm.warp(8 days);

        // Get the actual withdrawal request details to use in our event expectation
        StakingManager.WithdrawalRequest memory request = stakingManager.withdrawalRequests(user, withdrawalId);
        uint256 hypeAmount = request.hypeAmount;

        // Confirm withdrawal - use the actual hypeAmount from the request
        vm.prank(user);
        vm.expectEmit(true, true, true, true);
        emit WithdrawalConfirmed(user, withdrawalId, hypeAmount);
        stakingManager.confirmWithdrawal(withdrawalId);

        // Calculate the expected fee (0.1% of stakeAmount)
        uint256 feeRate = stakingManager.unstakeFeeRate();
        uint256 expectedFee = (stakeAmount * feeRate) / stakingManager.BASIS_POINTS();
        uint256 expectedClaimedAmount = stakeAmount - expectedFee;

        assertEq(stakingManager.totalQueuedWithdrawals(), 0);
        assertEq(stakingManager.totalClaimed(), expectedClaimedAmount, "Total claimed should account for fee");
    }
```

This test shows that `confirmWithdrawal` processes the withdrawal despite the pause, emitting the `WithdrawalConfirmed `event and updating balances.

**Recommended Mitigation:** Add the `whenWithdrawalNotPaused` modifier to both `confirmWithdrawal` and `batchConfirmWithdrawals` to enforce withdrawal pause restrictions.

```diff
- function confirmWithdrawal(uint256 withdrawalId) external nonReentrant whenNotPaused {
+ function confirmWithdrawal(uint256 withdrawalId) external nonReentrant whenNotPaused whenWithdrawalNotPaused {
```

```diff
- function batchConfirmWithdrawals(uint256[] calldata withdrawalIds) external nonReentrant whenNotPaused {
+ function batchConfirmWithdrawals(uint256[] calldata withdrawalIds) external nonReentrant whenNotPaused whenWithdrawalNotPaused {
```

### [Low-1] Decimal Mismatch in Exchange Ratio Calculation Leads to Incorrect Pricing

**Description:** 
The `_getExchangeRatio` function determines the conversion rate between HYPE and KHYPE tokens. If no KHYPE tokens have been minted, it defaults to a 1:1 exchange rate (`1e18`). Otherwise, it attempts to compute the ratio based on a derived “total HYPE” amount divided by total KHYPE supply.

However, a decimal mismatch exists between the components of the `totalHYPE` calculation:

`totalStaked` and `totalClaimed` are denominated in 18 decimals

`rewardsAmount` and `slashingAmount`, returned by `validatorManager`, are in 8 decimals

The values are combined without normalization, leading to a serious distortion in the final exchange ratio.

```solidity
/// @notice Total amount slashed across all validators
    uint256 public totalSlashing; // In 8 decimals

/// @notice Total rewards across all validators
    uint256 public totalRewards; // In 8 decimals
```

```solidity
function _getExchangeRatio() internal view returns (uint256) {
        // Calculate total kHYPE supply across all unique tokens
        uint256 totalKHYPESupply = 0;
        uint256 uniqueTokenCount = _uniqueTokens.length();

        // Sum up the supply of each unique token
        for (uint256 i = 0; i < uniqueTokenCount; i++) {
            address tokenAddress = _uniqueTokens.at(i);
            totalKHYPESupply += IERC20(tokenAddress).totalSupply();
        }

        // Return 1:1 ratio when no kHYPE has been minted yet
        if (totalKHYPESupply == 0) {
            return 1e18; // 1:1 ratio with 18 decimals precision
        }

        // Calculate total HYPE (in 8 decimals)
        uint256 rewardsAmount = validatorManager.totalRewards();
        uint256 slashingAmount = validatorManager.totalSlashing();
        uint256 totalHYPE = totalStaked + rewardsAmount - totalClaimed - slashingAmount;

        // Calculate ratio with 18 decimals precision
        return Math.mulDiv(totalHYPE, 1e18, totalKHYPESupply);
    }
```

**Impact:**
This miscalculation will:

1. Inflate or deflate the totalHYPE value dramatically depending on the scale of rewards/slashing

2. Result in incorrect exchange ratios

3. Lead to unfair minting or redeeming of KHYPE tokens, enabling either loss of value for users or unintentional over-minting

4. Be particularly damaging in large-scale staking environments

**Proof of Concept:**
Assume the protocol has the following values:

`totalStaked` = 500e18 (18 decimals)

`totalClaimed` = 200e18 (18 decimals)

`rewardsAmount` = 70e8 (8 decimals)

`slashingAmount` = 40e8 (8 decimals)

totalHYPE = 500e18 + 70e8 - 200e18 - 40e8
          = (500e18 - 200e18) + (70e8 - 40e8)
          = 300e18 + 30e8
          = 300000000000000000000 + 3000000000
          = 300000000000003000000

This result, `300000000000003000000`, is mathematically incorrect because it mixes numbers with different decimal scales (18 and 8). The 30e8 value is not properly scaled and ends up being negligible compared to 300e18.

This is the correct result if decimals are normalized totalHYPE = 300e18 + 30e18 = 330e18


**Recommended Mitigation:**
Normalize the decimals before performing arithmetic operations in `_getExchangeRatio`