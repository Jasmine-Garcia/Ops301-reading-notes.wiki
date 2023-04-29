# *Network Segmentation*

# *Reading: CIDR Block Notation Explained in 2 Minutes*

**### What is CIDR notation? a CIDR block?**
- CIDR notation is a way of showing a CIDR block, which is a range of IP addresses. When creating a network, the goal is to make sure there are enough available IP addresses for your use case, without making the CIDR block too large.

**### How many octets are found in an IPv4 address?**
- Four 8-bit decimal numbers or octets separated by dots.
- Example: 127.0.0.1 (localhost on most systems). An 8-bit number when represented in the decimal system as opposed to binary has a range of 0–255.

**### Setting binary aside and using the decimal system, what is the range of numbers found in an octet?**
- So all four octets together add up to 32 bits, for a range of 0.0.0.0–255.255.255.255. In CIDR notation, this full range would be represented as 0.0.0.0/0.

**### What does the final digit after the “/” represent in an IPv4 address?**
- The final digit after the “/” represents how many bits make up the mask.

**### How many IP addresses are in the CIDR block 10.0.0.0/24?**
-  256 IP addresses.

# *What Is Network Segmentation and Why It Matters?*

-**In your own words, describe network segmentation:** This means that the network is split up by tools like bridges, switches, and routers. 

- Network segmentation isn’t important as long as the network is using a well configured firewall. Do you agree? Why or why not?
What is a screened subnet?
Cameras, ID card scanners, locked doors and biometrics are just a few examples of what type of security?
