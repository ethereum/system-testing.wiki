## Planned feature

One instance should host multiple clients and multiple client implementations

Instance naming:
instance-wwww, wwww from 00000 - 99999 -> up to 10000 instances

Each instance can host up to 1000 clients of the same implementation

client name
client-xxxx-yyy, where xxxx is go, cpp, python or other. yyy from 000 - 999

An individual client can then be addressed something like:
instance[05464].client[go][365]. What about the node_id? How is this mapped?

To be tested: store dict variables in inventory

Port mapping:

* 30000 + yyy -> p2p port of go client
* 31000 + yyy -> p2p port of cpp client
* 32000 + yyy -> p2p port of python client

* 20000 + yyy -> json-rpc port of go client
* 21000 + yyy -> json-rpc port of cpp client
* 22000 + yyy -> json-rpc port of python client
 

