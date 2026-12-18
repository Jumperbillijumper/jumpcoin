# Jumpcoin Core

[![Jumpcoin Core CI](https://github.com/Jumperbillijumper/jumpcoin/actions/workflows/ci.yml/badge.svg)](https://github.com/Jumperbillijumper/jumpcoin/actions/workflows/ci.yml)

Community Cryptocurrency from Jumperbillijumper on YouTube.

## Technical Specifications

- **Coin Name:** Jumpcoin
- **Ticker:** JUMP
- **Premine:** 0%
- **Max Coin Supply:** No max supply, with TX fee burn
- **Block Reward:** 2 JUMP (0.4 JUMP Dev Donation)
- **Block Time:** 60 seconds
- **Algorithm / Consensus:** Scrypt; Pure PoS after PoW phase (block 500)
- **RPC Port:** `31240`
- **P2P Port:** `31242`

## Links

- **Block Explorer:** https://explorer.jumpcoin.net
- **Security Policy:** [SECURITY.md](SECURITY.md)

## Building on Ubuntu 22.04

### 1. Install Dependencies (Daemon & CLI)

```bash
sudo apt-get update
sudo apt-get install -y \
  build-essential libtool autotools-dev automake pkg-config \
  libssl-dev libevent-dev bsdmainutils libboost-all-dev libdb++-dev
```

For the Qt5 Desktop Wallet (`jumpcoin-qt`), also install:

```bash
sudo apt-get install -y \
  libqt5gui5 libqt5core5a libqt5dbus5 qttools5-dev qttools5-dev-tools \
  libprotobuf-dev protobuf-compiler libqrencode-dev
```

### 2. Compile

Daemon & CLI only:

```bash
./autogen.sh
./configure --without-gui --with-incompatible-bdb --disable-tests
make -j"$(nproc)"
```

With Qt5 Desktop Wallet:

```bash
./autogen.sh
./configure --with-gui=qt5 --with-incompatible-bdb --disable-tests
make -j"$(nproc)"
```

## Example `jumpcoin.conf`

Place in `~/.jumpcoin/jumpcoin.conf` (Linux) or `~/Library/Application Support/Jumpcoin/jumpcoin.conf` (macOS):

```ini
server=1
daemon=1
listen=1
rpcuser=change_me
rpcpassword=change_me_strong_password
rpcport=31240
addnode=seed1.jumpcoin.net
addnode=explorer.jumpcoin.net
```
