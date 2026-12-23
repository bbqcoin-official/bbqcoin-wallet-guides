![BBQCoin Wallet password guide](assets/bbqcoin-wallet-guide-article-banner.png)

# Forgot Your BBQCoin Wallet Password: What Still Works

The password protects this computer; the recovery phrase restores the wallet.

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


You can <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">download the latest BBQCoin Wallet release</a> before you start a restore on a fresh install.

A forgotten password does not lock you out of your funds. The password only unlocks the wallet file on this computer, and support cannot reset it. Your 12-word recovery phrase rebuilds the wallet on any computer with a new password.

<!-- ARTICLE-BODY-BEGIN -->

## What the password protects and what it does not

The local password encrypts the wallet file stored on your computer. It does not encrypt the blockchain, and it is not a second copy of your recovery phrase. That is why a password reset request cannot be handled by support.

The recovery phrase is the master key. <a href="https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-recovery-phrase-safety.md">The recovery phrase safety guide</a> explains how to keep the paper copy safe and why nobody from support should ever ask for it.

## Restore the wallet with your recovery phrase

Install the current wallet on the same computer or a new one. Choose Restore Existing Wallet and enter your 12 words in order. When the restore finishes, create a new local password that you will remember. The balance returns after the wallet syncs.

The full restore checklist is in <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-restore.md">the wallet restore guide</a>, including how to check the receiving addresses after the sync.

## Set a fresh local password

Use a password you do not use anywhere else. The restore screen asks for it before the wallet opens. After you set it, close the app and open it again to be sure you can type it correctly.

If you also lost the recovery phrase, the wallet cannot be recovered by anyone. <a href="https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-support.md">The support contact guide</a> explains what support can and cannot help with.

For a clean start on the new computer, <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">get the current BBQCoin Wallet release</a> before you begin the restore.

## FAQ

### Can support reset my BBQCoin Wallet password?

No. The password stays on your computer, so support has nothing to reset. Restore the wallet with your recovery phrase and choose a new password.

### Does changing the password change my recovery phrase?

No. The recovery phrase stays the same when you set a new password. Changing the phrase means creating a different wallet.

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
- [Contact BBQCoin Wallet support](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-support.md)
- [Download the current release](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest)
