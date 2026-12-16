# Arena

Arena is an interactive, browser-based concept demo for weaving a coin logo into a verifiable digital cloth.

## Run locally

Open `index.html` in a modern browser or serve the folder with any static file server. No build step or dependencies are required.

## Try the demo

- Upload a logo or generate a woven pattern.
- Enter a coin name and ticker, then sign and add it to the simulated queue.
- Watch the loom, use **Speed up**, and optionally enable sound.
- Select a finished cloth, scrub through its 600 records, verify the chain, tamper with a record, and mend it.
- Adjust the fee calculator inputs.

Cloths you create are stored in this browser and do not sync across devices.

## What is simulated

Logo conversion, queue behavior, weaving animation, SHA-256 record hashes, browser-generated ECDSA P-256 signatures, and verification run in the browser. Queue tips, coin creation, Bitcoin pairing, and fee distribution are simulations. The demo does not connect a wallet or create a token; sample coins are examples.

## Deploy

This is a static site. A host that serves `index.html` from the project root can publish it without a build command or output directory.
