_New types:  register_request register_reply contact_query contact_request contact_reply contact_details_
# Used Algorithms and Standards
Each client has a [RSA](https://en.wikipedia.org/wiki/RSA_%28cryptosystem%29) public / private key pair.
Session keys are generated with [Diffie-Hellman-Merkle key exchange](https://en.wikipedia.org/wiki/Diffie–Hellman_key_exchange).
Messages are encrypted with [AES-256](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard)

# Packet Structure
A BBB packet always has the following layout:

`[request type / response type (1 byte)][message length (4 bytes)][message (X bytes]`

## Protocol procedure
![](https://i.imgur.com/dB6JSe5.png)

## Request And Response Types
|Value |Name             |Description      |
|--:   |--:              |--:              |
|`0x00`|register_request |Asks the server politely to register the given contact details  |
|`0x01`|register_reply   |The server accepts or declines the request|
|`0x10`|contact_query    |Asks the server to give out contact details for a given public key|
|`0x11`|contact_request  |Server asks a client if another client is allowed to contact it; already gives the other clients contact details|
|`0x12`|contact_reply    |The client accepts or declines the request|
|`0x13`|contact_details  |The server gives the client the requested contact details|


## Definition of "contact details"
IP and port for peer-to-peer communication