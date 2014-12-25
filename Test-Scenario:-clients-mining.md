This is the first scenario to be implemented. Its goal is not to actually have a scenario, but to learn what is still needed. See #20

## Theoretical Scenario

5 clients are deployed. Each client is fresh to the network, e.g. hasn't participated on the blockchain before. Each client will get its peers from a bootstrapping node, and then will start mining, until the scenario is ended.

## Expected outcome
each client will find its bootstrapping node, no problems are expected. Forks will happen, but will be discarded. The blockchain will grow.


## Implementation
Done with pyethereum. One bootstrapping node is defined. 5 py clients are installed fresh. Each client is statically configured via config file to search for bootstrapping node and to start mining. No further config is needed.

## Verify expected outcome
TODO: See bootstrapping node is found, see that a fork is detected and discarded, No fatal errors in the log.
