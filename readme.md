# ShopLedger

ShopLedger is a Node.js and Express application for wholesale and retail billing, inventory, and customer Khata accounts. It includes a browser-based point of sale, order history, printable GST invoices, customer settlements, and reporting.

## Requirements

- Node.js and npm

## Run locally

```sh
npm install
npm start
```

Open `http://localhost:3000`. Set the `PORT` environment variable to use a different port.

## Commands

- `npm start` starts the Express server.
- `npm test` is currently a placeholder that exits with an error; no automated test suite is configured on this branch.

## Project map

- `server.js` creates the Express app, serves the browser UI, and mounts API routes.
- `routes/` contains product, order, customer, and report handlers.
- `lib/` contains persistence and the pricing, tax, coupon, inventory, order, invoice, ledger, date, and report logic.
- `public/` contains the HTML, CSS, and browser JavaScript.
- `config.js` contains the port and shop configuration.
- `data/db.json` contains application state used by `lib/store.js`.
- `docs/architecture.svg` shows the main components and order placement flow.

See the [architecture diagram](docs/architecture.svg) for an overview of the request and data flow.

## Data

The app reads and writes `data/db.json` as its local application store. Treat this file as application state; avoid using real customer data in examples or commits.
