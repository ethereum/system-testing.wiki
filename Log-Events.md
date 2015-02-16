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
[2/16/15, 8:10:11 AM] Heiko Hees: [
    {
        "starting": {
            "comment": "one of the first log events, before any operation is started", 
            "client_impl": "Impl/OS/version, e.g. Go/Linux/0.8.2", 
            "eth_version": "int, e.g. 52", 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ - this is optional", 
            "level": "info"
        }
    }, 
    {
        "p2p.connected": {
            "remote_version_string": "Impl/OS/version, e.g. Go/Linux/0.8.2", 
            "comment": "as soon as a successful connetion to another node is established", 
            "remote_id": "hex128, e.g. 0123456789abcdef... exactly 128 digits", 
            "remote_addr": "ipv4:port, e.g. 10.46.56.35:30303", 
            "level": "info", 
            "num_connections": "int, e.g. 4 - number of other nodes this client is currently connected to", 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ - this is optional"
        }
    }, 
    {
        "notjson": {
            "comment": "not to be implemented by clients", 
            "logging_error": "", 
            "ts": "YYYY-MM-DDTHH:MM:SS.SSSSSSZ - this is optional", 
            "log_line": ""
        }
    }
]

[2/16/15, 8:11:27 AM] Note: you don't have to log the comment. timestamp and guuid are added by the logforwarder. "notjson" will wrap any non json deserizable log lines.

```