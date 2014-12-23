Welcome to the system-testing wiki!

_Ask to be added to the skype channel DEV System Testing_

### Status
  * Almost End-End PoC of the system (EC2, Docker, Client, Logging, Log Aggregation, Analysis)

### Next
  * Work on log format specification
  * Decide on log forwarding technology

# Client Requirements:
* start cmd w/ config file (e.g. pyeth -C config.txt)
    * or via cli parameters (okay: py, go, cpp)
* RPC API (todo py)
* Structured Logging ([best practices](https://docs.google.com/a/ethdev.com/document/d/1oeW_l_YgQbR-C_7R2cKl6eYBT5N4WSMbvz0AT6hYDvA/edit?pli=1))



# Questions:
* Which clients will participate?


# Scenarios
## high priority
*  network splits, segmentation
*  latency, limited bandwidth
*  Hashing power discrepancy (fork rate, mining pools)

## middle priority
*  percentage of nodes behind NAT
*  clock skew

## later
*  intentional takeover, double spending
*  spamming, ddos,
*  resiliency wrt share of malicious nodes
*  order of transactions
*  injections of invalid blocks
*  sibil attacks
*  gas price variation
*  blocktime variantions between 0 and unlimited