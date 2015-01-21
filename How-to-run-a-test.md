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
ansible-playbook ec2-setup.yml
```

# provision instances
defines and starts starts elastic search server, starts a bootstrapping node, provsions regular clients.

```
ansible-playbook elarch-setup.yml
ansible-playbook client-setup-bootstrap.yml
ansible-playbook client-setup.yml
```

you'll later need the IP printed from `ansible-playbook elarch-setup.yml`.



# run a scenario

start a demo scenario via Ansible (all clients just mining)
```
ansible-playbook client-init.yml
```
Real sceanarios done via python. TODO heiko


# evaluate result on elastic search server
http://[IP from elarch-setup.yml output]

TOOO heiko evaluation script

# shutdown all AWS instances
* will destroy all instances
```
ansible-playbook ec2-terminate-all.yml
```
* only terminate clients, not the logging server
```
ansible-playbook ec2-terminate-nodes.yml
```