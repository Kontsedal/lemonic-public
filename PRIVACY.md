# Lemonic Privacy Policy

_Last updated: 14 June 2026_

Lemonic is a self-custody EVM wallet that runs entirely in your browser. It has
no backend servers, no user accounts, and no analytics. The developer does not
collect, receive, store, or sell any of your data. This policy explains what
stays on your device and what leaves it.

## The short version

- Your keys, seed phrase, and wallet data live only on your device, encrypted.
- There are no servers behind Lemonic, so there is nothing for us to collect or see.
- The only data that leaves your device goes to the blockchain RPC nodes and
  block explorers the wallet needs to function — not to us.
- No tracking, no analytics, no ads, no account.

## What's stored on your device

Lemonic keeps the following in your browser's local extension storage
(`chrome.storage`), on your device only:

- **Your encrypted key vault** — the seed phrase and private keys, encrypted
  with scrypt using a key derived from your password. They are only ever
  decrypted in memory inside the extension's background worker, and only while
  the wallet is unlocked.
- **Account list, labels, and watch-only addresses.**
- **Settings** (theme, auto-lock, and so on), **network and RPC configuration**,
  your **address book**, **connected-site permissions**, and a **local journal**
  of transactions you've sent.

Your password is never stored and never leaves your device. If you lose your
seed phrase, no one — including the developer — can recover it.

## What leaves your device

To do what a wallet does, Lemonic makes network requests directly from your
browser to third-party services. These requests are not routed through us, and
we never see them:

- **Blockchain RPC nodes** — to read balances, fetch token data, resolve ENS
  names, estimate fees, and broadcast transactions. Lemonic uses the endpoints
  configured for each network (the defaults, plus any you add). To keep networks
  working when an endpoint is down, it may check endpoint health against the
  public chain registry at chainid.network and use endpoints listed there.
- **Block explorers** — Etherscan and Blockscout, to look up transaction history
  for an address or hash. If you provide an Etherscan API key during setup, it is
  stored locally and sent only to Etherscan with those requests.

These requests necessarily include data such as wallet addresses and transaction
hashes — that is how a node returns your balance or a history lookup returns
results. Each of these third parties has its own privacy policy and may log
requests like any web service. Lemonic has no control over their practices.

## What we don't do

- No servers or databases, so we collect and store nothing about you.
- No analytics, telemetry, crash reporting, fingerprinting, or advertising.
- No account, email, or sign-up.
- We never sell or share your data — we don't have it.

## Permissions

Lemonic requests only the permissions it needs:

- **storage** — to save the encrypted wallet data described above, on your device.
- **alarms** — to run the auto-lock timer.
- **sidePanel** — to open the wallet in the browser's side panel.
- **Access to web pages** — to inject the standard EIP-1193 / EIP-6963 provider
  so the sites you choose can request connections and transactions. Lemonic reads
  only a page's origin and the wallet requests it sends; it does not read or
  collect page content.

## Deleting your data

Because everything is stored locally, you control it. Reset the wallet from
settings, or remove the extension, to erase all stored data from your device.
Back up your seed phrase first — this is irreversible.

## Changes

If this policy changes, the "last updated" date above will change and the new
version will ship with the extension.

## Contact

Questions: kontsedalbohdan@gmail.com
