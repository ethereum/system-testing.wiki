## Planned feature

One AWS instance should host multiple clients and multiple client implementations

AWS Instance naming:
host-wwww, wwww from 00000 - 99999 -> up to 10000 hosts

Each host can host up to 1000 clients of the same implementation

client name
client-<client_implementation>-<client_number>
examples:
client-python-001

An individual client can then be addressed something like:
host[05464].client[go][365]. What about the node_id? How is this mapped?

To be tested: store dict variables in inventory

Port mapping:

* 30000 + yyy -> p2p port of go client
* 31000 + yyy -> p2p port of cpp client
* 32000 + yyy -> p2p port of python client

* 20000 + yyy -> json-rpc port of go client
* 21000 + yyy -> json-rpc port of cpp client
* 22000 + yyy -> json-rpc port of python client
 

