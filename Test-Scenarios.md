More detailed infos about test scenarios.

# Basic Consensus Scenario

This is the base scenario of system testing.

## Theoretical Scenario

5 clients plus one bootstrapping nodes are deployed. Each client is fresh to the network, e.g. hasn't participated on any blockchain before. Each client will get its peers from the bootstrapping node. Each client starts and stops mining randomly. When the scenario stops, all clients have found consensus.
 
## Implementation

Implemented via https://github.com/ethereum/system-testing/blob/master/scenarios/scenario_chain_consensus.py.

Currently works with python client. To support other clients, they need to support at least the `eth.chain.new_head` structured log message. TODO heiko add more details
