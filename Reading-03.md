# *Network Segmentation*

# *Reading: CIDR Block Notation Explained in 2 Minutes*

### **What is CIDR notation? a CIDR block?**
- CIDR notation is a way of showing a CIDR block, which is a range of IP addresses. When creating a network, the goal is to make sure there are enough available IP addresses for your use case, without making the CIDR block too large.

### **How many octets are found in an IPv4 address?**
- Four 8-bit decimal numbers or octets separated by dots.
- Example: 127.0.0.1 (localhost on most systems). An 8-bit number when represented in the decimal system as opposed to binary has a range of 0–255.

### **Setting binary aside and using the decimal system, what is the range of numbers found in an octet?**
- So all four octets together add up to 32 bits, for a range of 0.0.0.0–255.255.255.255. In CIDR notation, this full range would be represented as 0.0.0.0/0.

### **What does the final digit after the “/” represent in an IPv4 address?**
- The final digit after the “/” represents how many bits make up the mask.

### **How many IP addresses are in the CIDR block 10.0.0.0/24?**
-  256 IP addresses.

# *Reading: What Is Network Segmentation and Why It Matters?*

### **In your own words, describe network segmentation:** 
- This means that the network is split up by tools like bridges, switches, and routers. 

### **Network segmentation isn’t important as long as the network is using a well-configured firewall. Do you agree? Why or why not?**
- I don't agree because you can never be too safe. It's important and necessary to take additional steps for protection. According to the article, if an enterprise's network has network segmentation along with a firewall, this will create another hurdle for an unethical hacker to get into the network which can prevent them from going any further. For example, in real life, statistically a burglar would be less likely to burglarize a home with a dog because that's one additional hurdle compared to a house that doesn't have a dog who will bark and bring in attention. 

### **What is a screened subnet?**
- This includes the subnetworks that expose externally facing systems – where the handshakes take place on your network. 
- **Example:** it may include public-facing websites or other resources accessible via the internet. You want to separate things that the public can access from your local area network (LAN) and internal data that needs to be protected.

### **Cameras, ID card scanners, locked doors, and biometrics are just a few examples of what type of security?**
- Traditional Physical Security

### **Summary:** 
- Network segmentation is important to this module because it's going to be a big part of being able to secure our network or our employer's network when we might be working in he field because I think the most important aspect is prevention. 