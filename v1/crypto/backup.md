## Additional Information

The Fennel API supports Diffie-Hellman-based symmetric key encryption.

# Internal Key Management Functions

The API currently controls visibility of WhiteFlag messages through the use of APIGroup-specific keypairs. When you create an APIGroup through our dashboard at [https://api.fennellabs.com/dashboard/](https://api.fennellabs.com/dashboard/), you'll see a field at the top of the page listing "Public Key: None". Click on this to generate a keypair - only the public key is visible. The private key is locked to the database, or specific API calls which will be used for external key management in the future.

These keys will automatically be used to generate a shared symmetric encryption key any time a message is sent to your APIGroup.

Any time you want to send a private message to another APIGroup (or your own), you'll specify a recipient group in your request (see [requests/api.http](https://github.com/fennellabs/fennel-deploy/blob/main/fennel-service-api/requests/api.http) for examples of how to do this for different requests). The API will automatically generate a shared symmetric encryption key for the recipient group, encrypt the message with that key, and place a limitation on the API's copy of the message so that only the recipient will be able to see it in their received messages when calling the `get_signals` endpoint. The encrypted message itself will be committed to the chain, meaning that they'll only be retrievable through the below decode/decrypt endpoint if you are a member of the recipient group.

# WhiteFlag Crypto

## Encryption

Encryption is now available for all encoding functions. Simply call the `/v1/whiteflag/encode/` endpoint with the optional `recipient_group` parameter, which will inform the API which API group the message is intended for. It will use this information to negotiate the proper shared symmetric encryption key, and encrypt the message before returning it to you. You can then send the encrypted message to the API, and it will be stored on the chain in an encrypted state. The recipient group will be able to decrypt the message using the `/v1/whiteflag/decode/` endpoint.

Check out the [requests/api.http](https://github.com/fennellabs/fennel-deploy/blob/main/fennel-service-api/requests/api.http) file for examples of how to use this endpoint.

## Decryption

Anywhere you're decoding a WhiteFlag message, you can now optionally decrypt it as well. This is done by calling the `/v1/whiteflag/decode/` endpoint with the optional `sender_group` parameter, which will inform the API which API group the message was sent by. It will use this information to negotiate the proper shared symmetric encryption key, and decrypt the message before returning it to you.

Check out the [requests/api.http](https://github.com/fennellabs/fennel-deploy/blob/main/fennel-service-api/requests/api.http) file for examples of how to use this endpoint.

# Compound Endpoints

The API has a handful of more complex endpoints that carry out several WhiteFlag operations at once, and also support privacy functionality. As above, any time you're encoding a WhiteFlag message, you can optionally encrypt it as well. Any time you're decoding a WhiteFlag message, you can optionally decrypt it. These endpoints are:

* `/v1/whiteflag/encode_list/`
* `/v1/whiteflag/decode_list/`
* `/v1/whiteflag/send_signal_with_annotations/`

Check out the [requests/api.http](https://github.com/fennellabs/fennel-deploy/blob/main/fennel-service-api/requests/api.http) file for examples of how to use these endpoints.

The `/v1/fennel/send_new_signal/` endpoint also supports an optional `recipient_group` parameter, which will inform the API which API group should be able to retrieve that message from the API. This does not encrypt the message, and as such is intended to be used in conjunction with other views to send an already-encrypted message.

# NOTE

There are also other endpoints for encryption and decryption which will give you different levels of control over what happens to the message, but are intended for lower-level access to the cryptography process. These are documented in the API reference as well.