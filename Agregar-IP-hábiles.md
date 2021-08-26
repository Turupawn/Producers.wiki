`sudo nano /root/lacchain/config.toml`

```
## Uncomment the following lines to allow RPC from remote locations (risky)
host-whitelist=["*"]
rpc-http-host="0.0.0.0"
rpc-http-cors-origins=["*"]
graphql-http-host="0.0.0.0"
```