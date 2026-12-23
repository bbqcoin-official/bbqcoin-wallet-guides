![BBQCoin Wallet sync fix guide](assets/bbqcoin-wallet-guide-article-banner.png)

# BBQCoin Wallet Sync Is Slow or Stuck: What to Do

Wait out the first block-header sync, then check the connection.

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


You can <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">download the latest BBQCoin Wallet release</a> first so you are not chasing an old bug.

A fresh BBQCoin Wallet install loads block headers for a few minutes, so an early pause is normal. A sync that stays stuck for much longer usually points to a connection problem, an old version or a wallet that is still waiting for peers. Check the network first, then update.

<!-- ARTICLE-BODY-BEGIN -->

## How long a first sync takes

The first sync on a clean install takes about 2 to 4 minutes on a normal broadband connection. The wallet keeps the block-header cache on disk, which is why the required free space can grow toward 5 GB.

Keep the wallet open while it syncs and avoid closing it in the middle. If the progress line does not move after several minutes, check the connection instead of restarting the app again and again.

## Speed up a slow sync safely

Work through these checks in order:

- Confirm the computer has a working internet connection.
- Close other apps that download large files in the background.
- Restart the router if other devices also lost their connection.
- Keep the wallet open for a few more minutes and watch the header count.
- Move to the current version if the wallet has not been updated recently.

A network drop looks like a stalled sync on screen. <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-network-error.md">The network error guide</a> walks through the connection checks and how to read the error text.

## When a stuck sync points to the network

If the header count stays still after a connection check, open a block explorer and confirm that the BQC network is producing blocks. When the explorer shows new blocks, the problem is local to your machine or your route to the peers.

A wallet that is still loading can show a missing balance. <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-missing-balance.md">The missing balance guide</a> explains how to tell a loading wallet from a real balance error.

Then install <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-update.md">the current wallet update</a> over your existing copy and let the sync finish.

When in doubt, <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">get the current BBQCoin Wallet release</a> and run a clean setup.

## FAQ

### How long does the first wallet sync take?

Expect about 2 to 4 minutes on a fresh install with a broadband connection. Later launches load faster because the header cache stays on disk.

### Should I close the wallet while it syncs?

No. Keep the window open until the header count stops moving. Closing the app only pauses the sync and makes the wait longer.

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

- [BBQCoin Wallet network error](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-network-error.md)
- [BBQCoin Wallet balance missing](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-missing-balance.md)
- [Update BBQCoin Wallet](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-update.md)
- [Download the current release](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest)
