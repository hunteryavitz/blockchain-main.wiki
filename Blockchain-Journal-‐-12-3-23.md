## Status

---

I've successfully built and tested the node network on a remote staging server.

The [API]() now doubles as the `node manager` and `node`, which is configured in the `application.properties` file by assigning respective `port` values.

For my particular setup, I'm using a windows laptop for a development environment for `local dev` and another PC with a linux web server as a staging environment for `local stg`.  For the `node manager` I assign the `port` value of `8080`.  For the `node` I configure the `port` from range `9000` - `9999`, giving each `node` a unique `port` value.  Then I connect over my local network through `ssh` and `SCP` the compiled `war` files.  I start the `node manager` first, then start each subsequent `node` which attempts to register itself to the node manager from the `registry address` in the `application.properties` file.

Using [Postman]() I've been able to submit `transactions` to each `node`.  I've also successfully executed the `roll call`, `health check`, and `status check` which are reporting correctly.

After wiring up the endpoints in the [Web Admin Client](), the `data-points` properly mapped to the `UI` and correctly displayed the `node network` status.

More details about the deployment process can be found in the [node-network]() documentation.

## Next Steps

---

I've gone on a bit of a dive while working on this minor feature.  I need to recenter and finish up on the remaining details of the health dashboard services so I can move on the the `crud` features.

Some of the remaining health dashboard details include:

- latency
- file / network access
- chart / data formatting
- cron jobs / triggers

