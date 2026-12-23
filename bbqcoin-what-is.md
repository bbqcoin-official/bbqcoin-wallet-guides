![BBQCoin what is guide](assets/bbqcoin-wallet-guide-article-banner.png)

# What Is BBQCoin (BQC)?

The 2012 proof-of-work coin and the desktop wallet that holds it.

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


You can <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">download the latest BBQCoin Wallet release</a> to hold BQC on your own computer.

BBQCoin (BQC) is an open-source Scrypt proof-of-work cryptocurrency announced in July 2012, with no central authority. BBQCoin Wallet is the non-custodial desktop wallet for the BQC network: it holds BQC, runs on Windows, macOS and Linux, and includes a built-in swap for BTC and USDT.

<!-- ARTICLE-BODY-BEGIN -->

## What BBQCoin (BQC) is

BBQCoin is a coin on its own proof-of-work network. Miners secure the chain by solving Scrypt proof-of-work puzzles, and the network records every transfer in blocks that anyone can read. The ticker is BQC.

The coin began in 2012 and the chain is still running today. <a href="https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-2012-history.md">The history guide</a> covers the launch and the early years.

<a href="https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-which-coin.md">The identity guide</a> keeps the BQC coin apart from tokens that copy the name.

## How the BBQCoin network works

Transactions are broadcast to peers, collected into blocks and confirmed by mining. Each block links to the one before it, so the record is public and hard to rewrite. You do not need to run a miner to use the coin; you need a wallet that can reach peers.

Block explorers show the same chain data your wallet syncs. A wallet that has not finished syncing shows an old or empty balance, which is why the first launch loads block headers for a few minutes.

## What BBQCoin Wallet adds

BBQCoin Wallet is the desktop app for the network. It creates keys on your computer, stores them in a local wallet file with a password, and shows a 12-word recovery phrase once. It holds BQC and adds a built-in swap between BQC and BTC or USDT. The swap is a conversion screen, not a trading platform, and the wallet shows no price charts or forecasts.

The wallet runs on Windows, macOS and Linux. It does not sign with Ledger or Trezor hardware wallets; the 12-word phrase is the backup. <a href="https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-safe-legit.md">The safety guide</a> explains the non-custodial design in detail.

Read <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-wallet-swap.md">the swap guide</a> for the pair list, limits and status flow.

To install the app, <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">get the current BBQCoin Wallet release</a> for your operating system.

## FAQ

### Does BBQCoin Wallet work offline?

No. The app syncs block headers from peers and sends transactions through the network, so it needs a live connection. Keep the paper phrase offline instead.

### Does BBQCoin Wallet support Ledger or Trezor?

No. Hardware wallet signing is not part of this wallet; the keys live in the wallet file on your computer. A paper backup of the 12 words is the recovery method.

### Is BBQCoin Wallet a trading platform?

No. It is a wallet with a built-in conversion swap for BTC and USDT. It offers no order book or trading account.

### Does BBQCoin Wallet show price charts or forecasts?

No. The wallet shows balances and swap quotes only. It publishes no price charts and no price forecasts.

<!-- ARTICLE-BODY-END -->

## How to install BBQCoin

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe">BBQCoin-wallet-v0.10.4.1-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `5758493de86c7f2abdb1741cccd2b917093228fd920400e69be045b596983b55`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg">BBQCoin-wallet-v0.10.4.1-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `0089b8a1bf14832963c4c376e8ebdf1e3cd22e7d10a4090bab223f936240e739`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip && unzip -o app.zip && chmod +x bbqcoin-qt && ./bbqcoin-qt
```

Manual install:
1. Download <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip">BBQCoin-wallet-v0.10.4.1-linux.zip</a>.
2. Extract the archive.
3. Run `bbqcoin-qt`.

Check the download: run the command below and compare the result with `7731d091b8bcad6943ccc02ffb4a82fe2d8d1676ab5460991dfebc932a18a742`.

```bash
sha256sum app.zip
```


## Related guides

- [Which BBQCoin is this](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-which-coin.md)
- [BBQCoin history since 2012](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-2012-history.md)
- [Is BBQCoin Wallet safe and legit](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-safe-legit.md)
- [Use the built-in BBQCoin Wallet swap](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-wallet-swap.md)
- [Download the current release](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest)
