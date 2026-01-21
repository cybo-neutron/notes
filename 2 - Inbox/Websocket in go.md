---
noteID: c1add704-363e-4ca5-92a2-d723b1af7bb1
---
#golang #backend 

- handshaking
	- http request for websocket connection asking for upgrading connection
- http hijacking

`Sec-Websocket-Key` 
	- request header used in the Websocket opening **handshake** 
`Sec-Websocket-Accept`

1. Hijack http connection
2. Handshake
	1. Send response to the client
3. Connection established
4. Read incoming message in frames
5. Write outgoing data in frames


## Handshake
### Client handshake request
```http
GET /chat HTTP/1.1 
Host: example.com:8000 
Upgrade: websocket 
Connection: Upgrade 
Sec-WebSocket-Key: dGhlIHNhbXBsZSBub25jZQ== 
Sec-WebSocket-Version: 13
```
- GET request
- HTTP version should be 1.1 or greater
- Regular HTTP codes can only be used before the handshake.
- After handshake succeeds, different sets of codes are to be used.

### Server handshake response
```http
HTTP/1.1 101 Switching Protocols 
Upgrade: websocket 
Connection: Upgrade 
Sec-WebSocket-Accept: s3pPLMBiTxaQ9kYGzzhZRbK+xOo=


Sec-WebSocket-Accept  = base64 ( sha1_hash ( Sec-WebSocket-Key  + 258EAFA5-E914-47DA-95CA-C5AB0DC85B11 ))
```


## Decoding Payload

![[Pasted image 20250316140013.png]]
### Decoding payload length
read bits 9-15
- 125 or less -> this is the length
- 126 : read next 16 bits (2 bytes) and interpret as unsigned integer
- 127 : read next 64 bits (8 bytes) and interpret as unsigned integer

### Unmasking payload data

loop through the payload and xor each byte with the i%4 of the mask key
```
for i=0;i<len(payload);i++{
	payload[i] = payload[i] ^ mask[i%4]

}
```


## Encoding Payload





## Closing a websocket connection
