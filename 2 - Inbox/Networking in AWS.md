---
noteID: 9db31288-eb8f-47e2-a512-96dd891d9ac3
---
#aws 

![[Networking in AWS.excalidraw]]





### Virtual Private Cloud (VPC)
- Key components of VPC
	- Subnets
		- Public subnet
			- connected to internet gateway
			- allows resources within it to access public internet
		- Private subnet
			- doesn't have a direct route to the public internet
			- requires NAT device to access to public internet
		- VPN-only subnet
			- 
		- Isolated subnet
	- Route tables
		- Public route table
		- Private route table
	- Gateway
		- connection point between VPC and the wider internet
		- Internet Gateway
		- NAT Gateway
	- Elastic IP addresses
		- static IP addresses that can be associated with an instance.
		- 
- Default VPC
	- VPC configuration
	- Default subnets
	- Internet gateway
	- Route configuration
	- Security Group and network ACL
	- DHCP options set








