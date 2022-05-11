# API DOCUMENTATION

Our nodes accept HTTP requests using the [JSON-RPC 2.0](https://www.jsonrpc.org/specification) specification.

## Methods 


### createPdf

Updates the PDF stored in the database. Updated PDF will typically include a key signed by the user's blockchain wallet address. 

#### Parameters:

   * `encoding`: <string> - (optional) Encoding used for the transaction data. Either "base58" (slow, DEPRECATED), or "base64". (default: "base58").
   * `header`, header fields for an OAuth registered account

#### Results:

The result field will be a JSON object with the following fields:

   * `jsonrpc`, unique identifier of the current software's feature set
   * `result`, result receipt of the hash

#### Example: 

Request: 

```zsh
curl -X POST https://content.ondecentral.com/v0/files/upload \
    --header "Authorization: Bearer <ACCESS_TOKEN>" \
    --header "Decentral-API-Arg: {\"path\": \"/Accounting/forms/f1040-X.pdf\"}" \
    --header "Content-Type: application/octet-stream" \
    --data-binary @f1040-X.pdf
```


Result:  

```zsh
{
  "jsonrpc": "2.0",
  "result": "2id3YC2jK9G5Wo2phDx4gJVAew8DcY5NAojnVuao8rkxwPYPe8cSwE5GzhEgJA2y8fVjDEo6iR6ykBvDxrTQrtpb",
  "id": 1
}
```

### savePdf

Updates the PDF stored in the database

#### Parameters:

   * `encoding`: <string> - (optional) Encoding used for the transaction data. Either "base58" (slow, DEPRECATED), or "base64". (default: "base58").
   * `header`, header fields for an OAuth registered account

#### Results:

The result field will be a JSON object with the following fields:

   * `jsonrpc`, unique identifier of the current software's feature set
   * `result`, result receipt of the hash

#### Example: 

Request: 

```zsh
curl -X PUT https://content.ondecentral.com/v0/files/upload \
    --header "Authorization: Bearer <ACCESS_TOKEN>" \
    --header "Decentral-API-Arg: {\"path\": \"/Accounting/forms/f1040.pdf\"}" \
    --header "Content-Type: application/octet-stream" \
    --data-binary @f1040.pdf
```


Result:  

```zsh
{
  "jsonrpc": "2.0",
  "result": "2id3YC2jK9G5Wo2phDx4gJVAew8DcY5NAojnVuao8rkxwPYPe8cSwE5GzhEgJA2y8fVjDEo6iR6ykBvDxrTQrtpb",
  "id": 1
}
```

### getVersion

Returns the current versions running on the node

#### Parameters:

None

#### Results:

The result field will be a JSON object with the following fields:

   * `api-server`, software version of this API server
   * `jsonrpc`, unique identifier of the current software's feature set


#### Example: 

Request: 

```zsh
curl http://localhost:9001 -X POST -H "Content-Type: application/json" \
  -d '{"jsonrpc":"2.0","id":1, "method":"getVersion"}'
```


Result:  

```zsh
{ "jsonrpc": "2.0", "result": { "api-server": "1.1.1" }, "id": 1 }
```