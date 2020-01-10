Blubbel works without a central server. Well, it needs a central server _(we call it dorie because it forgets everything)_ to establish a connection between clients, but the messaging itself will be handled by the clients on their own (peer-to-peer).

Questions we need to answer
* How do the users authentificate each other and encrypt the messages?
  * NFC / QR-Code / ???
* How are the connections established?
  * dorie arranges how the users can find each other
  * messages can only be sent when both clients are online
  * traffic via TOR?