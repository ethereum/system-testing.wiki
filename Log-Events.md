###Scope and events of interest

Nodes as black boxes (we don't care about their conclusions)
The system of interacting nodes as a white box (we know/log what should and is going on)

But developers might find the tool useful to get insight into their clients.
So log whatever you want (to add interesting bits or lower the development burden).

### Events
The expected events and the format of their log records are defined below. You are free to emit additional event logs.

### Attributes
Each event has a set of expected named attributes. You can add more attributes but not less.

### Event names maps
You might want to use different event names, which align better with your modules/metaphors/whatever.
Please add your translations to event_names_map.py

### Understand
The log database can not efficiently do joins.
Therefore logs need to provide as much context as is needed to make sense.
i.e. log data is not normalized

### Log Format

Expected log records are json dicts which map

```message_name : dict(of key value pairs)```

Example: 

```{'message_name': {eth_version=0, version='py', coinbase='address'}}```

### Question

Q: Timestamps are added to the log records by the log_forwarder. We could do the same with the nodeid if we are able to set it externally. 
Q: Should we also log sync events? They could also contribute to chain switches. 


### Definition

To get the latest definitions see: [logging/events.py](https://github.com/ethereum/system-testing/blob/master/logging/events.py)
```
[
    {
        "notjson": {
            "logging_error": "", 
            "node_id": "hex128", 
            "log_line": ""
        }
    }, 
    {
        "starting": {
            "coinbase": "hex40", 
            "version": "", 
            "node_id": "hex128", 
            "eth_version": 0
        }
    }, 
    {
        "p2p.connecting": {
            "endpoint": "host:port", 
            "num_connections": 0, 
            "node_id": "hex128", 
            "remote_nodeid": "hex40"
        }
    }, 
    {
        "p2p.connected": {
            "node_id": "hex128", 
            "num_connections": 0, 
            "remote_nodeid": "hex40"
        }
    }, 
    {
        "p2p.handshaked": {
            "remote_capabilities": [], 
            "node_id": "hex128", 
            "num_connections": 0, 
            "remote_nodeid": "hex40"
        }
    }, 
    {
        "p2p.disconnected": {
            "node_id": "hex128", 
            "num_connections": 0, 
            "remote_nodeid": "hex40"
        }
    }, 
    {
        "p2p.disconnecting": {
            "reason": "", 
            "node_id": "hex128", 
            "num_connections": 0, 
            "remote_nodeid": "hex40"
        }
    }, 
    {
        "p2p.disconnecting.bad_handshake": {
            "reason": "", 
            "node_id": "hex128", 
            "num_connections": 0, 
            "remote_nodeid": "hex40"
        }
    }, 
    {
        "p2p.disconnecting.bad_protocol": {
            "reason": "", 
            "node_id": "hex128", 
            "num_connections": 0, 
            "remote_nodeid": "hex40"
        }
    }, 
    {
        "p2p.disconnecting.reputation": {
            "reason": "", 
            "node_id": "hex128", 
            "num_connections": 0, 
            "remote_nodeid": "hex40"
        }
    }, 
    {
        "p2p.disconnecting.dht": {
            "reason": "", 
            "node_id": "hex128", 
            "num_connections": 0, 
            "remote_nodeid": "hex40"
        }
    }, 
    {
        "p2p.eth.disconnecting.bad_block": {
            "reason": "", 
            "node_id": "hex128", 
            "num_connections": 0, 
            "remote_nodeid": "hex40"
        }
    }, 
    {
        "p2p.eth.disconnecting.bad_tx": {
            "reason": "", 
            "node_id": "hex128", 
            "num_connections": 0, 
            "remote_nodeid": "hex40"
        }
    }, 
    {
        "eth.newblock.received": {
            "block_hash": "hex64", 
            "difficulty": 0, 
            "head": "hex64", 
            "node_id": "hex128", 
            "prev_hash": "hex64", 
            "number": 0
        }
    }, 
    {
        "eth.newblock.mined": {
            "block_hash": "hex64", 
            "difficulty": 0, 
            "head": "hex64", 
            "node_id": "hex128", 
            "hexrlp": "hexN", 
            "prev_hash": "hex64", 
            "number": 0
        }
    }, 
    {
        "eth.newblock.broadcasted": {
            "block_hash": "hex64", 
            "difficulty": 0, 
            "head": "hex64", 
            "node_id": "hex128", 
            "prev_hash": "hex64", 
            "number": 0
        }
    }, 
    {
        "eth.newblock.is_known": {
            "block_hash": "hex64", 
            "difficulty": 0, 
            "head": "hex64", 
            "node_id": "hex128", 
            "prev_hash": "hex64", 
            "number": 0
        }
    }, 
    {
        "eth.newblock.is_new": {
            "block_hash": "hex64", 
            "difficulty": 0, 
            "head": "hex64", 
            "node_id": "hex128", 
            "prev_hash": "hex64", 
            "number": 0
        }
    }, 
    {
        "eth.newblock.missing_parent": {
            "block_hash": "hex64", 
            "difficulty": 0, 
            "head": "hex64", 
            "node_id": "hex128", 
            "prev_hash": "hex64", 
            "number": 0
        }
    }, 
    {
        "eth.newblock.is_invalid": {
            "block_hash": "hex64", 
            "difficulty": 0, 
            "reason": "", 
            "node_id": "hex128", 
            "prev_hash": "hex64", 
            "head": "hex64", 
            "number": 0
        }
    }, 
    {
        "eth.newblock.chain.is_older": {
            "block_hash": "hex64", 
            "difficulty": 0, 
            "head": "hex64", 
            "node_id": "hex128", 
            "prev_hash": "hex64", 
            "number": 0
        }
    }, 
    {
        "eth.newblock.chain.is_cannonical": {
            "block_hash": "hex64", 
            "difficulty": 0, 
            "head": "hex64", 
            "node_id": "hex128", 
            "prev_hash": "hex64", 
            "number": 0
        }
    }, 
    {
        "eth.newblock.chain.not_cannonical": {
            "block_hash": "hex64", 
            "difficulty": 0, 
            "head": "hex64", 
            "node_id": "hex128", 
            "prev_hash": "hex64", 
            "number": 0
        }
    }, 
    {
        "eth.newblock.chain.switched": {
            "old_head": "hex64", 
            "block_hash": "hex64", 
            "head": "hex64", 
            "node_id": "hex128", 
            "difficulty": 0, 
            "prev_hash": "hex64", 
            "number": 0
        }
    }, 
    {
        "eth.tx.created": {
            "nonce": 0, 
            "tx_hash": "hex64", 
            "node_id": "hex128", 
            "hexrlp": "hexN", 
            "address": "hex40", 
            "sender": "hex40"
        }
    }, 
    {
        "eth.tx.received": {
            "nonce": 0, 
            "tx_hash": "hex64", 
            "node_id": "hex128", 
            "sender": "hex40", 
            "address": "hex40"
        }
    }, 
    {
        "eth.tx.broadcasted": {
            "nonce": 0, 
            "tx_hash": "hex64", 
            "node_id": "hex128", 
            "sender": "hex40", 
            "address": "hex40"
        }
    }, 
    {
        "eth.tx.validated": {
            "nonce": 0, 
            "tx_hash": "hex64", 
            "node_id": "hex128", 
            "sender": "hex40", 
            "address": "hex40"
        }
    }, 
    {
        "eth.tx.is_invalid": {
            "nonce": 0, 
            "tx_hash": "hex64", 
            "reason": "", 
            "node_id": "hex128", 
            "sender": "hex40", 
            "address": "hex40"
        }
    }
]


```