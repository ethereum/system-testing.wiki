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

**Note: If multiple users are working on system-testing, the following commands will affect the setup of all users!**
 
# Launch AWS instances on which the tests will run
* Always includes: 
* Main Elastic Search server
* One bootstrap node
* x instances to host the clients
```
ansible-playbook launch-ec2.yml
```

# provision instances
defines environment for client nodes, starts a bootstrapping node, starts elastic search server 

```
ansible-playbook setup.yml
ansible-playbook boot.yml
ansible-playbook elarch.yml
```

you'll later need the IP printed from elarch.yml



# run the basic scenario
```
ansible-playbook scenario.yml
```

# evaluate result on elastic search server
http://[IP from elarch.yml output]

# shutdown all AWS instances
* will destroy all instances
```
ansible-playbook terminate-ec2-all.yml
```
* only reset clients, not the logging server
```
ansible-playbook terminate-nodes.yml
```