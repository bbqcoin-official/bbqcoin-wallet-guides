![BBQCoin Wallet create wallet guide](assets/bbqcoin-wallet-guide-article-banner.png)

# How to Create a New BBQCoin Wallet and Back It Up

Set up the wallet and write down the 12-word recovery phrase.

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


You can <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">download the latest BBQCoin Wallet release</a> and create the wallet in a few minutes.

Creating a new BBQCoin Wallet gives you a 12-word recovery phrase and a local password. The wallet writes the phrase to the screen once, so you write it on paper in the exact order and confirm it. The password protects the wallet file on this computer only; it cannot restore the wallet on another machine.

<!-- ARTICLE-BODY-BEGIN -->

## Start a new wallet on your computer

Open the installed app and choose Create a New Wallet. The wallet generates a 12-word BIP-39 recovery phrase on your device. No server receives the phrase or your private keys.

Before you create a wallet, confirm the installer matches its published hash. <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-verify-download.md">The download verification guide</a> shows how to compare the SHA-256 value on each system.

## Write the 12-word recovery phrase correctly

Write the 12 words on paper, in order, exactly as the screen shows them. Read each word back before you confirm. Keep this paper offline and away from cameras; do not store the words in a note, a password manager cloud, an email or a chat message.

<a href="https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-recovery-phrase-safety.md">The recovery phrase safety guide</a> explains how to store the paper copy and how to react if the words are ever exposed.

## Set the local password and test the backup

Choose a password you do not use on other sites. The password encrypts the wallet file on this computer. After setup, close the app and open it again to confirm the password works.

The best proof of a good backup is a restore test on a second computer or after reinstalling the app. <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-restore.md">The restore guide</a> walks through entering the 12 words and checking the receiving addresses that come back.

When you are ready to install on another machine, <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">get the current BBQCoin Wallet release</a> first so both copies run the same version.

## FAQ

### How many words are in a BBQCoin recovery phrase?

A new BBQCoin Wallet uses a 12-word BIP-39 recovery phrase. Write all 12 words in order on paper.

### Can I change the recovery phrase after setup?

The phrase stays the same for the life of the wallet. To use a new phrase, create a new wallet and move your funds to it.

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

- [Protect your BBQCoin recovery phrase](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-recovery-phrase-safety.md)
- [Restore a BBQCoin Wallet](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-restore.md)
- [Verify a BBQCoin Wallet download](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-verify-download.md)
- [BBQCoin Wallet download guide](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-download.md)
- [Download the current release](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest)
