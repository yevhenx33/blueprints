# Accounting-Custody Separation In Smart Contracts

> A pattern where protocol-level debt/state accounting is physically separated from user-level asset custody, enabling modular risk systems and independently auditable surfaces.

---

## Problem Statement

Monolithic smart contracts that mix accounting (who owes what) with custody (who holds what) create three failure modes:

1. **Re-entrancy surface:** Custody operations (token transfers) and accounting updates (debt tracking) in the same call path create classic re-entrancy vectors.
2. **Audit complexity:** A single contract handling both debt state and token custody requires auditors to reason about both simultaneously. The interaction surface is `O(accounting × custody)`.
3. **Upgrade rigidity:** Changing how custody works (new collateral types, wrapper tokens) requires modifying the accounting contract.

The Accounting-Custody Separation pattern splits these into two layers with a narrow interface.

---

## Architecture

```
                    ┌──────────────────────────┐
                    │    Accounting Layer       │
                    │    (Core + Factory)       │
                    │                           │
                    │  ─ Market registration     │
                    │  ─ Debt tracking           │
                    │  ─ Risk parameter storage  │
                    │  ─ Entity state machine    │
                    │  ─ Oracle price feeds      │
                    │                           │
                    │  NO token transfers       │
                    │  NO user balances         │
                    │  NO external calls        │
                    └───────────┬──────────────┘
                                │
                    isValidEntity(), getEntityState()
                    riskParams(), oraclePrices()
                                │
                                ▼
                    ┌──────────────────────────┐
                    │    Custody Layer          │
                    │    (Account + Modules)    │
                    │                           │
                    │  ─ Token custody           │
                    │  ─ Position management     │
                    │  ─ Execution modules       │
                    │  ─ Liquidation handling     │
                    │  ─ Collateral wrappers      │
                    │                           │
                    │  Reads from Accounting    │
                    │  Holds user assets        │
                    │  Executes token transfers │
                    └──────────────────────────┘
```

---

## Layer 1: Accounting (Core)

The accounting layer is a state-only contract. It knows about entities, their parameters, and their aggregate debt — but never touches tokens.

```solidity
contract Core {
    // Entity registry
    mapping(bytes32 => bool) public isValidEntity;
    mapping(bytes32 => EntityState) public entityState;

    // Aggregate debt tracking
    mapping(bytes32 => uint128) public totalDebt;
    mapping(bytes32 => uint128) public debtCap;

    // Risk parameters (set at entity creation)
    mapping(bytes32 => RiskParams) public riskParams;

    // Oracle references
    mapping(bytes32 => address) public rateOracle;
    mapping(bytes32 => address) public spotOracle;

    // Entity creation — only the factory can call
    function registerEntity(bytes32 entityId, RiskParams calldata params)
        external onlyFactory {
        require(!isValidEntity[entityId], "already registered");
        isValidEntity[entityId] = true;
        riskParams[entityId] = params;
        entityState[entityId] = EntityState.Active;
    }

    // Read-only by custody layer
    function getEntityAddresses(bytes32 entityId)
        external view returns (EntityAddresses memory) { ... }
}
```

**Key constraint:** Core has no `payable` functions, no token interfaces, no `safeTransfer` calls. It is pure state management.

### Entity ID Derivation

```solidity
bytes32 entityId = keccak256(abi.encode(
    collateralToken,
    underlyingToken,
    underlyingPool
));
```

Entity IDs are deterministic — derived from the entity's token tuple. This means:
- No registry lookups needed to find an entity
- Uniqueness is guaranteed by the hash
- Off-chain systems can compute entity IDs independently

---

## Layer 2: Custody (Account)

The custody layer holds user assets and executes operations by reading parameters from the accounting layer.

```solidity
contract Account {
    // Per-user custody
    mapping(address => uint256) public collateralBalance;
    mapping(address => uint256) public positionBalance;
    mapping(address => uint256) public debtPrincipal;

    // Module injection (set at construction)
    address public immutable executionModuleA;
    address public immutable executionModuleB;

    constructor(address _moduleA, address _moduleB, address _nftManager) {
        executionModuleA = _moduleA;
        executionModuleB = _moduleB;
    }

    function deposit(uint256 amount) external {
        // Transfer tokens INTO this contract
        IERC20(collateral).safeTransferFrom(msg.sender, address(this), amount);
        collateralBalance[msg.sender] += amount;
    }

    function openPosition(bytes calldata params) external {
        // Read risk params from accounting layer
        RiskParams memory risk = core.riskParams(entityId);

        // Validate against risk limits
        require(
            collateralRatio(msg.sender) >= risk.minColRatio,
            "below minimum collateral ratio"
        );

        // Delegate execution to module
        (bool ok, ) = executionModuleA.delegatecall(
            abi.encodeCall(IExecutionModule.execute, params)
        );
        require(ok, "execution failed");
    }
}
```

---

## Factory Pattern: Linking Layers

The factory creates entities in the accounting layer and spawns custody contracts in a single atomic transaction:

```
Factory.createEntity(params)
  │
  ├── 1. Compute entityId = keccak(collateral, underlying, pool)
  ├── 2. Core.registerEntity(entityId, riskParams)
  ├── 3. Deploy AccountFactory (Clone proxy)
  ├── 4. Deploy PositionToken (ERC20)
  ├── 5. Oracle.registerEntity(entityId, ...)
  ├── 6. Router.initializePool(entityId, ...)
  └── 7. Return (entityId, accountFactory)
```

```solidity
contract EntityFactory {
    function createEntity(CreateParams calldata params)
        external returns (bytes32 entityId, address accountFactory)
    {
        entityId = keccak256(abi.encode(
            params.collateralToken,
            params.underlyingToken,
            params.underlyingPool
        ));

        // Register in accounting layer
        core.registerEntity(entityId, RiskParams({
            minColRatio: params.minColRatio,
            maintenanceMargin: params.maintenanceMargin,
            liquidationCloseFactor: params.liquidationCloseFactor
        }));

        // Spawn custody infrastructure
        address positionToken = _deployPositionToken(entityId, params);
        accountFactory = _deployAccountFactory(entityId, positionToken);

        emit EntityCreated(entityId, accountFactory, positionToken);
    }
}
```

---

## Module Injection

Custody contracts accept execution modules at construction time. This makes the custody layer protocol-agnostic — swap execution, TWAP logic, and limit orders are all separate modules.

```
Account
  ├── ExecutionModuleA (e.g., AMM swap)
  ├── ExecutionModuleB (e.g., TWAP order)
  └── NFTPositionManager (e.g., LP positions)
```

Modules are called via `delegatecall`, sharing the Account's storage context but using the module's logic. This means:
- Modules can be upgraded without redeploying accounts
- Different entity types can use different module combinations
- Modules are independently auditable

---

## Security Properties

### 1. Accounting → Custody: Read-Only

The custody layer reads from the accounting layer (`core.riskParams()`, `core.isValidEntity()`). It never writes to it. The accounting layer has no knowledge of custody contracts — it doesn't import their interfaces.

### 2. No Token Operations in Core

```solidity
// Core contract has NO:
// - IERC20 imports
// - safeTransfer calls
// - payable functions
// - receive() / fallback()
```

This makes re-entrancy through token transfers physically impossible in the accounting layer.

### 3. Deterministic Entity IDs

Entity IDs are computed, not assigned. This means:
- No front-running of entity creation (same inputs → same ID)
- Off-chain indexers can independently verify entity IDs
- Entity existence is verifiable without on-chain queries

### 4. Factory Atomicity

Entity creation (accounting + custody + oracle + pool) happens in a single transaction. If any step fails, the entire creation reverts. No orphaned accounting entries without custody contracts.

---

## Audit Surface Reduction

| Concern | Monolithic | Separated |
|---------|-----------|-----------|
| Re-entrancy in debt tracking | Must analyze all token calls | Core has zero token calls |
| Oracle manipulation | Oracle + custody in same contract | Oracle reads are in Core only |
| Token custody bugs | Mixed with debt logic | Isolated in Account + Modules |
| Module upgrade risk | Full contract redeploy | Module-only swap |
| Audit line count | N (everything) | N/3 per layer |

---

## Invariants

1. **Core never holds or transfers tokens.** Pure state management.
2. **Custody always reads risk params from Core.** No hardcoded duplicates.
3. **Entity IDs are deterministic hashes.** `keccak(collateral, underlying, pool)`.
4. **Factory creates both layers atomically.** No orphaned state.
5. **Modules are injected at construction.** No runtime module swaps without factory involvement.
6. **Ownership transfer follows Create → Wire → Transfer pattern.** Factory creates oracle/router, wires them to the entity, then transfers ownership to Core.

---

## When To Use

✅ **Good fit:**
- DeFi protocols with user-specific accounts (margin, vaults, strategies)
- Systems where accounting rules are shared but custody varies by entity type
- Contracts with modular execution strategies (swap, limit, TWAP)
- Protocols expecting formal security audits (reduced per-layer surface)

❌ **Over-engineered for:**
- Simple token vaults (single deposit/withdraw)
- Protocols without user-specific accounting (AMMs, simple pools)
- Prototyping / hackathon code where speed matters more than auditability
