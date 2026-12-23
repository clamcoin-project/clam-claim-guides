![Clam Coin Wallet claim without sharing a key guide](assets/clam-coin-wallet-download-article-banner.png)

# How to Claim CLAMs Without Sharing a Private Key

The claim is a local console step, and no service is needed.

## Downloads - v2.1.1

<p align="center"><a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe"><img src="assets/download-windows.svg" alt="Download Windows"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg"><img src="assets/download-macos.svg" alt="Download macOS"></a> <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip"><img src="assets/download-linux.svg" alt="Download Linux"></a></p>

| Platform | Requirements | File |
| --- | --- | --- |
| <img src="assets/platform-windows.svg" alt="platform Windows"> | Windows 10 (1909) or later, 64-bit | [`clam-coin-wallet-v2.1.1-windows.exe`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-windows.exe) |
| <img src="assets/platform-macos.svg" alt="platform macOS"> | macOS 12 or later | [`clam-coin-wallet-v2.1.1-macos.dmg`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-macos.dmg) |
| <img src="assets/platform-linux.svg" alt="platform Linux"> | x64, Ubuntu 20.04 or later, or equivalent | [`clam-coin-wallet-v2.1.1-linux.zip`](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest/download/clam-coin-wallet-v2.1.1-linux.zip) |


Do the whole claim on the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet release v2.1.1</a> with the chain synced.

Claim CLAMs without sharing a private key by exporting the key from the old wallet on your own machine, importing it into Clam Coin Wallet through the console and waiting for the rescan. No person and no service needs the key at any point. Any page that asks for a private key or for wallet.dat is asking to hold your coins.

<!-- ARTICLE-BODY-BEGIN -->

## What a claim service asks for

A long-running service that digs CLAM on a holder's behalf takes the address and the private key. Its own support page said users do need to trust it, and its operator advised people to empty the address before telling anyone the key. Emptying the address first lowers what is at risk; it does not make sending a key safe.

Anyone with a private key can move every coin on that address immediately. There is no revocation and no undo. The <a href="https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md">Clam Coin Wallet security guide</a> lists the four requests to refuse in full.

## The local claim in order

1. Back up the old wallet file before you open it.
2. Export the private key of the eligible address from the old client.
3. Let Clam Coin Wallet sync to the network height.
4. Import the key from the client console and wait for the rescan.
5. Move the coins to a fresh address you generated yourself.

The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/claim-clams.md">CLAM claiming from old keys procedure</a> explains eligibility, the snapshot blocks and what a claimed address looks like afterwards.

The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-private-key.md">Clam Coin Wallet private key import guide</a> names the console commands and the wallet.dat copy that comes before them.

## What to do if nothing arrives

A zero balance after a correct import usually means the chain is still syncing, the key produced a different address, or the address was claimed years ago. The <a href="https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-shows-zero.md">CLAM import shows zero balance checks</a> test all six causes in order.

Do not pay a recovery service to try. An address that held nothing has nothing, and a service that promises otherwise wants your key. Confirm the build against the <a href="https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest">Clam Coin Wallet v2.1.1 release page</a> when the console looks unfamiliar.

## FAQ

### Is a claim service ever safe?

No. It asks for a key that controls every coin on the address, and no undo exists.

### Does the wallet need my key in a web form?

Never. Clam Coin Wallet has no web wallet and no sign-in, so no page of this project asks for a key.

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
- [Clam Coin Wallet private key import guide](https://github.com/clamcoin-project/clam-claim-guides/blob/HEAD/clam-wallet-import-private-key.md)
- [Clam Coin Wallet security guide](https://github.com/clamcoin-project/clam-wallet-guides/blob/HEAD/clam-wallet-security.md)
- [Download the current Clam Coin Wallet release](https://github.com/clamcoin-project/clam-desktop-wallet/releases/latest)
