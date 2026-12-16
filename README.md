# Selvedge

Selvedge is an interactive, browser-only concept demo for weaving a coin logo into a verifiable digital cloth.

## Run locally

Open `index.html` in a modern browser, or serve this folder with any static file server. No build step or dependencies are required.

## Try the demo

- Upload a logo or generate a woven pattern.
- Enter a coin name and ticker, then sign and add it to the simulated queue.
- Watch the loom, use **Speed up**, and optionally enable sound.
- Select a finished cloth, scrub through its 600 records, verify the chain, tamper with a record, and mend it.
- Adjust the fee calculator inputs.

Your created cloths are stored in this browser's local storage. They do not sync across devices.

## What is and is not live

The logo conversion, queue, weaving animation, SHA-256 record hashes, browser-generated ECDSA P-256 signatures, and verification run in the browser. Queue tips, coin creation, Bitcoin pairing, and fee distribution are simulations. The demo does not connect a wallet or create a token, and the sample coins are examples.

## Deploy

This is a static site. A host that serves `index.html` from the project root can publish it without a build command or output directory.
