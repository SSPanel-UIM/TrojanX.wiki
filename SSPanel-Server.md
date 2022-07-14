## Features

- Speed limit per user
- User IP report
- User online IP limit

## Command

`trojan <config path>`

## Configuration

``` json
{
    "log_level": "info",
    "listen": [
        "0.0.0.0:443"
    ],
    "id": 1,
    "key": "example-key",
    "base_url": "https://example.com/mod_mu",
    "duration": 60,
    "fallback": {
        "reject"
    },
    "alpn_fallback": {
        "h2": {
            "connect": "127.0.0.1:81"
        },
        "http/1.1": {
            "proxy": "127.0.0.1:80"
        },
    },
    "tls": {
        "servers": {
            "example.com": {
                "cert_chain": "cert.pem",
                "priv_key": "priv.pem"
            },
            "default": {
                "cert_chain": "cert.pem",
                "priv_key": "priv.pem"
            }
        },
        "alpn": [
            "h2",
            "http/1.1"
        ],
        "max_early_data": 16384,
        "session_cache_size": 1024,
        "max_fragment_size": 1460,
        "prefer_server_cipher": true
    }
}
```

### Explain

- `log_level`: off, warn, info, debug, trace
- `listen`: server listen address(es)
- `id`: node id
- `key`: node api key
- `base_url`: in most case, it should be like `https://example.com/mod_mu`
- `duration`: update duration in seconds (default: 90)
- `fallback`: default fallback policy (default: reject)
- `alpn_fallback`: fallback policy for specified alpn (default: no specify)
- `servers`: domain - cert_chain & private key. `defualt` is for not found client provided sni.
- `alpn`: server provided alpn (default: empty)
- `max_early_data`: early data max size, set to 0 to disable (default: 0)
- `session_cache_size`: server session max cache size. (default: 0, no cache)
- `max_fragment_size`: TLS max fragment size, set to TCP MSS would improve latency. (default: 64KiB)
- `prefer_server_cipher`: ignore client cipher order (default: false)