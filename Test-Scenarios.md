More detailed infos about test scenarios.

[List of all scenarios, planned and done](https://github.com/ethereum/system-testing/issues?q=is%3Aissue+label%3A%22test+scenario%22)

# Basic connection scenario

This is the base scenario of system testing.

## Theoretical Scenario

v1

* A clean environment is created, where no previous blockchain exists. 
* A Python bootstrap node is deployed. 
* Afterwards 5 Python clients are started simultaneously, connecting to bootstrap node.
* wait for 3 minutes
* evaluate that
  * each client is started
  * each client was connected to the bootstrap node
  * each client is connected to all other 4 clients
  * a client is not connected to itself

v2
* same as above, but launch 200 Python clients.
* wait for 10 minutes
* evaluate that
  * each client is started
  * each client was connected to the bootstrap node
  * each client is connected at least to xx other clients
  * a client is not connected to itself


v3 (as soon as Go has minimal logging implemented)
* same as v2, but only use Go implementation, both for bootstrap and clients
* evaluate the same as v2

v4 TBD - do Python and Go speak already the same protocol? Otherwise skip
* A clean environment is created, where no previous blockchain exists. 
* A Go bootstrap node is deployed. 
* Afterwards 100 Go and 100 Python clients are started simultaneously, connecting to bootstrap node.
* wait for 10 minutes
* evaluate that
  * each client is started
  * each client was connected to the bootstrap node
  * each client is connected at least to xx other clients
  * at least 1 Go client is connected to a Python client and vice versa
  * a client is not connected to itself

v5 (as soon as cpp has minimal logging implemented)
* same as v2, but only use cpp implementation, both for bootstrap and clients

v6
* same as v4, but exchange Python for cpp

v7 (when Python supports new network protocol)
* same as v6, but add Python to the mix



  
  

 

 





# Basic Consensus Scenario


## Theoretical Scenario

x clients plus one bootstrapping nodes are deployed. Each client is fresh to the network, e.g. hasn't participated on any blockchain before. Each client will get its peers from the bootstrapping node. Each client starts and stops mining randomly. When the scenario stops, all clients have found consensus.
 
## Implementation

Implemented via https://github.com/ethereum/system-testing/blob/master/scenarios/scenario_chain_consensus.py.

Currently works with python client. To support other clients, they need to support the following structured logging messages.

Log on new head:
- `message="eth.chain.new_head" block_hash="block_hash_hexhash_64byte"`


Note: You can use different names for the event message (these can be mapped to the canonical name). You can not choose different keys for the event attributes though. You don't need to supply a timestamp nor the nodeid.

# Basic transaction scenario


## Theoretical scenario

```
starts one client
        let it mine some ether
    start all clients
    create tx client_0 > client_1
    send tx to one client
    check tx propagation time < X
    check consensus
```

## Implementation

implemented in https://github.com/ethereum/system-testing/blob/master/scenarios/scenario_tx_propagation.py 

This uses RPC to send transactions. TODO check JSON-RPC usability

Log on new tx received:
- `message="eth.tx.new_tx" tx_hash="tx_hash_hexhash_64byte"`

# Further scenarios
new scenarios will need additional structured log messages to be implemented.