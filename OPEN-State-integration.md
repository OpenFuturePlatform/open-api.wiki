[Open State](https://github.com/OpenFuturePlatform/open-state/wiki) provides solution for tracking wallets. 
Utilizing this mechanism you can receive notifications on your endpoint, see your transactions full history 
and gain many other advantages.

Open api in this context is the middleware handler from third party requests (SDK, web ui). Both Open Api and 
Open State shares common security management. That means with credentials to Open Api you can access Open State also. On technical point 
there will be no unnessary authentications between this two services.

To start Open State tracking wallets, Open Api sends _PUT_ request to _/api/wallets_ endpoint
with json body
```json
{
    "address":"0x9d86b1b2554ec410eccffbf111a6994910111340",
    "webhhook":"https://www.openfuture.io/notification",
    "blockchain":"EthereumBlockchain"
}
```
It returns with body id attribute added
```json
{
    "id":"efgGSSopqrstuvwxyzABCD",
    "address":"0x9d86b1b2554ec410eccffbf111a6994910111340",
    "webhhook":"https://www.openfuture.io/notification",
    "blockchain":"EthereumBlockchain"
}

```
To update wallet information in Open State, Open Api sends _POST_ request to _/api/wallets/{id}_ endpoint
with json content. Where id parameter is the id of wallet in Open State

```json
{
    "webhhook":"https://www.openfuture.io/notification",
}
```

It returns with updated body

```json
{
    "id":"efgGSSopqrstuvwxyzABCD",
    "address":"0x9d86b1b2554ec410eccffbf111a6994910111340",
    "webhhook":"https://www.openfuture.io/notification",
    "blockchain":"EthereumBlockchain"
}
```

Definitions of the attributes in json content above:

- `id` 
- `address`
- `webhook`
- `blockchain`

See below general architecture of Open State integration:

[[/images/state_integration.png]]
