# Network Address Translation

# *Network Address Translation (NAT)*

### 1. What is the main purpose for implementing NAT on a network?

- The main purpose is to allow multiple devices to access the internet through a single public address. This happens by the translation of a private address to a public address is needed.

### 2. At what layer of the OSI model does NAT happen?
- NAT happens in layer 3 which is the network layer. 

### 3. What happens to packets when NAT runs out of addresses in the pool of available IPs?
- Packets will be dropped and an Internet Control Message Protocol (ICMP) host unreachable packet to the destination is sent. 

### 4. What disadvantage does using NAT pose for routers?
- Translation results in switching path delays. 
 
- Certain applications will not function while NAT is enabled. 
 
- Complicates tunneling protocols such as IPsec. 
 
- Also, the router being a network layer device, should not tamper with port numbers(transport layer) but it has to do so because of NAT. 

### Non-Question Notes:

### Advantages of NAT:
- NAT conserves legally registered IP addresses. 
 
- It provides privacy as the device’s IP address, sending and receiving the traffic, will be hidden. 
 
- Eliminates address renumbering when a network evolves. 

###  NAT inside and outside addresses:
- Inside refers to the addresses which must be translated. Outside refers to the addresses which are not in control of an organization. These are the network Addresses in which the translation of the addresses will be done.

### Inside local address:
- An IP address that is assigned to a host on the Inside (local) network. The address is probably not an IP address assigned by the service provider i.e., these are private IP addresses. This is the inside host seen from the inside network. 

### Inside global address
– IP address that represents one or more inside local IP addresses to the outside world. This is the inside host as seen from the outside network. 

### Outside local address 
– This is the actual IP address of the destination host in the local network after translation. 

### Outside global address 
– This is the outside host as seen from the outside network. It is the IP address of the outside destination host before translation. 

### Summary
- This topic of NAT is important to the module we're discussing in class because it helps us increase our knowledge of security, routing (which has been difficult so far), and troubleshooting. It's not only useful for at home but especially for us who are preparing for a career / becoming proficient in IT.