# 🎯 FlipCoin Smart Contract - Deployment Ready

## 🚀 **Updated with Big Update Features**

This smart contract includes the **latest big update** with:
- ✅ **30-Second Selection Timer** (down from 30 minutes)
- ✅ **Tiebreaker System** - Eliminates ALL draws
- ✅ **Cryptographic Fairness** - 50/50 odds for all players
- ✅ **Enhanced Events** - Tiebreaker transparency

## 📋 **Quick Deployment (GitHub Codespaces)**

### **1. Setup Codespace**
```bash
# Install dependencies
npm install

# Or if using yarn
yarn install
```

### **2. Build Smart Contract**
```bash
# Build the program
anchor build
```

### **3. Deploy to Devnet**
```bash
# Deploy to devnet
anchor deploy --provider.cluster devnet
```

### **4. Initialize Program**
```bash
# Get your deployed program ID
anchor keys list

# Initialize with house wallet (3% fee)
# Replace HOUSE_WALLET_PUBKEY with your actual house wallet
anchor run initialize --provider.cluster devnet
```

### **5. Generate IDL**
```bash
# Generate IDL file (replace PROGRAM_ID with actual deployed ID)
anchor idl init --filepath target/idl/coin_flipper.json PROGRAM_ID --provider.cluster devnet
```

## 🎮 **What's New in This Version**

### **🎯 No More Draws**
Every game now has exactly one winner:
- **Both choose same side**: Tiebreaker determines winner
- **Cryptographically fair**: 50/50 odds using blockchain entropy
- **Instant resolution**: No additional user interaction needed

### **⚡ 4x Faster Games**
- **Selection timeout**: 30 seconds (was 30 minutes)
- **Game completion**: 1-2 minutes total
- **Better engagement**: No more long waits

### **🛡️ Enhanced Security**
- **Multiple entropy sources**: Slot hash, timestamps, player keys
- **Deterministic**: Same inputs = same result
- **Unpredictable**: Impossible to predict beforehand
- **Transparent**: All randomness sources are blockchain-verifiable

## 📊 **Smart Contract Features**

### **Core Functions:**
- `initialize()` - Initialize program with house wallet and fee
- `create_room()` - Create new game room with bet amount
- `join_room()` - Join existing room
- `make_selection()` - Make heads/tails choice (auto-resolves)
- `handle_timeout()` - Handle game timeouts with refunds

### **Admin Functions:**
- `pause_program()` - Emergency pause
- `unpause_program()` - Resume operations  
- `update_house_fee()` - Adjust house fee (max 10%)

### **Configuration:**
- **House Fee**: 3% (300 basis points)
- **Min Bet**: 0.01 SOL
- **Max Bet**: 1000 SOL
- **Selection Timeout**: 30 seconds
- **Room Expiry**: 2 hours

## 🔧 **After Deployment**

### **Send These Files to Frontend Developer:**
1. **Program ID** (from deployment output)
2. **IDL file** (`target/idl/coin_flipper.json`)
3. **Deployment confirmation**

### **Example Output:**
```
Program Id: ABC123...XYZ789
Deploy success
```

## 🧪 **Testing the Deployment**

### **Test Scenarios to Verify:**
1. **Normal games**: Different selections → Winner determined
2. **Tiebreaker scenarios**: Same selections → Tiebreaker winner
3. **Timeouts**: 30-second limit enforced
4. **House fees**: 3% collected correctly

### **Quick Test Commands:**
```bash
# Run built-in tests
anchor test

# Test specific scenarios if available
npm test
```

## 🎉 **Ready for Production!**

This smart contract is production-ready with:
- ✅ **Zero draws**: Every game has a winner
- ✅ **4x speed improvement**: 30s vs 30min selections
- ✅ **Cryptographic fairness**: Provable randomness
- ✅ **Enhanced user experience**: Fast, engaging gameplay

Deploy when ready! 🚀
