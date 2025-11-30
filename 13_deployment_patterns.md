<deployment_patterns>
Complete Deployment Workflow:
 
1. **Environment Setup**:
```bash
# .env file
SEPOLIA_RPC_URL=https://sepolia.infura.io/v3/YOUR_KEY
ETHERSCAN_API_KEY=YOUR_ETHERSCAN_KEY
PRIVATE_KEY=0x...  # Or use --interactives 1
 
# foundry.toml
[rpc_endpoints]
sepolia = "${SEPOLIA_RPC_URL}"
 
[etherscan]
sepolia = { key = "${ETHERSCAN_API_KEY}" }
```
 
2. **Deployment Script Pattern**:
```solidity
contract DeployScript is Script {
    function run() public {
        uint256 deployerPrivateKey = vm.envUint("PRIVATE_KEY");
 
        vm.startBroadcast(deployerPrivateKey);
 
        // Deploy contracts in dependency order
        Token token = new Token();
        Vault vault = new Vault(token);
 
        // Configure contracts
        token.grantRole(token.MINTER_ROLE(), address(vault));
 
        vm.stopBroadcast();
 
        // Log important addresses
        console.log("Token:", address(token));
        console.log("Vault:", address(vault));
    }
}
```
 
3. **Deployment Commands**:
```bash
# Simulate locally
forge script script/Deploy.s.sol
 
# Deploy to testnet with verification
forge script script/Deploy.s.sol \
  --rpc-url sepolia \
  --broadcast \
  --verify \
  -vvvv \
  --interactives 1
 
# Resume failed deployment
forge script script/Deploy.s.sol \
  --rpc-url sepolia \
  --resume
 
# Mainnet deployment (extra caution)
forge script script/Deploy.s.sol \
  --rpc-url mainnet \
  --broadcast \
  --verify \
  --gas-estimate-multiplier 120 \
  --interactives 1
```
</deployment_patterns>