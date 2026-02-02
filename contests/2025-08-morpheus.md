## Morpheus
[Contest details](https://code4rena.com/audits/2025-08-morpheus)

### [Low-01] Single `allowedPriceUpdateDelay` causes stale price acceptance across feeds with different heartbeats

**Summary**

`ChainLinkDataConsumer` uses a single global `allowedPriceUpdateDelay` to validate freshness for **all** Chainlink feeds. Because different feeds have different heartbeat/update frequencies, a single delay cannot correctly enforce freshness across all feeds. If configured to support slower feeds, faster feeds can become stale yet still pass validation; if configured for faster feeds, slower feeds may be incorrectly rejected.

**Finding Description**

Different Chainlink price feeds update at different rates (heartbeats). For example, some feeds update around ~1 hour, while others may update less frequently (e.g., many hours). The `ChainLinkDataConsumer` contract does not account for these per-feed differences and instead validates freshness using a single `allowedPriceUpdateDelay` parameter.

The issue occurs in `getChainLinkDataFeedLatestAnswer`:

```solidity
if (block.timestamp < updatedAt_ || block.timestamp - updatedAt_ > allowedPriceUpdateDelay) {
    return 0;
}
````

Because `allowedPriceUpdateDelay` is shared across all feeds:

* If set large enough to accommodate a slower feed, a faster feed can be **stale relative to its heartbeat** but still accepted.
* If set small enough for a faster feed, a slower feed may be **incorrectly rejected**, causing disruption.

This violates the assumption that each price feed’s staleness should be evaluated relative to its own expected update interval.

**Attack Scenario**

Assume the protocol uses multiple feeds with different heartbeats:

* Feed A (fast): intended freshness ~1 hour
* Feed B (slow): intended freshness much longer

To support Feed B, the protocol sets `allowedPriceUpdateDelay` to a large value.

1. Feed A updates at time `t0`.
2. Market moves significantly after `t0`, but Feed A has not updated again.
3. At `t0 + 2 hours`, Feed A is stale relative to its intended heartbeat.
4. The protocol still accepts Feed A’s stale price because `block.timestamp - updatedAt_ <= allowedPriceUpdateDelay`.
5. Any downstream calculation relying on this stale price (e.g., reward distribution in `Distributor`) can become incorrect and may be exploitable when prices move significantly.

**Recommendation**

Implement per-feed heartbeat intervals instead of a single global delay. One approach is to store a heartbeat per path/feed and validate staleness using that heartbeat:

```solidity
mapping(bytes32 => uint64) public feedHeartbeats;

function setFeedHeartbeat(string calldata path_, uint64 heartbeat_) external onlyOwner {
    feedHeartbeats[getPathId(path_)] = heartbeat_;
}

function getChainLinkDataFeedLatestAnswer(bytes32 pathId_) external view returns (uint256) {
    address[] memory dataFeeds_ = dataFeeds[pathId_];
    uint64 feedHeartbeat = feedHeartbeats[pathId_];
    require(feedHeartbeat > 0, "CLDC: heartbeat not set");

    // ... existing code ...

    if (block.timestamp < updatedAt_ || block.timestamp - updatedAt_ > feedHeartbeat) {
        return 0;
    }

    // ... rest of function ...
}
```

This ensures each feed is evaluated against its appropriate heartbeat, preventing stale fast-feed prices from being accepted and avoiding unnecessary rejection of slow feeds.