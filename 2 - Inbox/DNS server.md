#systemdesign #backend 

## **Testing in local**
`echo "Your Message" | nc -u 127.0.0.1 2053`


netcat reference -> https://www.geeksforgeeks.org/practical-uses-of-ncnetcat-command-in-linux/

```md
nc [options] [hostname] [port]

[options] -> customise behavior of nc command (verbose, timeout for connection)
[hostname] -> target ip address or hostname
[port] -> port number of target
```
### **Options**
-l : listen mode
-p : specify port number
-v : verbose
-z : scan for open ports
-w : set timeout for connection
-q : specify delay before closing the connection
-u : tells to use UDP instead of default TCP.


## DNS server
- translate domain names to ip addresses
- phonebook of the internet

#### How dns server resolves DNS query?
- 4 servers
  - recursive resolver 
	  - server that receives request from DNS client
	  - makes request to other 3 types of  DNS servers to resolve the query
	  - 
  - root nameservers 
	  - responds with the address of TLD server
	  - 
  - TLD nameservers
	  - responds with the address of domain's authoritative server
  - authoritative nameservers
	  - responds with the IP address of origin server


