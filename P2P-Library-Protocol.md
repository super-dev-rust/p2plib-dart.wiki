# Introduction

The P2P protocol, implemented in Dart language, provides a way to establish connection between peers and exchange messages in a special format. It's based fully on UDP, so all connection- and session-controls must be implemented either in the protocol, or in the higher levels.


# Packet Structure

Peers using the P2P protocol exchange packets of such structure:
```
 0               1               2               3               4               5               6               7
 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7 0 1 2 3 4 5 6 7
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
| Forwards Count |  Packet Type  |                                          Issued At                                           |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                           Message ID                                                          |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                                                                                               |
|                                                                                                                               |
|                                                                                                                               |
|                                                         Source Peer ID                                                        |
|                                                                                                                               |
|                                                                                                                               |
|                                                                                                                               |
|                                                                                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                                                                                               |
|                                                                                                                               |
|                                                                                                                               |
|                                                       Destination Peer ID                                                     |
|                                                                                                                               |
|                                                                                                                               |
|                                                                                                                               |
|                                                                                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                                                                                               |
.                                                       Encrypted Payload                                                       .
.                                                                                                                               .
|                                                                                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
|                                                                                                                               |
|                                                                                                                               |
|                                                                                                                               |
|                                                           Signature                                                           |
|                                                                                                                               |
|                                                                                                                               |
|                                                                                                                               |
|                                                                                                                               |
+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+-+
```

- Forwards Count (1 byte)
  - how many times the packet was forwarded within the network

- Packet Type (1 byte)
  - `0` - regular packer
  - `1` - confirmable packet
  - `2` - confirmation of the received confirmable packet

- Issued At (6 bytes)
  - UNIX timestamp in ms precision

- Message ID (8 bytes)
  - a random unique number to identify the packet

- Source Peer ID (64 bytes)
  - concatenated encryption and signing keys of the Peer who sent the packet

- Destination Peer ID (64 bytes)
  - concatenated encryption and signing keys of the Peer for whom the packet was sent

- Encrypted Payload (0 or >48 bytes)
  - payload of the packet, encrypted by destination Peer's public key

- Signature (64 bytes)
  - signature of the whole Packet, produced with the source Peer's private signing key

# Protocol Operation

During the initialization phase, every Peer follows this procedure:
1. Initialize a pair of public and private Signing keys which will be used to Sign the Packets
2. Initialize a pair of public and private Encryption keys which will be used to Encrypt the payload of the Packets
3. (optional) Ping some bootstrap set of Peers and their Addresses, checking their availability and registering this Peer on their side
4. (optional) Start listening to the incoming Packets

When receiving a Packet, the Peer must:
1. Check the length of the datagram against the minimal possible length:
    - 208 bytes for the Packet without encrypted payload (header + signature)
    - 256 bytes for the Packet with encrypted payload (+48 bytes as a minimal payload length)
2. Check that the Packet's `Issued At` timestamp does not differ from the current timestamp of the Peer for more than 10 seconds
3. Drop the Packet if it's a duplicate of the already seen Packet
4. Verify the `Signature` of the Packet using the Source Peer's signing public key:
    - reset the `Forward Count` field back to 0
    - verify the `Signature` against the whole Packet
    - if the `Signature` is correct, and Peer or this address is unknown, memorize them
5. Check if the incoming Packet is designated for this Peer using the `Destination Peer ID` field:
    - if it's not designated for this Peer, and the `Forward Count` field does not exceed the maximum value, forward the Packet to the Destination Peer if their address is known
6. Decrypt the `Encrypted Payload` field of the Packet using this Peer's private encryption key if there's a payload
7. Check if the Packet is the Confirmation of the previously sent Packet using `Message Type` field:
    - if it is, acknowledge the confirmation (field `Message ID` will contain ID of the packet previously sent by this Peer) and drop the packet
8. Check if the Packet requires the Confirmation using `Message Type` field:
    - if it is, send a signed Packet without payload with `Message ID` equal to the `Message ID` of the received packet back to the Source Peer
9. Memorize or mark the address of the Source Peer with highest priority, so that messages to this Peer will firstly be sent to this address
10. Pass the decrypted payload of the Packet to the subscriber

When sending a Packet, the Peer must:
1. Build a set of Addresses to send the Packet to:
    - if Address of the Destination Peer is known and available, get this Address
    - if not, get Addresses of the Peers which have forward capability
2. Build the Packet structure:
    - `Forwards Count` -> 0
    - `Packet Type` -> 0 or 1, selected depending on whether the Packet should be confirmable or not
    - `Issued At` -> current timestamp
    - `Message ID` -> random-generated integer values
    - `Source Peer ID` -> signing and encryption public keys of this Peer
    - `Destination Peer ID` -> signing and encryption public keys of the Destination Peer
    - `Encrypted Payload` -> empty or the Packet's payload, encrypted by the Destination Peer's public encryption key
    - `Signature` -> sign the whole Packet with this Peer's private signing key
3. Send the Packet to one or more chosen Addresses (optionally with retries)

Lastly, the Peer may:
1. Keep track of routes (Addresses) to other Peers with their availability states:
    - if the Packet was received with a given Address from some Peer, this Address should be used as a first alternative when sending Packets to that Peer
    - if the Address wasn't used by the Peer for too long or it was unavailable when sending a Packet to, it should be forgotten
2. Implement the KeepAlive functionality to check Addresses' availability by sending an empty Packet to the Peers from time to time and not disappear from another Peer's Address list