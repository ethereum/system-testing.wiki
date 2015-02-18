More detailed infos about test scenarios. (for reference)

[List of all scenarios, planned and done](https://github.com/ethereum/system-testing/issues?q=is%3Aissue+label%3A%22test+scenario%22)

# Basic connection scenario

This is the base scenario of system testing.

Client Types: Go, C++, Python

    Results: 
    Go [not tested]
    C++ [not tested]
    Python [not tested]


## Theoretical Scenario - Implementation plan

v1

* A clean environment is created, where no previous blockchain exists. 
* A Go bootstrap node is deployed. 
* Afterwards 5 Go clients are started simultaneously, connecting to bootstrap node.
* wait for 3 minutes
* evaluate that
  * each client is started
  * each client was connected to the bootstrap node
  * each client is connected to all other 4 clients
  * a client is not connected to itself

necessary logging events: `starting`, `p2p.connected`
see [Log Events](https://github.com/ethereum/system-testing/wiki/Log-Events#definition)

v2
* same as above, but launch 200 Go clients.
* wait for 10 minutes
* evaluate that
  * each client is started
  * each client was connected to the bootstrap node
  * each client is connected at least to xx other clients
  * a client is not connected to itself

v3 (as soon as cpp has minimal logging implemented)
* same as v2, but only use cpp implementation, both for bootstrap and clients

v4 
* A clean environment is created, where no previous blockchain exists. 
* A Go bootstrap node is deployed. 
* Afterwards 100 Go and 100 cpp clients are started simultaneously, connecting to bootstrap node.
* wait for 10 minutes
* evaluate that
  * each client is started
  * each client was connected to the bootstrap node
  * each client is connected at least to xx other clients
  * at least 1 Go client is connected to a cpp client and vice versa
  * no client is not connected to itself

v5 (TBD further -)
 * the same as v4, evaluate further that
   * only "good diconnect" events happen
   * TBD : what is an ok disconnect? remote goes down, remote disconnects to allow for other connections. What is a bad disconnect? Protocol mismatch, handshake mismatch, ...  

v6 (when Python supports new network protocol)
* same as v4, but add Python to the mix

# Basic Consensus Scenario

## Theoretical Scenario

x clients plus one bootstrapping nodes are deployed. Each client is fresh to the network, e.g. hasn't participated on any blockchain before. Each client will get its peers from the bootstrapping node. Each client starts and stops mining randomly. When the scenario stops, all clients have found consensus.
 
## Implementation

Implemented via https://github.com/ethereum/system-testing/blob/master/scenarios/scenario_chain_consensus.py.

Currently works with python client. To support other clients, they need to support the following structured logging messages.

necessary logging: `eth.chain.new_head` see [Log Events](https://github.com/ethereum/system-testing/wiki/Log-Events#definition)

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

Log on new tx received: `eth.tx.new_tx` see [Log Events]https://github.com/ethereum/system-testing/wiki/Log-Events#definition)


# Further scenarios
new scenarios will need additional structured log messages to be implemented.