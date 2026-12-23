![Clam Coin Wallet claim eligibility guide](assets/clam-coin-wallet-download-article-banner.png)

# CLAM Claim Eligibility: Snapshot Blocks and Dates

Three block heights defined who qualified in May 2014.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Run the claim on the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> once you know the address qualified.

An address was eligible for the 2014 CLAM distribution when it held a balance at one of three snapshot blocks: Bitcoin at block 300,377, Litecoin at block 565,693 and Dogecoin at block 218,556. Each eligible address received a share of roughly 4.6 CLAM. The distribution has never been closed, so an eligible address can still be claimed by importing its key into a synced wallet.

<!-- ARTICLE-BODY-BEGIN -->

## The snapshot block heights

| Chain | Block height | Share per eligible address |
| --- | --- | --- |
| Bitcoin | 300,377 | about 4.6 CLAM |
| Litecoin | 565,693 | about 4.6 CLAM |
| Dogecoin | 218,556 | about 4.6 CLAM |

The block heights are the definition you can check. Every address with a balance at those heights qualified, and the amount was calculated from the balances that qualified rather than paid from a fixed list.

## Why the dates stay disputed

The original announcement thread says addresses had to hold on 12 May 2014. A widely shared community guide says the cutoff was before 16 May 2014. The disagreement was never settled in public, so an address created between those dates may or may not have qualified.

The practical answer is the same either way. The only way to know whether an address holds claimable coins is the import itself, and the <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/claim-clams.md">CLAM claiming from old keys procedure</a> walks through that import on a synced wallet.

## Why an eligible address can still show nothing

Three things remove coins from an eligible address. A 2015 mass dig emptied a large set of addresses in one operation, as a developer described at the time. In 2017 two holders imported keys that had been public and found the coins gone. And an address might simply have held nothing at the snapshot height.

The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-shows-zero.md">CLAM import shows zero balance checks</a> order those causes beside sync and format problems.

The <a href="https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-what-is.md">what CLAM coin is explained</a> page gives the distribution its full context in the history of the network.

Check the build from the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> before you import a key.

## FAQ

### How much CLAM did each address receive?

Approximately 4.6 CLAM per eligible address, calculated from the qualifying balances in May 2014.

### Can a lookup service tell me if an address qualified?

No. The import into a synced wallet is the only check, and a lookup site asks for more than an address.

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
- [What CLAM coin is explained](https://github.com/clamcoin-project/clam-staking-guides/blob/HEAD/clam-coin-what-is.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
