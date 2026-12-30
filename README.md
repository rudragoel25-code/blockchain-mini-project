# BlockLab — Blockchain Basics Mini Project

BlockLab is a no-install browser project for the Blockchain Innovation Track. The playground demonstrates transactions, blocks, SHA-256 hashing, previous-hash links, proof of work, and tamper detection in a responsive dashboard.

## Run it

Open `index.html` in a current browser. If the browser blocks Web Crypto on a local file, run a local web server from this folder (for example, `python -m http.server 8000`) and open `http://localhost:8000`.

## Try the demo

1. Add transactions between two names. Quick amount buttons fill common values.
2. Mine the queued transactions together. The app searches for a nonce that produces a SHA-256 hash beginning with `00`.
3. Add and mine another batch to see it link to the prior block hash.
4. Edit the text field on a mined block to simulate tampering. Its stored fingerprint no longer matches the block data.
5. Choose **Reset playground** to restore the original chain.

## Concepts shown

- **Block:** index, timestamp, transactions, previous hash, nonce, and hash.
- **Hashing:** SHA-256 fingerprints block contents.
- **Chain integrity:** every new block records its predecessor's hash.
- **Proof of work:** a simple nonce search makes the hash meet a small difficulty target.
- **Tamper detection:** changing block data invalidates its stored hash and breaks later links.
- **At a glance:** chain height, transaction count, difficulty, and integrity update as the demo changes.

The project is an educational simulation. It does not connect to a network, use wallets, or implement consensus between participants.

