
This page contains a list of major RLPx features and the current status of those features for client implementations.

## Network: poc8/9
Features which aren't implemented but should be in poc8 are noted in **bold**. Otherwise the features is to be implemented in poc9. Features which may go into poc9 but which do *not* require wireline protocol changes are notated as poc9+.

### Node Discovery
- Go [x] C++ [x] Py [ ]: udp addresses determined by socket address of revd Ping packets
- Go [x] C++ [x] Py [ ]: tcp addresses determined by contents of Ping packet
- Go [ ] C++ [ ] Py [ ]: tcp addresses are only updated upon receipt of Pong packet
- Go [x] C++ [x] Py [ ]: Signed discovery packets
- Go [x] C++ [ ] Py [ ]: **poc8** idle bucket refresh: for each bucket which, isn't empty or is empty and furthest away, and which hasn't been touched in 3600 seconds, pick a random value in the range of the bucket and perform discovery for that value
- Go [x] C++ [x] Py [ ]: **poc8** perform discovery protocol with a concurrency of 3
- Go [x] C++ [x] Py [ ]: **poc8** timeout any packet operation if response is not received within 300ms
- Go [ ] C++ [ ] Py [ ]: discovery performed via 8 bits-per-hop routing
- Go [ ] C++ [x] Py [ ]: **poc8** peer protocol maintains an ideal peer count

### Authentication Handshake
- Go [x] C++ [ ] Py [ ]: Initiation and Acknowledge implemented with ECIES std w/AES128-CTR for symmetric cipher
- Go [ ] C++ [x] Py [ ]: Initiation, Acknowledgement, and Authentication for unknown node
- Go [ ] C++ [ ] Py [ ]: Initiation, Acknowledgement, and Authentication for known node
- Go [ ] C++ [ ] Py [ ]: Derive shared secrets from handshake
- Go [ ] C++ [ ] Py [ ]: Move capabilities into authentication payload (replaces Hello packet)

### Framing
- Go [ ] C++ [ ] Py [ ]: basic frame, move protocol-type into frame header (replace magic sequence w/frame header)
- Go [ ] C++ [ ] Py [ ]: mac of header and frame
- Go [ ] C++ [ ] Py [ ]: chunking
- Go [ ] C++ [ ] Py [ ]: *poc9+* sequence-ids for non-chunked packets
- Go [ ] C++ [ ] Py [ ]: *poc9+* fair queueing
- Go [ ] C++ [ ] Py [ ]: static 1KB frame size
- Go [ ] C++ [ ] Py [ ]: *poc9+* dynamic framing

### Flow Control
- Go [ ] C++ [ ] Py [ ]: DeltaUpdate packet
- Go [ ] C++ [ ] Py [ ]: *poc9+* dynamic framing

### Encryption
- Go [ ] C++ [ ] Py [ ]: *poc9+* encryption (must increment protocol version)