# Readings: Network Traffic Analysis with Wireshark

# *Layers of OSI Model*

### 1. What does “OSI” stand for?
- OSI stands for Open Systems Interconnection.

### 2. List the 7 layers of the OSI model and what each one is responsible for.

### **Layer 1- Physical Layer:** 

This layer is responsible for the physical connection between devices. Some of its functions include bit synchronization (provides a click that is in charge of both the sender and receiver at the bit level), bit rate control (provides the transmissions rate in the number of bits per second), physical topologies (provides specifications on the different devices and nodes arranged in a network, and transmission mode (provides defining on how the data flows between to connected devices. 

- **Examples:** Hub, Repeater, Modem, and Cables are Physical Layer devices. 

### **Layer 2- Data Link Layer (DLL):** 

This layer is responsible for the node-to-node delivery of a message. This layer is divided into two sublayers, **logical link control (LLC)** and **Media Access Control (MAC)**. Its functions include framing (provides a way for a sender to transmit a set of bits that are meaningful to the receiver), physical addressing (after creating frames, provides the Data link layer adds physical addresses (MAC addresses) of the sender and/or receiver in the header of each frame), error control (provides the mechanism of error control in which it detects and retransmits damaged or lost frames), flow control (provides consistency on both sides else the data may get corrupted thus, flow control coordinates the amount of data that can be sent before receiving an acknowledgment), access control (provides determining of which device has control over the channel at a given time. 

- **Examples:** packet in the Data Link layer is referred to as Frame, data Link layer is handled by the NIC (Network Interface Card), and device drivers of host machines, and switch & Bridge are Data Link Layer devices.

### **Layer 3- Network Layer:** 

This layer works for the transmission of data from one host to the other located in different networks. It's functions include routing (the network layer protocols determine which route is suitable from source to destination) and logical addressing (identifies each device on Internetwork uniquely, the network layer defines an addressing scheme).

- **Examples:** segment in the Network layer is referred to as Packet and Network layer is implemented by networking devices such as routers.

### **Layer 4- Transport Layer:** 

This layer provides services to the application layer and takes services from the network layer. It's functions include Segmentation and Reassembly (accepts the message from the (session) layer, and breaks the message into smaller units) and Service Point Addressing (delivers the message to the correct process, the transport layer header includes a type of address called service point address or port address). 

- **Examples:** the data in the Transport Layer is called Segments, the transport layer is operated by the Operating System. It is a part of the OS and communicates with the Application Layer by making system calls, the transport layer is called as Heart of the OSI model. 

### **Layer 5- Session Layer:** 

This layer establishes the connection, maintenance of sessions, and authentication, and also ensures security. Its functions include session establishment, maintenance, and termination (allows the two processes to establish, use and terminate a connection), Synchronization (this allows a process to add checkpoints that are considered synchronization points in the data), Dialog Controller (allows two systems to start communication with each other in half-duplex or full-duplex). 

### **Layer 6- Presentation Layer:** 

This layer is also called the Translation layer. The data from the application layer is extracted here and manipulated as per the required format to transmit over the network. Its functions include translation (for example, ASCII to EBCDIC), Encryption/ Decryption (data encryption translates the data into another form or code, and Compression (reduces the number of bits that need to be transmitted on the network).

### **Layer 7: Application Layer:** 

This layer is at the very top of the OSI Reference Model stack of layers, we find the Application layer which is implemented by the network applications. These applications produce the data, which has to be transferred over the network. Its functions include: Network Virtual Terminal, FTAM- File transfer access and management, Mail Services, and Directory Services

### 3. Distinguish which layers are the “hardware layers”, and which layers are the “software layers”. What does that even mean?
- I think the hardware layers include the physical layer and data link layer while the software layers include the rest of the layers in the OSI model. If I'm understanding correctly, the hardware layers include those that utilize hardware directly while the software layers are the laters that include the use of the network, and OS.

### 4. How can the OSI model be used in troubleshooting?
- I think the OSI model can be used in troubleshooting very well. Especially to determine where exactly there might've been a disruption in a home, office, or school network. 

# *What Is Wireshark and How Is It Used?*

### 1. Feel free to stop at “How to Use Wireshark”

### 2. What is Wireshark?
- Wireshark is a network protocol analyzer, or an application that captures packets from a network connection, such as from your computer to your home office or the internet. 

### What is a packet?
- Packet is the name given to a discrete unit of data in a typical Ethernet network.

### What 3 high-level things does Wireshark accomplish? How could these be used for nefarious purposes? For benevolent purposes?
- **Packet Capture:** Wireshark listens to a network connection in real time and then grabs entire streams of traffic – quite possibly tens of thousands of packets at a time.

- **Filtering:** Wireshark is capable of slicing and dicing all of this random live data using filters. By applying a filter, you can obtain just the information you need to see.

- **Visualization:** Wireshark, like any good packet sniffer, allows you to dive right into the very middle of a network packet. It also allows you to visualize entire conversations and network streams.

### **SUMMARY:** 

Overall, I think these topics are important to the materials we will discuss in this class because in order to be able to troubleshoot a network, we'll need to know the network inside and out.

## Things I want to know more about:
- How to troubleshoot utilizing the information we talked about. 



