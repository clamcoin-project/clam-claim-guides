![Clam Coin Wallet import zero balance guide](assets/clam-coin-wallet-download-article-banner.png)

# Why an Imported Key Shows a Zero CLAM Balance

Six causes, ordered from cheapest to check.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Start from the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> page when the balance stays at zero.

An imported key shows a zero balance for one of six reasons: the chain is not fully synced, the key imported into a different address than you checked, the address was never eligible, somebody else claimed it, the import failed at the file level, or the wallet file came from a different build than the import path expects. Check them in that order, because each step costs less than the next.

<!-- ARTICLE-BODY-BEGIN -->

## Sync and address first

An unsynced wallet has nothing to match the imported address against, so a zero balance means nothing until the block height reaches the network height. The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/claim-clams.md">CLAM claiming from old keys procedure</a> puts the sync before the import for that reason.

Next check which address you actually hold. A compressed and an uncompressed form of the same key can produce different addresses, and the <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-compressed-key.md">CLAM compressed key address fix</a> shows how to compare the address the export printed with the one the wallet lists.

## Eligibility and earlier claims

An address that held nothing at the 2014 snapshot blocks was never eligible. The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-claim-eligibility.md">CLAM claim eligibility blocks and dates</a> guide lists the three block heights and the disputed dates.

Some eligible addresses were emptied by other people. A 2015 mass dig took coins from a large set of addresses, and two 2017 reports describe keys that had been public losing their coins. The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-address-already-claimed.md">CLAM address already claimed explanation</a> covers both events and how to separate them from a failed import.

## File level and build checks

If the import ended with a message about a wallet dump file, the client could not write to the folder. Fix the folder and repeat the import with the original wallet.dat untouched. The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-private-key.md">Clam Coin Wallet private key import guide</a> shows the console commands and the wallet.dat copy that comes first.

When all six are ruled out and the balance is still zero, the position is that the address had nothing to claim. No service can change that. Confirm the build against the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> if the import screen itself looked unfamiliar.

## FAQ

### How long does a rescan take after an import?

It depends on the chain size and the disk. An address with years of history needs the full walk.

### Can a wallet service recover a zero balance claim?

No. The coins are either on the address or they are not.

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
- [CLAM claim eligibility blocks and dates](https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-claim-eligibility.md)
- [CLAM compressed key address fix](https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-compressed-key.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
