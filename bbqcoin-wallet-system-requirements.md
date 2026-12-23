![BBQCoin Wallet system requirements guide](assets/bbqcoin-wallet-guide-article-banner.png)

# BBQCoin Wallet System Requirements and Supported Platforms

Check the computer, operating system and disk space before you install.

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


You can <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">download the latest BBQCoin Wallet release</a> after you check your system.

BBQCoin Wallet runs on 64-bit Windows, macOS and Linux desktop computers. A dual-core 64-bit processor, 4 GB of RAM and 500 MB of free disk space cover the install, and the first sync adds a block-header cache. The wallet is desktop only, so Android and iOS are not supported.

<!-- ARTICLE-BODY-BEGIN -->

## Hardware and disk space for BBQCoin Wallet

The wallet is a full desktop application, not a light web page. Plan for these resources before you install:

| Resource | Minimum | Recommended |
| --- | --- | --- |
| Processor | 64-bit, dual-core | 64-bit, quad-core |
| Memory | 4 GB RAM | 8 GB RAM |
| Disk space | 500 MB free | Up to 5 GB with a local block-header cache |
| Network | Broadband internet | Broadband internet for sync and swaps |

Choose the installer that matches your system with <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-download.md">the BBQCoin Wallet download guide</a> once you know your machine meets these numbers.

## Desktop systems that run the wallet

The supported operating systems are Windows 10 and 11 (64-bit), macOS 12 Monterey and newer, and 64-bit Linux such as Ubuntu 20.04 or newer and equivalent distributions.

- Windows: an EXE installer from the release page.
- macOS: a DMG disk image that you drag into Applications.
- Linux: a ZIP archive that you extract and run.

The platform guides cover each setup: <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-install-windows.md">the Windows installer steps</a> start from the same release page.

For Linux, <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-install-linux.md">the Linux archive steps</a> show how to extract and start the app.

## Plan an update or a fresh install

An update keeps your wallet file and your recovery phrase stays the same. Before you install a new version, close the app and note the current version from the About or release page. <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-update.md">The update guide</a> shows how to verify the new installer and where to read the changes.

If the app feels slow on the first sync, wait for the block headers to finish loading before you judge performance.

When you want the newest files, <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">get the current BBQCoin Wallet release</a> and match the installer to your operating system.

## FAQ

### Which operating systems does BBQCoin Wallet support?

It supports 64-bit Windows 10 and 11, macOS 12 Monterey and newer, and 64-bit Linux such as Ubuntu 20.04 or newer. Each release ships one file for each of the three systems.

### Is there a 32-bit build?

No. BBQCoin Wallet is built for 64-bit desktop systems only. A 32-bit computer cannot run the wallet.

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

- [BBQCoin Wallet download guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-download.md)
- [Install BBQCoin Wallet on Windows](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-install-windows.md)
- [Install BBQCoin Wallet on Linux](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-install-linux.md)
- [Update BBQCoin Wallet](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-update.md)
- [Download the current release](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest)
