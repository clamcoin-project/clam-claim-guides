![Clam Coin Wallet claiming guide](assets/clam-coin-wallet-download-article-banner.png)

# How to Claim CLAMs From 2014 Private Keys

Export the old key, sync the current wallet, import locally and rescan.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Do the claim on the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> with a sync that has finished.

You can still claim CLAMs from a Bitcoin, Litecoin or Dogecoin address that held a balance at the 2014 snapshot block heights. Export the private key from the old wallet, import it into Clam Coin Wallet through the console and wait for the chain to sync. An address that was already claimed shows nothing, and an address that held nothing at the snapshot was never eligible.

<!-- ARTICLE-BODY-BEGIN -->

## Which addresses counted in 2014

Eligibility was defined by block heights: Bitcoin at 300,377, Litecoin at 565,693 and Dogecoin at 218,556. Any address with a balance at those heights qualified for a share of about 4.6 CLAM. Two published sources disagree on the cutoff date, and the <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-claim-eligibility.md">CLAM claim eligibility blocks and dates</a> guide explains why the block heights are the figure to trust.

Each eligible address counts once per chain it appears on. If you held on more than one chain, every address there is a separate import.

## Export the key and import it locally

1. Copy the old wallet file before you open it, so the keys already stored in it stay intact.
2. Export the private key of the eligible address from the old client.
3. Let Clam Coin Wallet finish its chain sync.
4. Run the import from the client console, one key at a time, and wait for the rescan.

The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-private-key.md">Clam Coin Wallet private key import guide</a> names the console commands and the order to run them in. Import into a wallet that has finished syncing, because importing during a sync has produced balances people could not explain.

## What an arrived claim looks like

A claimed address looks ordinary. The amount arrives as a normal transaction to the imported address, and it can be spent like any other coin after confirmations. Move those coins to a fresh address you generated yourself before you use them for anything.

If nothing shows up, work down the list in order. The chain may not be synced, the key may have imported into a different address than you checked, the address may never have been eligible, another holder may have claimed it years ago, or the import may have failed at the file level. The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-shows-zero.md">CLAM import shows zero balance checks</a> take each case in turn.

Never send a key to a service that offers to dig CLAM for you. The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-claim-without-sharing-key.md">CLAM claim without a private key</a> page shows the local path that replaces every service.

The <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> is where that local path starts, because the console belongs to the current release.

## FAQ

### Do I need to claim twice if I held several coins?

Each eligible address is imported on its own. Hold on two chains and each address is a separate import.

### Can I still claim after more than ten years?

Yes. The distribution has never been closed and unclaimed coins are still on chain.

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

- [CLAM claim eligibility blocks and dates](https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-claim-eligibility.md)
- [Clam Coin Wallet private key import guide](https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-private-key.md)
- [CLAM claim without a private key](https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-claim-without-sharing-key.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
