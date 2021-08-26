Accedemos a nuestro nodo ya sea por putty o via ssh.

`ssh -i yourkey.pem forge@147.182.178.194`

Una vez dentro del servidor editamos el archivo de configuración de Lacchain.

`sudo nano /root/lacchain/config.toml`

Agregamos las IPs entre comillas dobles y separadas por comas en el campo `host-whitelist` como en el ejemplo.

```
## Uncomment the following lines to allow RPC from remote locations (risky)
host-whitelist=["41.12.54.12", "65.23.65.12"]
#rpc-http-host="0.0.0.0"
rpc-http-cors-origins=["*"]
#graphql-http-host="0.0.0.0"
```

Guardamos con `CTRL+O` y salimos con `CTRL+X`

Ahora reiniciamos el servidor:
`service pantheon restart`