# Setup your AWS credentials

* you need an AWS account or use the shared AWS account system testing. Credentials for that to be found in LastPass 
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

```
testbed-setup.sh
```
This will take about 15 minutes.

# run a scenario

start any scenario from the scenario folder, e.g.
```
python scenario_p2p_connect.py
```

It will tell if tests have passed.

To visualize the network topology, run
```
python analyze_network.py
```

# optionally, evaluate result on elastic search server
http://[IP from elarch-setup.yml output]


# reset state, so that a new scenario can be run
reset all clients to their clean state
```
ansible-playbook client-reset-debug.yml
```

reset all stored logs from the elastic search server
```
ansible-playbook elarch-reset.yml
```

run a new scenario afterwards



# shutdown all AWS instances
* will destroy all instances
```
ansible-playbook ec2-terminate-all.yml
```
* only terminate clients, not the logging server
```
ansible-playbook ec2-terminate-nodes.yml
```