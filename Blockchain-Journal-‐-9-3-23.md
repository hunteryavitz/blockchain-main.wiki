# API

I've rounded out the core functionality of the API.  There's plenty of services to begin building the scaffolding of the clients.

## Overview

See below for a diagram of the overall API service architecture.  This functionality is modal to each client, but current is fully accessible from any request origin.

---

![blockchain api service diagram](https://github.com/hunteryavitz/blockchain-main/blob/main/blockchain-api-service-chart-01.png)

## Details

The basic functionality is pretty-well implemented at this point.  I can perform `readiness` checks, get `version`, `verifyBlockchain`, `submitTransaction`, and more.  Furthermore, the API is now wired to accept transactions and add these to a transaction pool of a given size.  Once the transaction pool is full, it automatically encodes these to a block and adds that block to the blockchain.

There are some concurrency issues.  I'll need to research means to make the blocks and transactions atomic.  There's no clear plan for this yet.

## Next Steps

I'd like to showcase these services a little better with a simple UI.  This should be present in the mobile client, by means of a way to submit transactions with various life cycles.  Additionally, in the web client, this should be implemented as a way to track given transactions and test the overall health of the blockchain.
