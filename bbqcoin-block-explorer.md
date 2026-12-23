![BBQCoin block explorer guide](assets/bbqcoin-wallet-guide-article-banner.png)

# How to Check a Transaction on the BBQCoin Block Explorer

Find the transaction ID and read the public chain data.

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


You can <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">download the latest BBQCoin Wallet release</a> so the IDs and fields you see match the current app.

A block explorer is a public view of the BBQCoin chain. You paste an address or a transaction ID into it and read the confirmed balance or status there, independent of your wallet. Use it to confirm a payment arrived, to check a pending transaction, or to see whether the network is producing blocks.

<!-- ARTICLE-BODY-BEGIN -->

## Find the transaction ID in BBQCoin Wallet

Open the wallet and go to the transaction history for the wallet profile you use. Each sent or received entry has a transaction ID, a long string of letters and digits. Copy the full ID with the copy control; do not retype it by hand.

If you do not see the entry at all, the wallet may still be syncing. <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-missing-balance.md">The missing balance guide</a> explains how to check the sync status first.

## Look up an address or transaction on the explorer

Open the BQC block explorer in a browser and paste the transaction ID into the search field. The result page shows the amount, the confirmations and the block height. When you paste a receiving address instead, the page lists every transaction that touched that address.

An explorer page is the same data for everyone. That makes it the reference to compare with your wallet. The <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-what-is.md">BBQCoin explainer</a> describes what the network records on chain.

## Match the explorer data with your wallet

Compare these fields between the explorer page and the wallet:

| Explorer field | What it tells you |
| --- | --- |
| Confirmations | How many blocks have been mined since the transaction |
| Block height | Which block holds the transaction |
| Amount | The BQC value moved in the transaction |
| Status | Whether the transaction is confirmed or still in a block |

When the explorer shows a transaction the wallet does not, the wallet is behind. <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-network-error.md">The network error guide</a> covers the checks for a wallet that cannot reach peers.

For a swap, the deposit appears as a transaction to a swap address. <a href="https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-wallet-swap.md">The swap guide</a> explains how the deposit, confirmation and payout steps appear.

Keep your wallet on the newest build by using <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">the current BBQCoin Wallet release</a>.

## FAQ

### How do I look up a BQC transaction?

Copy the transaction ID from the wallet history and paste it into the BQC block explorer. The page shows the amount, confirmations and block height.

### Can the explorer show a swap deposit?

Yes. A swap deposit is a normal BQC transaction, so the explorer shows it like any other. The swap status inside the wallet tells you what the swap engine did with it.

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

- [What is BBQCoin](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-what-is.md)
- [BBQCoin Wallet balance missing](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-missing-balance.md)
- [Use the built-in BBQCoin Wallet swap](https://github.com/bbqcoin-official/bbqcoin-swap-guides/blob/HEAD/bbqcoin-wallet-swap.md)
- [Download the current release](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest)
