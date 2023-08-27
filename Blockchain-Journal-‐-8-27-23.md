# API

## Status
I've been able to configure the deployment pipeline of the API to deploy to the remote server, however the `sudo kill` command doesn't work from the GitHub actions runner.  At this point, for each new deploy, a manual kill command needs to be executed from the console.

I've added an endpoint to fetch a block from the blockchain by the index.  I've considered adding an ID to each block, but I can't see a scenario when this wouldn't be the index.

Otherwise, the code is clean, the documentation is complete, the unit testing has good coverage, and the deployment pipeline is robust.

## Next Steps
The logical step is to add the `Transaction` object to the `Block` object.  This will segue to fetching an entire `Transaction` lifecycle from the combination of `Blocks` it exists across.

## Example of Adding / Fetching Transaction from the Blockchain

![transaction to blockchain relationship](https://github.com/hunteryavitz/blockchain-main/blob/main/transaction-blockchain-relationship.png)