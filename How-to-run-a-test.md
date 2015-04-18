# Setup your AWS credentials

* you need an AWS account
* put your credentials in `~/.boto`, it should look like
```
[Credentials]
aws_access_key_id = abcdef 
aws_secret_access_key = ghijk
```
also see [boto config](http://boto.readthedocs.org/en/latest/boto_config_tut.html). This will give you access to AWS in us-west-1 region

* test that you have access  with a boto command
```
$  list_instances --region us-west-1
```
You'll get an access forbidden message if credentials are wrong

* create a text file `system-testing/ansible/system-testing.pem` with the private key from the credentials

**Note: If multiple users are working on system-testing, they will work on the same setup, so coordinate!
 
# Prepare servers to be used for system testing
Define the number of AWS instances you want to use in `system-testing/ansible/group_vars/all`

## prepare initial hosts for testing
```
testbed-setup.sh <region>
```
This will take about 15-20 minutes.


## save this setup for later, so that new setups are done faster
```
ansible-playbook ec2-save.yml --extra-vars "ec2_region=<your region"
```
this needs to be done only once for each region

## next time, prepare hosts faster this way:
```
testbed-setup-from-save.sh <region>
```

to update clients to the latest version:
```
ansible-playbook client-reset && ansible-playbook client-update.yml
```


# run a scenario

start any scenario from the scenario folder, e.g.
```
py.test scenario_p2p_connect.py
```

It will tell if tests have passed, and details about each client

To re-run the test analysis only, without actually running clients again 
```
py.test --norun scenario_p2p_connect.py
```

To visualize the network topology, run
```
python analyze_network.py
```
optionally, evaluate result on elastic search server
```
./kibana.py
```

# reset state, so that a new scenario can be run
reset all clients to their clean state
```
ansible-playbook client-reset.yml
```

reset all stored logs from the elastic search server
```
ansible-playbook elarch-reset.yml
```

reset and restart bootnodes
```
ansible-playbook client-reset-bootstrap.yml && ansible-playbook client-start-bootstrap.yml
```


# shutdown all AWS instances
* will destroy all instances
```
ansible-playbook ec2-terminate-all.yml
```
* only terminate clients, not the logging server
```
ansible-playbook ec2-terminate-nodes.yml
```