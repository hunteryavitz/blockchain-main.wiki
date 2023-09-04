## Overview

I've been able to build a simple UI component.  This is a form with a drop down for selecting a status and a button to submit.  This submits a transaction to the API.

The API adds this transaction to a transaction pool.  After the pool is full, it creates a new block with the transaction pool as the data.  This block is then added to the blockchain.

### Extra

The mobile client can also perform `readiness` and `liveness` checks against the API.

---

## Mobile Client Functionality Chart

![mobile client functionality chart](https://github.com/hunteryavitz/blockchain-main/blob/main/blockchain-mobile-functionality-chart-01.png)

### Next Steps

I'd like to improve the look and feel of the UI.  Splitting the parts among different pages on a navigator would look better.  Using a nice icon set to replace some of the text would also work.  I would also like to expand the form to include all fields of the transaction object, except the ID, which I would like to have generated on the API side.