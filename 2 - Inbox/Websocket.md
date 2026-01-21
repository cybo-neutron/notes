---
noteID: 5bf96797-c42d-4c5b-9801-9e187cdfb33d
---
### References
https://developer.mozilla.org/en-US/docs/Web/API/WebSockets_API/Writing_WebSocket_servers
https://www.youtube.com/watch?v=2Nt-ZrNP22A
https://github.com/hassansin/go-websocket-echo-server/blob/master/ws.go
https://hassansin.github.io/implementing-websocket-protocol-in-go
https://datatracker.ietf.org/doc/html/rfc6455#section-5.4
https://medium.com/sessionstack-blog/how-javascript-works-deep-dive-into-websockets-and-http-2-with-sse-how-to-pick-the-right-path-584e6b8e3bf7





Check out how to implement websocket server from scratch in golang
[[Websocket in go]]

### Evoloution of HTTP
- **HTTP 1.0**
	- Every request from the client had to establish a TCP connection
	- steps
		- connection open
		- client makes request
		- server responds
		- connection close
- **HTTP 1.1**
	- `keep-alive` header was introduced
	- When a TCP connection was established, it could be kept open. Client can keep making requests as and when required.
	- the overhead of opening a connection on every request is eliminated
- **Websocket**
	- It uses HTTP 1.1 or higher to establish a connection
	- Once connection is made then communication can take place in both the directions
		- Both client and server can send message to each other
		- Bi-directional connection



### Websocket handshake

Client makes a HTTP request to the server to upgrade the connection

```http
GET /chat HTTP/1.1
Host: example.com:8000
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ==
Sec-WebSocket-Version: 13
```

On successful validation the client responds with `Switching Protocols` response
```http
HTTP/1.1 101 Switching Protocols
Upgrade: websocket
Connection: Upgrade
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=

```


**Use cases**
- Chatting
- Live feed
- Multiplayer games


Pros 
- full duplex (no polling)
- HTTP compatible
- Firewall friendly

Cons
- proxying is tricky
- layer 7 load balancing challenge
- stateful (difficult to horizontally scale)

Do you need websockets
- First ask yourself -> Do you really need bidirectional communication?
- Can **long polling** solve the problem?
- EventSource : If you only need one directional communication i.e the server to send data whenever any event occurs.


### Decoding payload length

read bits 9-15

- 125 or less -> this is the length
- 126 : read next 16 bits (2 bytes) and interpret as unsigned integer
- 127 : read next 64 bits (8 bytes) and interpret as unsigned integer



### Encoding message
- payload length
	- 125 or less -> no need to do anything
	- 125 < length < 2^16
		- make 2nd byte = 126
		- make length in 2 bytes slice
		- append length to the header
	- length > 2^16
		- 2nd byte = 127
		- convert length to 8 bytes slice
		- append length to the data

### Unmasking the payload

loop through the payload and xor each byte with the i%4 of the mask key
```
for i=0;i<len(payload);i++{
	payload[i] = payload[i] ^ mask[i%4]
}
```

- Masking is a security measure. It refrains malicious parties to predict data sent to server
- client generates cryptographically random masking key for each message


### Message Fragmentation
FIN 
- 0 : continuation
- 1 : last message 

Opcode
- `0x0` : continuation frame
- `0x1` : text payload
- `0x2`: binary payload
- `0x9` : Ping
- `0xA` : Pong
- `0x8` : Close 


## Ping and Pong

- Opcode for ping and pong
	- `0x9` : Ping
	- `0xA` : Pong

- max payload length of ping  and pong -> 125
- for ping send back the same payload data with pong
- 

### Closing connection

Opcode : `0x8`

- 
