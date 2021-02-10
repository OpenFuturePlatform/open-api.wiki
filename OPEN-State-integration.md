## Open State integration

[Open State](https://github.com/OpenFuturePlatform/open-state/wiki) provides solution for tracking wallets. 

To start OPEN State tracking wallets, OPEN API sends PUT request to /api/wallets  
with body
```json
{
    "address":"0x9d86b1b2554ec410eccffbf111a6994910111340",
    "webhhook":"https://www.openfuture.io/notification",
    "blockchain":"EthereumBlockchain"
}
```


[[/images/state_integration.png]]
