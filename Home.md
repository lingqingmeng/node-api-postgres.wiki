### getVersion

Returns the current versions running on the node

#### Parameters:

None

#### Results:

The result field will be a JSON object with the following fields:

   * `solana-core`, software version of this API server
   * `feature-set`, unique identifier of the current software's feature set


#### Example: 

Request: 

```zsh
curl http://localhost:8899 -X POST -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1, "method":"getVersion"}'
```