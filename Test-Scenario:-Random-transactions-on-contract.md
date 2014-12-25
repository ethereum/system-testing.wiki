This is an improvement over https://github.com/ethereum/system-testing/wiki/Test-Scenario:-clients-mining

Needs further input.

See #24

## Theoretical Scenario

5 clients are deployed, start mining and then will do some random contract executions. TODO: what exactly will be done?

## Expected outcome
each client will issues transactions, and they will succeed.


## Implementation
Done with pyethereum. A contract is installed on the blockchain (how?), the clients will start transactions (issued over Json-rpc?). How is this done via Ansible?

## Verify expected outcome
TODO
