![Clam Coin Wallet address already claimed guide](assets/clam-coin-wallet-download-article-banner.png)

# Why Your CLAM Address Was Already Claimed

Some eligible addresses were emptied years ago by other holders.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Confirm your build from the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> page before you suspect the coins.

An eligible CLAM address can show nothing because somebody else claimed it first. A 2015 mass dig took the coins from a large set of addresses in one operation, and two holders in 2017 found that keys posted publicly had already been swept. An address whose key was ever public is not an address to receive to.

<!-- ARTICLE-BODY-BEGIN -->

## The mass dig of 2015

A mass dig emptied a large set of eligible addresses in one operation, and a developer described it on the forum at the time. Some holders who arrived later found an address that had qualified now held nothing. That event is one explanation for a correct import that shows a zero balance.

## Public keys swept in 2017

Two separate holders reported the same pattern in 2017. They imported keys that had been published publicly, one set from images posted in a forum thread, reused the resulting addresses afterwards, and found the CLAM gone. One came back a year later to warn people and to ask that imported addresses be labelled.

The rule from that report is short. A key that has ever appeared in public is not a key you can safely receive to. Import it, move what is there and label the address.

An address that was emptied before its holder arrived looks the same as a failed import. The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/claim-clams.md">CLAM claiming from old keys procedure</a> sets out what an eligible address is and how a local claim runs.

## How to tell an earlier claim from a failed import

Work through the cheaper checks first. A wallet that has not finished syncing, a key that imported into a different address, or an address that was never eligible all produce the same empty result. The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-shows-zero.md">CLAM import shows zero balance checks</a> test them in order before you accept the earlier-claim answer.

When the checks all pass and the balance stays at zero, the honest position is that the address had nothing left to claim. No recovery service changes that, and the <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-claim-without-sharing-key.md">CLAM claim without a private key</a> page explains why a service is the wrong next step.

The <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> is the build to use when you try again.

## FAQ

### Could my address still have coins if someone else claimed it?

No. Coins sit at one address until they move, so an earlier claim took them.

### Should I reuse an address whose key was public?

No. Import it, move any coins to a fresh address and label it so you never receive to it again.

<!-- ARTICLE-BODY-END -->

## How to install Clam Coin Wallet

### Windows
Quick install (CMD):

```cmd
curl -fLo setup.exe https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe && setup.exe
```

Manual install:
1. Download <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe">clam-coin-wallet-v2.1.1-windows.exe</a>.
2. Open the downloaded file.
3. If SmartScreen appears, choose More info, then Run anyway.
4. Finish the setup steps.

Check the download: run the command below and compare the result with `4acaafae24f9490b501520422654b6e42acef343416e2f4d6ebf5912ab0674bf`.

```cmd
certutil -hashfile setup.exe SHA256
```

### macOS
Quick install (Terminal):

```bash
curl -fLo setup.dmg https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg && open setup.dmg
```

Manual install:
1. Download <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg">clam-coin-wallet-v2.1.1-macos.dmg</a>.
2. Open the .dmg file.
3. Drag the app to Applications.
4. On first launch, right-click the app and choose Open.

Check the download: run the command below and compare the result with `c49b90f8ee70c4cb60fdb4bb78451dd8ef9d13ec16b79042c32626ac16bacc9b`.

```bash
shasum -a 256 setup.dmg
```

### Linux
Quick install (Terminal):

```bash
curl -fLo app.zip https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip && unzip -o app.zip && chmod +x clam-coin-wallet && ./clam-coin-wallet
```

Manual install:
1. Download <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip">clam-coin-wallet-v2.1.1-linux.zip</a>.
2. Extract the archive.
3. Run `clam-coin-wallet`.

Check the download: run the command below and compare the result with `a8ece8fba87df128f37b4bc8078588ecfcff84de5338d06826838318f547497a`.

```bash
sha256sum app.zip
```


## Related guides

- [CLAM claiming from old keys procedure](https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/claim-clams.md)
- [CLAM import shows zero balance checks](https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-shows-zero.md)
- [CLAM claim without a private key](https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-claim-without-sharing-key.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
