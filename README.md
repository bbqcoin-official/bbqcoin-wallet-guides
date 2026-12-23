![BBQCoin Wallet guides](assets/bbqcoin-wallet-guides-hub-banner.png)

# BBQCoin Wallet guides: download, install, backup and fixes

Task-by-task help for the BBQCoin (BQC) desktop wallet.

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/blob/HEAD/LICENSE"><img src="assets/badge-license.svg" alt="License"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest"><img src="assets/badge-release.svg" alt="Release"></a></p>

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


> Install the current release first when something stops working: https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest.

## What this guide collection covers

This repository holds 19 guides for BBQCoin Wallet, the non-custodial desktop wallet for the BBQCoin (BQC) network. The articles follow the order a real user meets the product. First you find the right download and pick the file for Windows, macOS or Linux. Then you confirm the SHA-256 value, install the app and create or restore a wallet. Later you update the app, read the chain on a block explorer, or fix the sync, balance, startup and connection problems that desktop wallets can run into.

Each guide starts with a short answer, then the steps that get the task done, then the next place to go. The walks use the real screen names and buttons of the wallet: Create a New Wallet, Restore Existing Wallet, the 12-word recovery phrase, the local password, the block-header sync screen and the release files on GitHub. The guides also point to the same place for fixes: the current release on the project account, with the SHA-256 value listed for every installer. If you only read one page before you install, read the download guide; if you already use the wallet and something looks wrong, start with the row for your symptom in the table below.

## Find the download and install the app

- The [official website guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-official-website.md) names the bbqcoin-official GitHub account as the only download source and lists the support addresses.
- The [BBQCoin Wallet download guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-download.md) shows the three installer files for Windows, macOS and Linux in one table with the next step for each.
- The [Windows install guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-install-windows.md) runs through the .exe setup, the SmartScreen prompt and the first launch on Windows 10 and 11.
- The [macOS install guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-install-macos.md) covers the disk image, moving the app into Applications and the first right-click Open step.
- The [Linux install guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-install-linux.md) explains how to extract the ZIP archive, start the app and sharpen a blurry window on Wayland.
- The [system requirements guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-system-requirements.md) lists the processor, memory, disk space and the operating system versions the wallet supports.
- The [download verification guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-verify-download.md) gives the SHA-256 command for each system and shows what a matching value proves.

## Set up, restore and secure the wallet

- The [new wallet guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-create.md) shows how to create a wallet, write the 12 words in order and test the backup before you add BQC.
- The [wallet restore guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-restore.md) explains how to enter the recovery words on a new computer and check the addresses after the sync.
- The [forgotten password guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-forgot-password.md) explains what the local password protects and how the recovery phrase gets the wallet back.
- The [recovery phrase safety guide](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-recovery-phrase-safety.md) covers offline storage and the steps to take if the words are ever exposed.

## Fix a wallet that misbehaves

- The [slow sync guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-slow-sync.md) covers the two to four minute first sync, the checks for a stalled header count and the safe way to speed things up.
- The [missing balance guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-missing-balance.md) compares the wallet with a block explorer and lists the steps for a balance that stays wrong.
- The [startup fix guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-wont-start.md) checks disk space and the reinstall path, then explains the first-launch screen that looks frozen.
- The [network error guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-network-error.md) separates a local connection fault from a problem on the BQC network.
- The [update guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-update.md) shows how to verify and install a new version and where to read the release notes.

## Learn what the wallet does and check the chain

- The [BBQCoin explainer](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-what-is.md) introduces the 2012 proof-of-work coin, the BQC ticker and what the desktop wallet adds.
- The [mobile app answer](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-mobile-app.md) explains that the wallet is desktop only and which laptop setup works for a portable wallet.
- The [block explorer guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-block-explorer.md) shows how to find a transaction ID in the wallet and read the same transaction on the public explorer.
- The [developer tools guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-developer-tools.md) describes the RPC client, the ordinals utilities and the JavaScript library that sit beside the wallet.

## Symptom and fix table

| What you see | Guide to open first |
| --- | --- |
| I do not know which file to download | Download guide, then the system requirements |
| Windows shows a SmartScreen warning | Windows install guide |
| The window is blurry on Wayland | Linux install guide |
| The installer hash does not match | Download verification guide |
| The first sync count is not moving | Slow sync guide |
| The balance is zero after a restore | Missing balance guide |
| The window does not open at all | Startup fix guide |
| The app reports a network error | Network error guide |
| I forgot the local password | Forgotten password guide |
| I need the newest files | Release page and the update guide |

## Questions people ask

### Which file do I download for my computer?

Pick the .exe for 64-bit Windows 10 or 11, the .dmg for macOS 12 or newer and the .zip for 64-bit Linux such as Ubuntu 20.04 or newer. The [download guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-download.md) shows the full names and the size of each step that follows.

### How long does the first sync take?

A fresh install loads block headers for about two to four minutes on broadband. Later launches start faster because the header cache stays on disk, and the [slow sync guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-slow-sync.md) lists the checks for a longer wait.

### Can I get my wallet back if I delete the app?

Yes, when you still have the 12-word recovery phrase. Install the current release, choose Restore Existing Wallet and enter the words in order, as the [restore guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-restore.md) describes.

### Is there a phone version of the wallet?

No. BBQCoin Wallet is a desktop app for Windows, macOS and Linux, and the [mobile app answer](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-mobile-app.md) explains what to use instead.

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


## About and license

These guides are published by the bbqcoin-official account for users of BBQCoin Wallet. The main app lives in the [BBQCoin-wallet](https://github.com/bbqcoin-official/BBQCoin-wallet) repository, and the guides are released under the MIT license stated in that repository README. For swap help, see the [bbqcoin-swap-guides](https://github.com/bbqcoin-official/bbqcoin-swap-guides) repository; for safety and reports, see [bbqcoin-security-guides](https://github.com/bbqcoin-official/bbqcoin-security-guides).
