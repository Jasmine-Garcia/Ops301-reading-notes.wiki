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
TCP sends each packet in order, complete with error checking, verification, and a 3-way handshake to confirm each packet is successful.

UDP doesn’t have any error checking but tends to be faster. Live streaming and online video games often use UDP for this reason. UDP is a connectionless protocol, so programs that use UDP just send the data – and if you miss a packet, you will never get it again.

### **Non-question notes:**
- **Cyber Kill Chain:** The cyber kill chain is a series of steps that trace stages of a cyberattack from the early reconnaissance stages to the exfiltration of data. The kill chain helps us understand and combat ransomware, security breaches, and advanced persistent attacks (APTs).

# *Reading: Common Ports – N10-008 CompTIA Network+ : 1.5*

### **List and describe the ports used for the following:**

- **Telnet:** It sends this information across the network without any type of encryption. It is sent in the clear from one side of the network to the other.

- **SSH (Secure Shell):** This is a more secure protocol that is also referred to as Secure Shell which communicates over TCP port 22. 

- **DNS (Domain Name Server:** This turns domain names into IP addresses. 

- **SMTP (Simple Mail Transfer Protocol):** This is used to send and receive mail. 

- **HTTP (Hyper Text Transfer Protocol)** This protocol is used on the web and helps navigate from one page to another. 

- **HTTPS (Hyper Text Transfer Protocol Secure):** The same as above but securely!

- **RDP (Remote Desktop Protocol):** This is a way for network communication to securely work and helps network admins to remotely diagnose issues. 

- **Ping**: This allows us to send a signal to another machine. 

### **SUMMARY:** 

This is important to the module we are currently reviewing because we'll be needing to utilize these ports within our labs and in the future when we're working in the real world. 