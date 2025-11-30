<common_workflows>
 
1. **Fuzz Testing Workflow**:
```solidity
// Use appropriate parameter types and bounds
function testFuzz_Deposit(uint96 amount, uint256 actorSeed) public {
    // Bound inputs to valid ranges
    amount = uint96(bound(amount, 1, type(uint96).max));
    address actor = actors[bound(actorSeed, 0, actors.length - 1)];
 
    // Use assumptions to exclude invalid cases
    vm.assume(amount > 0.1 ether);
    vm.assume(actor != address(0));
 
    // Setup state
    vm.startPrank(actor);
    deal(address(token), actor, amount);
 
    // Execute and verify properties
    uint256 sharesBefore = vault.balanceOf(actor);
    vault.deposit(amount, actor);
    uint256 sharesAfter = vault.balanceOf(actor);
 
    // Property assertions
    assertGt(sharesAfter, sharesBefore, "Shares should increase");
    assertEq(vault.totalAssets(), amount, "Total assets should equal deposit");
 
    vm.stopPrank();
}
 
// Use fixtures for edge cases
uint256[] public amountFixtures = [0, 1, type(uint256).max - 1];
function testFuzz_WithFixtures(uint256 fixtureIndex) public {
    uint256 amount = amountFixtures[bound(fixtureIndex, 0, amountFixtures.length - 1)];
    // Test with specific edge case values
}
```
 
2. **Invariant Testing with Handlers**:
```solidity
// Handler contract for bounded invariant testing
contract VaultHandler {
    Vault public vault;
    IERC20 public asset;
 
    // Ghost variables for tracking state
    uint256 public ghost_depositSum;
    uint256 public ghost_withdrawSum;
    mapping(address => uint256) public ghost_userDeposits;
 
    // Actor management
    address[] public actors;
    address internal currentActor;
 
    modifier useActor(uint256 actorSeed) {
        currentActor = actors[bound(actorSeed, 0, actors.length - 1)];
        vm.startPrank(currentActor);
        _;
        vm.stopPrank();
    }
 
    constructor(Vault _vault, IERC20 _asset) {
        vault = _vault;
        asset = _asset;
        // Initialize actors
        for (uint i = 0; i < 5; i++) {
            actors.push(makeAddr(string(abi.encode("actor", i))));
        }
    }
 
    function deposit(uint256 assets, uint256 actorSeed) external useActor(actorSeed) {
        // Bound inputs
        assets = bound(assets, 0, 1e30);
 
        // Setup
        deal(address(asset), currentActor, assets);
        asset.approve(address(vault), assets);
 
        // Pre-state
        uint256 sharesBefore = vault.balanceOf(currentActor);
 
        // Action
        uint256 shares = vault.deposit(assets, currentActor);
 
        // Post-state assertions
        assertEq(vault.balanceOf(currentActor), sharesBefore + shares);
 
        // Update ghost variables
        ghost_depositSum += assets;
        ghost_userDeposits[currentActor] += assets;
    }
 
    function withdraw(uint256 shares, uint256 actorSeed) external useActor(actorSeed) {
        shares = bound(shares, 0, vault.balanceOf(currentActor));
 
        if (shares == 0) return;
 
        uint256 assetsBefore = asset.balanceOf(currentActor);
        uint256 assets = vault.redeem(shares, currentActor, currentActor);
 
        assertEq(asset.balanceOf(currentActor), assetsBefore + assets);
 
        ghost_withdrawSum += assets;
    }
}
 
// Invariant test contract
contract VaultInvariantTest is Test {
    Vault vault;
    MockERC20 asset;
    VaultHandler handler;
 
    function setUp() external {
        asset = new MockERC20();
        vault = new Vault(asset);
        handler = new VaultHandler(vault, asset);
 
        targetContract(address(handler));
    }
 
    // Core invariants
    function invariant_totalSupplyEqualsShares() external {
        assertEq(vault.totalSupply(), vault.totalShares());
    }
 
    function invariant_assetsGreaterThanSupply() external {
        assertGe(vault.totalAssets(), vault.totalSupply());
    }
 
    function invariant_ghostVariablesConsistent() external {
        assertGe(handler.ghost_depositSum(), handler.ghost_withdrawSum());
    }
}
```
 
3. **Deployment Script with Verification**:
```solidity
// SPDX-License-Identifier: MIT
pragma solidity ^0.8.20;
 
import {Script, console} from "forge-std/Script.sol";
import {MyContract} from "src/MyContract.sol";
 
contract DeployScript is Script {
    function run() public {
        // Load deployment parameters
        uint256 deployerPrivateKey = vm.envUint("PRIVATE_KEY");
        address owner = vm.envAddress("OWNER");
 
        vm.startBroadcast(deployerPrivateKey);
 
        // Deploy with constructor parameters
        MyContract myContract = new MyContract(owner);
 
        // Post-deployment configuration
        myContract.initialize();
 
        // Log deployment info
        console.log("MyContract deployed to:", address(myContract));
        console.log("Deployer:", vm.addr(deployerPrivateKey));
        console.log("Owner:", owner);
 
        vm.stopBroadcast();
 
        // Verify deployment
        require(myContract.owner() == owner, "Owner not set correctly");
    }
}
 
// Deployment commands:
// forge script script/Deploy.s.sol --rpc-url sepolia --broadcast --verify -vvvv --interactives 1
// forge script script/Deploy.s.sol --rpc-url sepolia --broadcast --verify --resume  # Resume failed
```
 
4. **Forge Lint Workflow**:
```bash
# Basic linting
forge lint
 
# Filter by severity
forge lint --severity high --severity medium
 
# JSON output for CI/CD
forge lint --json > lint-results.json
 
# Lint specific directories
forge lint src/contracts/ test/
 
# Configuration in foundry.toml to exclude specific lints
[lint]
exclude_lints = ["divide-before-multiply"]  # Only when justified
```
 
5. **EIP-712 Implementation and Testing**:
```solidity
// EIP-712 implementation example
contract EIP712Example {
    bytes32 private constant DOMAIN_TYPEHASH =
        keccak256("EIP712Domain(string name,string version,uint256 chainId,address verifyingContract)");
 
    bytes32 private constant PERMIT_TYPEHASH =
        keccak256("Permit(address owner,address spender,uint256 value,uint256 nonce,uint256 deadline)");
 
    function _hashTypedDataV4(bytes32 structHash) internal view returns (bytes32) {
        return ECDSA.toTypedDataHash(_domainSeparatorV4(), structHash);
    }
}
 
// EIP-712 testing with cheatcodes
contract EIP712Test is Test {
    function test_EIP712TypeHash() public {
        bytes32 expected = vm.eip712HashType("Permit(address owner,address spender,uint256 value,uint256 nonce,uint256 deadline)");
        assertEq(PERMIT_TYPEHASH, expected, "Type hash mismatch");
    }
 
    function test_EIP712StructHash() public {
        Permit memory permit = Permit({
            owner: address(1),
            spender: address(2),
            value: 100,
            nonce: 0,
            deadline: block.timestamp + 1 hours
        });
 
        bytes32 structHash = vm.eip712HashStruct("Permit", abi.encode(permit));
        bytes32 expected = keccak256(abi.encode(PERMIT_TYPEHASH, permit.owner, permit.spender, permit.value, permit.nonce, permit.deadline));
        assertEq(structHash, expected, "Struct hash mismatch");
    }
}
 
// Generate type definitions
// forge eip712 --contract MyContract
```
 
6. **Dynamic Test Linking Setup**:
```toml
# Add to foundry.toml for 10x+ compilation speedup
[profile.default]
dynamic_test_linking = true
 
# Or use flag
# forge build --dynamic-test-linking
# forge test --dynamic-test-linking
```
 
</common_workflows>