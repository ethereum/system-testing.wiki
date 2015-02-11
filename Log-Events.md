### Recommended Reading
[Logging Best Practices](https://docs.google.com/a/ethdev.com/document/d/1oeW_l_YgQbR-C_7R2cKl6eYBT5N4WSMbvz0AT6hYDvA/edit?pli=1)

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
Please add your translations to [logging/event_names_map.py](https://github.com/ethereum/system-testing/blob/master/logging/event_names_map.py). 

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
Q: Should we also log sync events?


### Definition

To get the latest definitions see/run: [logging/events.py](https://github.com/ethereum/system-testing/blob/master/logging/events.py)
```
[
    {
        "starting": {
            "version_string": "", 
            "guid": "hex128", 
            "level": "debug", 
            "coinbase": "hex40", 
            "eth_version": 0, 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ"
        }
    }, 
    {
        "p2p.connecting": {
            "remote_id": "hex128", 
            "remote_endpoint": "host:port", 
            "level": "debug", 
            "guid": "hex128", 
            "num_connections": 0, 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ"
        }
    }, 
    {
        "p2p.connected": {
            "guid": "hex128", 
            "num_connections": 0, 
            "remote_id": "hex128", 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ", 
            "level": "debug"
        }
    }, 
    {
        "p2p.handshaked": {
            "remote_capabilities": [], 
            "remote_id": "hex128", 
            "level": "debug", 
            "guid": "hex128", 
            "num_connections": 0, 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ"
        }
    }, 
    {
        "p2p.disconnected": {
            "guid": "hex128", 
            "num_connections": 0, 
            "remote_id": "hex128", 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ", 
            "level": "debug"
        }
    }, 
    {
        "p2p.disconnecting": {
            "reason": "", 
            "remote_id": "hex128", 
            "level": "debug", 
            "guid": "hex128", 
            "num_connections": 0, 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ"
        }
    }, 
    {
        "p2p.disconnecting.bad_handshake": {
            "reason": "", 
            "remote_id": "hex128", 
            "level": "debug", 
            "guid": "hex128", 
            "num_connections": 0, 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ"
        }
    }, 
    {
        "p2p.disconnecting.bad_protocol": {
            "reason": "", 
            "remote_id": "hex128", 
            "level": "debug", 
            "guid": "hex128", 
            "num_connections": 0, 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ"
        }
    }, 
    {
        "p2p.disconnecting.reputation": {
            "reason": "", 
            "remote_id": "hex128", 
            "level": "debug", 
            "guid": "hex128", 
            "num_connections": 0, 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ"
        }
    }, 
    {
        "p2p.disconnecting.dht": {
            "reason": "", 
            "remote_id": "hex128", 
            "level": "debug", 
            "guid": "hex128", 
            "num_connections": 0, 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ"
        }
    }, 
    {
        "p2p.eth.disconnecting.bad_block": {
            "reason": "", 
            "remote_id": "hex128", 
            "level": "debug", 
            "guid": "hex128", 
            "num_connections": 0, 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ"
        }
    }, 
    {
        "p2p.eth.disconnecting.bad_tx": {
            "reason": "", 
            "remote_id": "hex128", 
            "level": "debug", 
            "guid": "hex128", 
            "num_connections": 0, 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ"
        }
    }, 
    {
        "eth.newblock.mined": {
            "block_number": 0, 
            "head_hash": "hex64", 
            "level": "debug", 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ", 
            "block_hash": "hex64", 
            "block_hexrlp": "hexN", 
            "block_difficulty": 0, 
            "guid": "hex128", 
            "block_prev_hash": "hex64"
        }
    }, 
    {
        "eth.newblock.broadcasted": {
            "block_number": 0, 
            "head_hash": "hex64", 
            "level": "debug", 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ", 
            "block_hash": "hex64", 
            "block_difficulty": 0, 
            "guid": "hex128", 
            "block_prev_hash": "hex64"
        }
    }, 
    {
        "eth.newblock.received": {
            "block_number": 0, 
            "head_hash": "hex64", 
            "level": "debug", 
            "remote_id": "hex128", 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ", 
            "block_hash": "hex64", 
            "block_difficulty": 0, 
            "guid": "hex128", 
            "block_prev_hash": "hex64"
        }
    }, 
    {
        "eth.newblock.is_known": {
            "block_number": 0, 
            "head_hash": "hex64", 
            "level": "debug", 
            "remote_id": "hex128", 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ", 
            "block_hash": "hex64", 
            "block_difficulty": 0, 
            "guid": "hex128", 
            "block_prev_hash": "hex64"
        }
    }, 
    {
        "eth.newblock.is_new": {
            "block_number": 0, 
            "head_hash": "hex64", 
            "level": "debug", 
            "remote_id": "hex128", 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ", 
            "block_hash": "hex64", 
            "block_difficulty": 0, 
            "guid": "hex128", 
            "block_prev_hash": "hex64"
        }
    }, 
    {
        "eth.newblock.missing_parent": {
            "block_number": 0, 
            "head_hash": "hex64", 
            "level": "debug", 
            "remote_id": "hex128", 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ", 
            "block_hash": "hex64", 
            "block_difficulty": 0, 
            "guid": "hex128", 
            "block_prev_hash": "hex64"
        }
    }, 
    {
        "eth.newblock.is_invalid": {
            "block_number": 0, 
            "head_hash": "hex64", 
            "level": "debug", 
            "remote_id": "hex128", 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ", 
            "block_hash": "hex64", 
            "reason": "", 
            "block_difficulty": 0, 
            "guid": "hex128", 
            "block_prev_hash": "hex64"
        }
    }, 
    {
        "eth.newblock.chain.is_older": {
            "block_number": 0, 
            "head_hash": "hex64", 
            "level": "debug", 
            "remote_id": "hex128", 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ", 
            "block_hash": "hex64", 
            "block_difficulty": 0, 
            "guid": "hex128", 
            "block_prev_hash": "hex64"
        }
    }, 
    {
        "eth.newblock.chain.is_canonical": {
            "block_number": 0, 
            "head_hash": "hex64", 
            "level": "debug", 
            "remote_id": "hex128", 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ", 
            "block_hash": "hex64", 
            "block_difficulty": 0, 
            "guid": "hex128", 
            "block_prev_hash": "hex64"
        }
    }, 
    {
        "eth.newblock.chain.not_canonical": {
            "block_number": 0, 
            "head_hash": "hex64", 
            "level": "debug", 
            "remote_id": "hex128", 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ", 
            "block_hash": "hex64", 
            "block_difficulty": 0, 
            "guid": "hex128", 
            "block_prev_hash": "hex64"
        }
    }, 
    {
        "eth.newblock.chain.switched": {
            "block_number": 0, 
            "head_hash": "hex64", 
            "old_head_hash": "hex64", 
            "level": "debug", 
            "remote_id": "hex128", 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ", 
            "block_hash": "hex64", 
            "block_difficulty": 0, 
            "guid": "hex128", 
            "block_prev_hash": "hex64"
        }
    }, 
    {
        "eth.tx.created": {
            "tx_hash": "hex64", 
            "tx_sender": "hex40", 
            "tx_address": "hex40", 
            "level": "debug", 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ", 
            "tx_hexrlp": "hexN", 
            "tx_nonce": 0, 
            "guid": "hex128"
        }
    }, 
    {
        "eth.tx.received": {
            "tx_hash": "hex64", 
            "level": "debug", 
            "tx_address": "hex40", 
            "remote_id": "hex128", 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ", 
            "tx_sender": "hex40", 
            "tx_nonce": 0, 
            "guid": "hex128"
        }
    }, 
    {
        "eth.tx.broadcasted": {
            "tx_hash": "hex64", 
            "tx_sender": "hex40", 
            "guid": "hex128", 
            "tx_nonce": 0, 
            "level": "debug", 
            "tx_address": "hex40", 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ"
        }
    }, 
    {
        "eth.tx.validated": {
            "tx_hash": "hex64", 
            "tx_sender": "hex40", 
            "guid": "hex128", 
            "tx_nonce": 0, 
            "level": "debug", 
            "tx_address": "hex40", 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ"
        }
    }, 
    {
        "eth.tx.is_invalid": {
            "tx_hash": "hex64", 
            "level": "debug", 
            "tx_address": "hex40", 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ", 
            "tx_sender": "hex40", 
            "reason": "", 
            "tx_nonce": 0, 
            "guid": "hex128"
        }
    }, 
    {
        "notjson": {
            "comment": "not to be implemented by clients", 
            "logging_error": "", 
            "level": "debug", 
            "guid": "hex128", 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ", 
            "log_line": ""
        }
    }
]

```