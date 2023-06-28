# Creating a local Subtensor Node and Subnetwork

## Linux all steps.

### Step 1: Install Rust
```bash
sudo apt-get update 
sudo apt install build-essential
sudo apt-get install clang
sudo apt-get install curl 
sudo apt-get install git 
sudo apt-get install make
sudo apt install --assume-yes git clang curl libssl-dev protobuf-compiler
sudo apt install --assume-yes git clang curl libssl-dev llvm libudev-dev make protobuf-compiler
rustup default stable
rustup update
rustup target add wasm32-unknown-unknown
rustup toolchain install nightly
rustup target add --toolchain nightly wasm32-unknown-unknown
```

### Step 2: Install Subtensor
````bash
git clone https://github.com/opentensor/subtensor.git
cd subtensor
cargo build --release
```

### Step 3: Run Chain
```bash
./scripts/localnet.sh
```

### Step 4: Visit Frontend.
1. From the same machine running the chain, navigate to https://polkadot.js.org/apps
2. Select the drop down from the **top left corner**, which will open the networks Parachain's tab.
3. Unfold "Development" and enter the custom endpoint: ws://127.0.0.1:9947/


## MacOS all steps.

### Step 1: Install Rust
```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/master/install.sh)"
brew update
brew install cmake
brew install openssl
brew install protobuf
curl --proto '=https' --tlsv1.2 -sSf https://sh.rustup.rs | sh
source ~/.cargo/env
rustup default stable
rustup update
rustup target add wasm32-unknown-unknown
rustup toolchain install nightly
rustup target add --toolchain nightly wasm32-unknown-unknown
```

### Step 2: Install Subtensor
```bash
git clone https://github.com/opentensor/subtensor.git
cd subtensor
cargo build --release
```

### Step 3: Run Chain
```bash
./scripts/localnet.sh
```

### Step 4: Visit Frontend.
1. From the same machine running the chain, navigate to https://polkadot.js.org/apps
2. Select the drop down from the **top left corner**, which will open the networks Parachain's tab.
3. Unfold "Development" and enter the custom endpoint: ws://127.0.0.1:9947/