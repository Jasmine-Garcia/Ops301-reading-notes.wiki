# Network scanning with NMAP

# *Reading: What is a Port Scanner and How Does it Work?* 

### **What is a port? Describe it with an analogy that would help a family member understand.**

- The article's definition of a port: a virtual location where networking communication starts and ends. There are two kinds of network ports: **TCP (Transmissions Control Protocol)** and **UDP (User Datagram Protocol)**

- Definition/explanation for family: A port is a virtual &/or physical entrance &/or exit for technologies to be able to talk to each other. An analogy that can be used is how cargo ships bring in or ship out goods from the port of Seattle. The goods can be network communication. 

### **What does a port scanner send to a port to check the current status?**

- A port scanner sends TCP or UDP network packets.

### **When a port scanner sends a request to connect, what are the three possible responses? Describe them.**

- The three responses that should be expected are:
  1. Open, Accepted: The computer responds and asks if there is anything it can do for you.
  2. Closed, Not Listening: The computer responds that “This port is currently in use and unavailable at this time.”
  3. Filtered, Dropped, Blocked: The computer doesn’t even bother to respond.

### **What is the difference between TCP and UDP?**

### **Non-question notes:**
- Cyber Kill Chain: The cyber kill chain is a series of steps that trace stages of a cyberattack from the early reconnaissance stages to the exfiltration of data. The kill chain helps us understand and combat ransomware, security breaches, and advanced persistent attacks (APTs).