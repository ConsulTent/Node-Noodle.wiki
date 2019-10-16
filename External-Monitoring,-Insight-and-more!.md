## External Monitoring

Please see [Complete Monitoring - External Monitoring](https://github.com/ConsulTent/Node-Noodle/wiki/Complete-Monitoring-of-your-Masternode#external-monitoring)


## Insight
We support **Insight** API's as well as plain text results.  Coin config has been updated to support either of the two types of providers, or even completely different API's as long as there's _JSON_ output.


### The -n (no net) switch

This switch disables external network related checks (like **Insight**) and maintains only local checks.

### The -i (Insight/External only) switch

This switch filters out any local checks for alerts, and will **ONLY** send out alerts when there's block height
does not equal the height reported by the Insight Server/External source.