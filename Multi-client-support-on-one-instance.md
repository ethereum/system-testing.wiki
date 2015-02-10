## Planned feature

One instance should host multiple clients and multiple client implementations

Instance naming:
instance-wwww, wwww from 00000 - 99999 -> up to 10000 instances

Each instance can host up to 1000 clients of the same implementation

client name
client-xxxx-yyy, where xxxx is go, cpp, python or other. yyy from 000 - 999

Port mapping:

* 30000 + yyy -> p2p port of go client
* 31000 + yyy -> p2p port of cpp client
* 32000 + yyy -> p2p port of python client

* 20000 + yyy -> json-rpc port of go client
* 21000 + yyy -> json-rpc port of cpp client
* 22000 + yyy -> json-rpc port of python client
 

