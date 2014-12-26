
# Setup your AWS credentials
TODO

# Launch AWS instances on which the tests will run
* Always includes: 
* Main Elastic Search server
* One bootstrap node
* x instances to host the clients
```
ansible-playbook launch-ec2.yml
```

# provision instances
```
ansible-playbook setup.yml
ansible-playbook elarch.yml

```

# run the scenario
TODO

# evaluate result on elastic search server
TODO

# shutdown all AWS instances
* will destroy all instances
```
ansible-playbook terminate-ec2.yml
```
