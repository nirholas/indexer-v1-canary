# Indexer V1 Canary

Indexer V1 Canary (the `indexer-v1-canary` repository) is a static browser tool that takes `key=value` lines describing a planned Solana v1 transaction (payload bytes, accounts, instructions, compute units, loaded account bytes, priority fee), wraps them in a SHA-256 hashed JSON record next to a fixed `transactionConfig` block, and measures that record against the 4,096-byte transaction v1 limit (legacy transactions cap at 1,232 bytes).

Open it at https://nirholas.github.io/indexer-v1-canary/. Everything runs in your browser: no server, no account, no analytics, no key custody.

Despite the name, it does not test an indexer. The code never contacts an indexer or an RPC node, never sends a v1 transaction and never compares anything against what an indexer returns, so it cannot tell whether `Message.config` is preserved or downgraded. Its output is a record you could use as test input elsewhere. The `transactionConfig` block is the same for every input.

## What it does

1. You edit a text box. One `key: value` (or `key=value`) per line. The default is:

   ```
   payloadBytes=2800
   accounts=18
   instructions=7
   computeUnits=220000
   loadedAccountBytes=48000
   priorityFeeLamports=5000
   ```
2. **Generate payload** returns a JSON envelope with `protocol: "txv1-labs/1"`, `product`, `type` (`tooling`), a `createdAt` timestamp, `contentHash` (SHA-256 of your trimmed input text, via Web Crypto), and your lines as an `inputs` object, your trimmed text as `source`, and a fixed `transactionConfig` block (`computeUnitLimit` and `loadedAccountsDataSizeLimit` set to the string "simulate", `priorityFeeLamports` 5000). The block does not change with your input.
3. The meter shows the JSON's UTF-8 size, how many v1 transactions it would need (size plus a fixed 320-byte overhead allowance, in 4,096-byte units), and how many fewer that is than legacy (size plus 220 bytes, in 1,232-byte units). These are fixed heuristics, not a serialized transaction.
4. **Copy** puts the JSON on the clipboard. **Download** saves it as `indexer-v1-canary-payload.json`.
5. **Connect wallet** finds a Wallet Standard wallet, connects it, and labels the button with a shortened address and `v1` or `no v1`, from the `supportedTransactionVersions` of that wallet's `solana:signAndSendTransaction` feature. It never asks for a signature. With no wallet installed it prints "No Wallet Standard wallet detected" under the output.

It does not query an indexer or RPC node, send a v1 transaction, compare stored data with what you sent, detect a downgrade, sign, or send anything. The output is an artifact for you or another program to use.

## Run locally

Needs Node (CI runs 22) for the test and build, and Python 3 for the dev server.

```bash
git clone https://github.com/nirholas/indexer-v1-canary
cd indexer-v1-canary
npm test          # checks concept.json and app.js and the key=value parser
npm run build     # copies index.html, app.js, styles.css, _headers into dist/
npm run dev       # python3 -m http.server 4173, then open http://localhost:4173
```

`npm run deploy` builds and runs `wrangler deploy` (Cloudflare Workers static assets, config in `wrangler.jsonc`); it needs an authenticated Wrangler and `npm install` for the dev dependency. The public copy above is served by GitHub Pages straight from the repository root.

## FAQ

### What is Indexer V1 Canary?

A single-page tool (`index.html`, `app.js`, `styles.css`, no dependencies) that records planned v1 resource figures as a hashed JSON record and shows how the record sizes against Solana transaction v1.

### Does it test whether an indexer preserves Message.config?

No. A test would need a transaction that is sent to the network and an indexer to read back, and this repository has neither: it has no fetch, no RPC call and no comparison logic. `npm test` only checks `concept.json`, the presence of v1 markers in `app.js` and the field parser.

### What is the transactionConfig block?

A constant object in the output (`computeUnitLimit` and `loadedAccountsDataSizeLimit` as the string `simulate`, `priorityFeeLamports` 5000). It does not follow your input: editing `computeUnits` or `priorityFeeLamports` changes the `inputs` object and the hash only.

### Does the wallet button check anything about an indexer?

No. Connect wallet reads which transaction versions a Wallet Standard wallet says it supports for sending, and labels the button `v1` or `no v1`. That says something about the wallet, not about any indexer.

### Is the output deterministic?

The `contentHash` is: it is the SHA-256 of your trimmed input text, so the same text always gives the same hash. The JSON as a whole is not, because it includes a `createdAt` timestamp.

### What input format does it accept?

One field per line. Each line is split at its first `:` or `=`, so values can contain further colons or equals signs (a URL such as `endpoint: https://host:8443/x` stays whole). Lines with no separator are left out of the `inputs` object (they still count toward the content hash), and a repeated key keeps its last value.

### How accurate is the size estimate?

It is a rule of thumb. The tool measures the JSON text and adds a fixed 320 bytes (v1) or 220 bytes (legacy) for signatures and overhead. Wallets can change a transaction after you build it, so treat the result as a rough check, not a guarantee.

### Does it sign or send anything?

No. Connect wallet only connects through Wallet Standard and reads which transaction versions the wallet supports. There is no signing or sending code in the repository.

### What is Solana transaction v1?

A transaction format specified in [SIMD-0385](https://github.com/solana-foundation/solana-improvement-documents/blob/main/proposals/0385-transaction-v1.md): version byte 129 (`0x81`), up to 4,096 bytes (legacy: 1,232), up to 64 accounts, and no address lookup tables. This page's "0x81 discriminator" figure is that version byte.

### Can I use it in production?

Not as a sender. It is an unaudited prototype that stops at payload generation. See [docs/PRODUCT.md](docs/PRODUCT.md).

## License

MIT. See [LICENSE](LICENSE).

## Star History

[![Star History Chart](https://api.star-history.com/svg?repos=nirholas/indexer-v1-canary&type=Date)](https://www.star-history.com/#nirholas/indexer-v1-canary&Date)

<!-- three.ws:growth -->
## Support the project

If indexer-v1-canary saves you time, **[star it on GitHub](https://github.com/nirholas/indexer-v1-canary)**. Stars are how other developers and AI agents find the repositories worth trusting, and they cost you one click.

Know someone who would use it? [Post on X](https://twitter.com/intent/tweet?text=indexer-v1-canary%3A%20Hash%20planned%20Solana%20v1%20resource%20figures%20into%20a%20JSON%20record%20with%20a%20byte%20meter&url=https%3A%2F%2Fgithub.com%2Fnirholas%2Findexer-v1-canary) · [Share on Bluesky](https://bsky.app/intent/compose?text=indexer-v1-canary%3A%20Hash%20planned%20Solana%20v1%20resource%20figures%20into%20a%20JSON%20record%20with%20a%20byte%20meter%20https%3A%2F%2Fgithub.com%2Fnirholas%2Findexer-v1-canary) · [Share on LinkedIn](https://www.linkedin.com/sharing/share-offsite/?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Findexer-v1-canary) · [Submit to Hacker News](https://news.ycombinator.com/submitlink?u=https%3A%2F%2Fgithub.com%2Fnirholas%2Findexer-v1-canary&t=indexer-v1-canary%3A%20Hash%20planned%20Solana%20v1%20resource%20figures%20into%20a%20JSON%20record%20with%20a%20byte%20meter) · [Share on Reddit](https://www.reddit.com/submit?url=https%3A%2F%2Fgithub.com%2Fnirholas%2Findexer-v1-canary&title=indexer-v1-canary%3A%20Hash%20planned%20Solana%20v1%20resource%20figures%20into%20a%20JSON%20record%20with%20a%20byte%20meter)

## Built for AI agents too

Coding agents and LLM tooling can read this repo directly: [AGENTS.md](./AGENTS.md), [llms.txt](./llms.txt), [llms-full.txt](./llms-full.txt). Point an agent at `https://github.com/nirholas/indexer-v1-canary` and it has the context it needs.

## More from the same author

- [All repositories by nirholas](https://github.com/nirholas/nirholas#readme): the full catalog, grouped by topic
- [three.ws](https://three.ws): the platform for 3D AI agents with Solana wallets, a skill marketplace and x402 payments
- Questions or ideas: [open an issue](https://github.com/nirholas/indexer-v1-canary/issues) or [start a discussion](https://github.com/nirholas/indexer-v1-canary/discussions)

## Contributors

[![Contributors](https://contrib.rocks/image?repo=nirholas/indexer-v1-canary)](https://github.com/nirholas/indexer-v1-canary/graphs/contributors)

<!-- /three.ws:growth -->
