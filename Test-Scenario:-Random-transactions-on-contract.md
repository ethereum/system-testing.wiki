This is an improvement over https://github.com/ethereum/system-testing/wiki/Test-Scenario:-clients-mining

See #24

## Theoretical Scenario

5 clients are deployed, start mining and will do contract executions. Clients randomly stop and re-start mining, and do contract execution randomly

## Expected outcome
each client will issues transactions, and they will succeed. After a client restarts mining, it will have the correct blockchain again.


## Implementation
Nodes are deployed with Ansible. Only python client is deployed. A python script takes care of mining start / stop and contract execution.

## Verify expected outcome
TODO heiko
