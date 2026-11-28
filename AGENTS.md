# Repository Guide

## Stack

ShopLedger is a Node.js application using CommonJS, Express 4, and `body-parser`. Its browser UI is plain HTML, CSS, and JavaScript. Application state is stored in `data/db.json` through `lib/store.js`.

## Module Map

- `server.js` creates the Express app, serves `public/`, and mounts the routes.
- `routes/` contains the product, order, customer, and report HTTP handlers.
- `lib/` contains storage and the shop's pricing, tax, coupon, inventory, order, invoice, ledger, date, and report logic.
- `public/` contains the browser UI and its assets.
- `config.js` holds the port and shop configuration; `docs/` contains architecture diagrams.

## Commands

- `npm start` starts the server with `node server.js` (port 3000 by default; `PORT` can override it).
- `npm test` is a placeholder that exits with an error; there is no configured automated test suite.

## Change Rules

- Write characterization tests before changing behaviour.
- Change only the module the ticket is about.
- Tests must never read or write `data/db.json`.
- Add no dependencies.
