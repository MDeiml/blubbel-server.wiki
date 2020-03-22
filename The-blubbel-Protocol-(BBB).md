_New types:  register_request register_reply contact_query contact_request contact_reply contact_details_

# Used Algorithms and Standards
Each client has a [RSA](https://en.wikipedia.org/wiki/RSA_%28cryptosystem%29) public / private key pair.
Session keys are generated with [Diffie-Hellman-Merkle key exchange](https://en.wikipedia.org/wiki/Diffie–Hellman_key_exchange).
Messages are encrypted with [AES-256](https://en.wikipedia.org/wiki/Advanced_Encryption_Standard)

# Packet Structure
A BBB packet always has the following layout:

`[request type / response type (1 byte)][message length (4 bytes)][message (X bytes]`

## Request And Response Types
|Value |Request       |Response         |
|--:   |--:           |--:              |
|`0x01`|Login         |Login accepted   |
|`0x02`|Start session |Session requested|
|`0x03`|Accept session|Session accepted |
|`0x04`|Message       |Message          |

## Request Types
### Login
A login must be requested after connecting before any other request type is allowed. The login message payload consists only of the users public key.
### Start session
A "Start session" request initiates the key exchange between two clients. The message consists of the other clients public key and g^a mod p encrypted with this clients public key, where g and p are the base and modulus of the DH key exchange and a is this clients secret.
### Accept session
A "Accept session" request from the other client must follow a "Start session" request. After this request a communication session should be open. The message consists of the public key of the client which initiated the request and g^b mod p encrypted with this clients public key. b is this clients secret.
### Message
A message can only be send to a client this client has a open session with. The message payload is the other client's public key followed by the message text encrypted with the key obtained with DH key exchange.

## Response Types
### Login accepted
The response for the "Login" request. This response contains no message.
### Login accepted
### Session requested
### Session accepted