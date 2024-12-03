## High-level details

We will use an ephemeral Diffie-Hellman key in order to provide forward secrecy, over which account creation and sign-in protocols can be communicated. This will be a prerequisite for each and every functional API endpoint defined by the Java server.

Due to limitations of Internet, we will not use a websocket, although that would most definitely be a more effective mechanism! Instead, this will all be done via HTTP provided as a REST API. Thus, there will need to be a Java server-sided protocol, and a JavaScript client-sided protocol. The server will provide the public parameters of the session key, and both client and server will generate their own secret.

The use of DH to provide an additional layer of security atop HTTPS should be sufficient to deter attackers, as there is no data sensitive enough to warrant more costly protection.

## REST Endpoints

### Get DH Parameters

Method: `POST`

Route: `/account-ctl/1/secure-session/`

Input: `null`

Output:
 
```json
{
  "session-id": 1,
  "p": 23,
  "g": 5
}
```

In every other endpoint, including the other one in this document, the session ID will be passed as a header. You can see an example below.

### Submit Client Public Key

Suppose the client generates a secret, `4`. Then the client public key is `5 ** 4 mod 23`, which equals `4`.

Furthermore, the server generates a secret, `3`. Then the server public key is `5 ** 3 mod 23`, which equals `10`.

Method: `POST`

Route: `/account-ctl/1/pubkey/`

Input:

```json
{
  "client-public-key": 4
}
```

Headers:
* `SessionId: 1 `

Output:

```json
{
  "server-public-key": 10
}
```

This endpoint will allow for each party to determine their shared secret. This will be hashed with together with the session ID as a salt using SHA-2 to use as an 256-bit AES key.

Each other endpoint documented in this service will supply encrypted values, including an encrypted nonce which increases by one every request (and should be tracked by both the client and server).