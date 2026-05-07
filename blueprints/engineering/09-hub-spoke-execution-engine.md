# Hub-Spoke Execution Engine

> A pattern where a central Router (Hub) owns custody and pool state, while pluggable Engines (Spokes) own only deterministic order-matching logic — engines never hold tokens.

---

## Problem Statement

Decentralized exchanges need multiple execution strategies (TWAP, limit orders, market orders, RFQ). Implementing these in a single monolithic contract creates:

1. **Custody risk multiplication:** Every new execution strategy adds attack surface to the contract holding user funds.
2. **Upgrade coupling:** Upgrading TWAP logic requires touching the same contract that handles limit orders and custody.
3. **Testing complexity:** Each strategy must be tested in combination with every other strategy, creating O(n²) test matrices.

The Hub-Spoke pattern eliminates this by separating custody (Hub) from execution logic (Spokes).

---

## Architecture

```
                          ┌───────────────────┐
                          │  External Caller   │
                          │  (User / Router)   │
                          └─────────┬─────────┘
                                    │
                                    ▼
                    ┌───────────────────────────────┐
                    │           Hub (Router)         │
                    │                                │
                    │  ─ Token custody                │
                    │  ─ Pool state (sqrt price, liq) │
                    │  ─ Engine registry               │
                    │  ─ Access control                 │
                    │  ─ Settlement (token transfers)   │
                    │                                │
                    │  Invariant: ΣTokenIn = ΣTokenOut │
                    │            (across all engines)  │
                    └────┬────────────┬───────────┬──┘
                         │            │           │
               ┌─────────▼──┐  ┌─────▼────┐  ┌───▼──────┐
               │  Engine A   │  │ Engine B  │  │ Engine C  │
               │  (TWAP)     │  │ (Limit)   │  │ (RFQ)     │
               │             │  │           │  │           │
               │  ─ Order    │  │ ─ Order   │  │ ─ Quote   │
               │    matching │  │   book    │  │   matching│
               │  ─ Time     │  │ ─ Price   │  │ ─ Maker   │
               │    decay    │  │   checks  │  │   registry│
               │  ─ Discount │  │ ─ Fill    │  │ ─ Signature│
               │    curves   │  │   logic   │  │   verify  │
               │             │  │           │  │           │
               │  ZERO tokens│  │ ZERO tok. │  │ ZERO tok. │
               └─────────────┘  └───────────┘  └───────────┘
```

---

## Hub: Custody + Pool State

The Hub owns tokens and pool state. It exposes a narrow interface to registered engines.

```solidity
contract Router {
    // Pool state
    mapping(bytes32 => PoolState) public pools;  // poolId → state

    // Engine registry — owner-controlled
    mapping(address => bool) public registeredEngines;
    address public owner;

    // Custody — pool token balances
    // (Managed via external pool manager or internal storage)

    // ── Engine Management ──

    function registerEngine(address engine) external onlyOwner {
        require(engine != address(0));
        registeredEngines[engine] = true;
        emit EngineRegistered(engine);
    }

    modifier onlyEngine() {
        require(registeredEngines[msg.sender], "not registered engine");
        _;
    }

    // ── Pool Initialization ──

    function initializePool(
        bytes32 poolId,
        address token0,
        address token1,
        uint160 initialSqrtPriceX96,
        int24 tickSpacing
    ) external returns (bytes32) {
        require(pools[poolId].initialized == false, "already initialized");
        pools[poolId] = PoolState({
            initialized: true,
            sqrtPriceX96: initialSqrtPriceX96,
            tick: computeTick(initialSqrtPriceX96),
            liquidity: 0,
            token0: token0,
            token1: token1,
            // ...
        });
        return poolId;
    }

    // ── Spot Price Oracle ──

    function getSpotPrice(bytes32 poolId) external view returns (uint256) {
        PoolState memory pool = pools[poolId];
        require(pool.initialized, "pool not initialized");
        return deriveSpotPrice(pool.sqrtPriceX96);
    }

    // ── Settlement ──
    // Only engines can request settlement

    function settle(
        bytes32 poolId,
        address recipient,
        int256 amount0,
        int256 amount1
    ) external onlyEngine {
        // Transfer tokens based on engine's computed amounts
        if (amount0 > 0) token0.safeTransfer(recipient, uint256(amount0));
        if (amount1 > 0) token1.safeTransfer(recipient, uint256(amount1));
        // Collect tokens owed
        if (amount0 < 0) token0.safeTransferFrom(recipient, address(this), uint256(-amount0));
        if (amount1 < 0) token1.safeTransferFrom(recipient, address(this), uint256(-amount1));
    }
}
```

---

## Spoke: Pure Execution Logic

Engines contain only order-matching and pricing logic. They compute what should happen, then tell the Hub to execute settlements.

```solidity
contract TwapEngine {
    Router public immutable router;
    uint32 public immutable twapInterval;
    uint16 public immutable maxDiscountBps;

    // Order storage
    mapping(bytes32 => Order) public orders;

    struct Order {
        bytes32 poolId;
        address owner;
        uint256 amountTotal;
        uint256 amountFilled;
        uint64 startTimestamp;
        uint64 endTimestamp;
        bool zeroForOne;
    }

    // ── Submit Order ──

    function submitOrder(
        bytes32 poolId,
        uint256 amount,
        uint32 duration,
        bool zeroForOne
    ) external returns (bytes32 orderId) {
        orderId = keccak256(abi.encode(poolId, msg.sender, block.timestamp));
        orders[orderId] = Order({
            poolId: poolId,
            owner: msg.sender,
            amountTotal: amount,
            amountFilled: 0,
            startTimestamp: uint64(block.timestamp),
            endTimestamp: uint64(block.timestamp + duration),
            zeroForOne: zeroForOne,
        });
        emit OrderSubmitted(orderId, poolId, msg.sender, amount, duration);
    }

    // ── Execute (called by keepers or users) ──

    function executeOrder(bytes32 orderId) external {
        Order storage order = orders[orderId];
        require(order.amountFilled < order.amountTotal, "fully filled");

        // Compute fill amount based on time elapsed
        uint256 elapsed = block.timestamp - order.startTimestamp;
        uint256 totalDuration = order.endTimestamp - order.startTimestamp;
        uint256 expectedFilled = order.amountTotal * elapsed / totalDuration;
        uint256 fillable = expectedFilled - order.amountFilled;

        if (fillable == 0) return;

        // Compute price with time-weighted discount
        uint256 spotPrice = router.getSpotPrice(order.poolId);
        uint256 discount = computeDiscount(elapsed, totalDuration);
        uint256 executionPrice = applyDiscount(spotPrice, discount, order.zeroForOne);

        // Compute settlement amounts
        (int256 amount0, int256 amount1) = computeSettlement(
            fillable, executionPrice, order.zeroForOne
        );

        // Engine does NOT hold tokens — tells Hub to settle
        router.settle(order.poolId, order.owner, amount0, amount1);

        order.amountFilled += fillable;
        emit OrderFilled(orderId, fillable, executionPrice);
    }
}
```

**Critical:** The engine computes amounts and calls `router.settle()`. It never receives or holds tokens. The custody invariant is maintained entirely in the Hub.

---

## Engine Registration Protocol

```
1. Deploy Engine (constructor references Router)
2. Owner calls Router.registerEngine(engine)
3. Owner transfers Router ownership to Factory/DAO
4. Engine can now call Router.settle()
```

```solidity
// Deployment script
engine = new TwapEngine(router, interval, maxDiscount, discountRate);
router.registerEngine(address(engine));
router.transferOwnership(factory);  // Lock: no more engine additions without governance
```

**Ownership transfer after registration** prevents unauthorized engine addition post-deployment.

---

## Lens Contracts (Read-Only Views)

Complex read queries are delegated to Lens contracts — separate from execution:

```solidity
contract EngineLens {
    TwapEngine public immutable engine;
    Router public immutable router;

    function getOrderDetails(bytes32 orderId) external view returns (
        uint256 fillPct,
        uint256 remainingAmount,
        uint256 currentDiscount,
        uint256 estimatedCompletion
    ) {
        TwapEngine.Order memory order = engine.orders(orderId);
        uint256 elapsed = block.timestamp - order.startTimestamp;
        uint256 duration = order.endTimestamp - order.startTimestamp;

        fillPct = order.amountFilled * 100 / order.amountTotal;
        remainingAmount = order.amountTotal - order.amountFilled;
        currentDiscount = engine.computeDiscount(elapsed, duration);
        estimatedCompletion = order.endTimestamp;
    }
}
```

**Why separate:** Lens functions may use complex loops and aggregations that are expensive or risky to include in execution contracts. Keeping them separate ensures execution contracts remain minimal.

---

## Custody Invariant

```
∀ settlement:
    ΣTokenIn(across all engines) = ΣTokenOut(across all engines)
```

The Hub enforces this by:
1. Only registered engines can call `settle()`
2. `settle()` transfers exact amounts computed by the engine
3. If the Hub's balance is insufficient, the transfer reverts (Solidity's built-in check)

No engine can drain more tokens than the Hub holds, and no engine can mint tokens — it can only request transfers from existing balances.

---

## Testing Pattern

```
Hub ←── MockEngine (for Hub tests)
   └── RealEngine ←── MockHub (for Engine tests)

# Integration test
Hub + RealEngine (HubSpokeIntegration.t.sol)
```

Each component is tested independently:
- **Hub tests** use a mock engine to verify custody, registration, and settlement
- **Engine tests** use a mock hub to verify order logic, pricing, and fill computation
- **Integration tests** verify the full flow end-to-end

```solidity
// Hub unit test with mock engine
function test_settleOnlyRegisteredEngine() public {
    vm.prank(unregisteredAddress);
    vm.expectRevert("not registered engine");
    router.settle(poolId, user, 100, -100);
}

// Engine unit test with mock hub
function test_twapFillProgressesWithTime() public {
    bytes32 orderId = engine.submitOrder(poolId, 1000, 3600, true);
    vm.warp(block.timestamp + 1800); // 50% elapsed
    engine.executeOrder(orderId);
    assertEq(engine.orders(orderId).amountFilled, 500);
}
```

---

## Invariants

1. **Engines never hold tokens.** Not at construction, not during execution, not at rest.
2. **Only registered engines can call `settle()`.** Registry is locked after ownership transfer.
3. **The Hub does not import engine interfaces.** It only knows about `onlyEngine` and `settle()`. Engine logic is invisible to the Hub.
4. **Engines are immutable references to the Hub.** `Router public immutable router` — an engine cannot be redirected to a different Hub.
5. **Lens contracts are read-only.** They cannot call `settle()` or modify state.
6. **Pool initialization is idempotent.** Same pool ID → revert. No double-initialization.

---

## When To Use

✅ **Good fit:**
- DEX systems with multiple execution strategies (TWAP, limit, market, RFQ)
- Protocols where custody risk must be minimized per new feature
- Systems requiring independently upgradeable execution modules
- Protocols with keeper-driven execution (engines expose execute functions)

❌ **Over-engineered for:**
- Single-strategy AMMs (Uniswap-style constant product)
- Protocols where all execution shares identical logic
- Systems without external keeper/bot infrastructure
