![BBQCoin Wallet download guide](assets/bbqcoin-wallet-guide-article-banner.png)

# BBQCoin Wallet Download for Windows, macOS and Linux

Pick the right desktop installer and check it before launch.

## Downloads - v0.10.4.1

<p align="center"><a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`BBQCoin-wallet-v0.10.4.1-windows.exe`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`BBQCoin-wallet-v0.10.4.1-macos.dmg`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`BBQCoin-wallet-v0.10.4.1-linux.zip`](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest/download/BBQCoin-wallet-v0.10.4.1-linux.zip) |


You can <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">download the latest BBQCoin Wallet release</a> for Windows, macOS or Linux.

BBQCoin Wallet comes as three desktop files: an installer for Windows, a disk image for macOS and a ZIP archive for Linux. Choose the file that matches your computer, confirm its SHA-256 value, then run it. The wallet is a desktop app, so there is no phone version to install.

<!-- ARTICLE-BODY-BEGIN -->

## Pick the installer for your desktop system

Open the release page from the official account and match the file name to your operating system. Before you click, confirm that the page belongs to the bbqcoin-official account on GitHub. <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-official-website.md">The official website check</a> lists the account and the pages you can trust.

| System | File | Format |
| --- | --- | --- |
| Windows 10 or 11 (64-bit) | BBQCoin-wallet-v0.10.4.1-windows.exe | EXE installer |
| macOS 12 or newer | BBQCoin-wallet-v0.10.4.1-macos.dmg | DMG disk image |
| Linux (64-bit) | BBQCoin-wallet-v0.10.4.1-linux.zip | ZIP archive |

The download table at the top of this page shows the same files that the release holds. If the release page shows a different file name from a message or a website, stop and do not run that file.

## Open the file and finish setup

On Windows, open the installer and follow the setup steps. On macOS, open the disk image and drag the app into Applications, then right-click the app and choose Open the first time. On Linux, extract the ZIP archive and start the wallet program from the extracted folder.

The platform guides walk through every screen: <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-install-windows.md">the Windows setup steps</a> for the installer, macOS and Linux guides for the other two systems.

## Confirm the file before the first launch

Copy the SHA-256 value shown on the release page for your file. Compare it with the value your system reports for the downloaded file. If the two values do not match, delete the file and download it again from the release page. <a href="https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-verify-download.md">The checksum verification guide</a> gives the command for Windows, macOS and Linux.

When the value matches, install the app and let it finish the first sync. If the installer does not open, check that you picked the file for your operating system and <a href="https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest">get the current BBQCoin Wallet release</a> again before you try other fixes.

## FAQ

### The installer will not open. What do I do?

Confirm the file matches your operating system and version. A Windows installer cannot run on macOS, and a Linux archive will not start on Windows. If the file matches, download it again from the release page.

### Is there a desktop wallet for every system?

Yes. BBQCoin Wallet ships one desktop build for Windows, one for macOS and one for Linux. Each release lists all three files with their SHA-256 values.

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

- [BBQCoin official website and download](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-official-website.md)
- [Install BBQCoin Wallet on Windows](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-install-windows.md)
- [Install BBQCoin Wallet on macOS](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-install-macos.md)
- [Install BBQCoin Wallet on Linux](https://github.com/bbqcoin-official/bbqcoin-wallet-guides/blob/HEAD/bbqcoin-wallet-install-linux.md)
- [Download the current release](https://github.com/bbqcoin-official/BBQCoin-wallet/releases/latest)
