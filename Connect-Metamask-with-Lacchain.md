Agregar Lacchain a Metamask

`sudo nano /etc/nginx/conf.d/ssl.conf`

```
server {

  listen 80;
  listen [::]:80;
  server_name 147.182.178.194;

  location ^~ /ws {
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header Host localhost;
      proxy_set_header X-NginX-Proxy true;
      proxy_pass http://localhost:4545;
  }

  location / {
      proxy_http_version 1.1;
      proxy_set_header Upgrade $http_upgrade;
      proxy_set_header Connection "upgrade";
      proxy_set_header X-Real-IP $remote_addr;
      proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
      proxy_set_header Host localhost;
      proxy_set_header X-NginX-Proxy true;
      proxy_pass http://localhost:4545;
      proxy_set_header  Access-Control-Allow-Origin *;
  }
}
```

`sudo nano /root/lacchain/config.toml`

```
## Uncomment the following lines to allow RPC from remote locations (risky)
host-whitelist=["*"]
rpc-http-host="0.0.0.0"
rpc-http-cors-origins=["*"]
graphql-http-host="0.0.0.0"
```

* Network Name: `Lacchain`
* New RPC URL: `http://147.182.178.194:4545`
* Chain ID: `648529`
* Currency Symbol: Vacío
* Block Explorer URL: `https://explorer.lacchain.net`

Documentacion

https://github.com/lacchain/besu-pro-testnet/blob/master/DEPLOY_APPLICATIONS.md