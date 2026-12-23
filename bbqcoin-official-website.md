![BBQCoin Wallet official website guide](assets/bbqcoin-wallet-guide-article-banner.png)

# BBQCoin Official Website and Wallet Download

How to confirm the official page and get the right wallet file.

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


You can <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">download the latest BBQCoin Wallet release</a> from the project account on GitHub.

The official home of BBQCoin Wallet is the bbqcoin-official account on GitHub. The BBQCoin-wallet repository there holds the desktop app, the source code and the release files. Use only that account for downloads. If a page, chat or video sends you somewhere else for the wallet, close it.

<!-- ARTICLE-BODY-BEGIN -->

## Confirm the official BBQCoin pages first

Start at the GitHub account bbqcoin-official and open the BBQCoin-wallet repository. That repository is the single source for the installers, the checksums and the open-source code. Open <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-download.md">the BBQCoin Wallet download page</a> to choose the installer for Windows, macOS or Linux.

The account also holds three developer repositories: rust-bbqcoincore-rpc, bbqcoin-ord-utils and bbqcoinjs-lib. They are libraries for developers who build on the BBQCoin network, not extra wallet downloads.

## Check the release file and its SHA-256 value

Each release lists three installer files and one SHA-256 value for every file. Copy the value from the release page, then compare it with the file on your computer before you open the file. Use <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-verify-download.md">the SHA-256 verification steps</a> if you want the exact commands for each system.

- Windows: BBQCoin-wallet-v0.10.4.1-windows.exe
- macOS: BBQCoin-wallet-v0.10.4.1-macos.dmg
- Linux: BBQCoin-wallet-v0.10.4.1-linux.zip

If a page asks you to install from a mirror, a shortened link or a file sent in a message, close that page. Go back to the account and <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">get the current BBQCoin Wallet release</a> from the official repository instead.

## Tell this wallet apart from other BBQCoin names

Other projects use the BBQCoin name for tokens, games and websites. That is why the account name, the repository name and the release page must match before you download anything. <a href="https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-which-coin.md">The BBQCoin identity guide</a> explains how to tell the desktop wallet apart from those other projects.

BBQCoin Wallet serves the BBQCoin (BQC) network. It does not issue a token on another chain, and it does not run a game or an airdrop.

## Official channels worth bookmarking

The project account on GitHub and the repository release page are the official download sources. The support address printed in the wallet and on the official pages is support@bbqcoin.io.

No official BBQCoin Wallet Telegram, X or Discord account is listed. Support never sends a direct message first. Any account that writes to you first and asks for your recovery phrase, private key or password is an impersonator.

## FAQ

### Is there an official BBQCoin Telegram account?

No official Telegram channel is listed for BBQCoin Wallet. Treat a channel that claims to be official support as an impersonator and do not share secrets with it.

### Where do I download the current release?

Open the release section of the BBQCoin-wallet repository on GitHub. The download table at the top of this page links the same three installer files that the release tag holds.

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

- [BBQCoin Wallet download for each system](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-download.md)
- [Verify a BBQCoin Wallet download](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-verify-download.md)
- [Which BBQCoin is this](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-which-coin.md)
- [BBQCoin Wallet support contact](https://github.com/bbqcoin-official/bbqcoin-security-guides/blob/HEAD/bbqcoin-wallet-support.md)
- [Download the current release](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest)
