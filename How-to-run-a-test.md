# Setup your AWS credentials

* contact sven@ethdev.com to get credentials.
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
```
testbed-setup.sh
```
This will take about 15 minutes.

# run a scenario

start any scenario from the scenario folder, e.g.
```
python scenario_chain_consensus.py
```


# optionally, evaluate result on elastic search server
http://[IP from elarch-setup.yml output]

# shutdown all AWS instances
* will destroy all instances
```
ansible-playbook ec2-terminate-all.yml
```
* only terminate clients, not the logging server
```
ansible-playbook ec2-terminate-nodes.yml
```