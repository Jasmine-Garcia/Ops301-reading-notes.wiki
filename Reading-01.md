# Readings: Network Traffic Analysis with Wireshark

# *Layers of OSI Model*

### 1. What does “OSI” stand for?
- OSI stands for Open Systems Interconnection.

### 2. List the 7 layers of the OSI model and what each one is responsible for.
- **Layer 1- Physical Layer:** This layer is responsible for the physical connection between devices. Some of its functions include bit synchronization (provides a click that is in charge of both the sender and receiver at the bit level), bit rate control (provides the transmissions rate in the number of bits per second), physical topologies (provides specifications on the different devices and nodes arranged in a network, and transmission mode (provides defining on how the data flows between to connected devices. 

- **Examples:** Hub, Repeater, Modem, and Cables are Physical Layer devices. 

- **Layer 2- Data Link Layer (DLL):** This layer is responsible for the node-to-node delivery of a message. This layer is divided into two sublayers, **logical link control (LLC)** and **Media Access Control (MAC)**. Its functions include framing (provides a way for a sender to transmit a set of bits that are meaningful to the receiver), physical addressing (after creating frames, provides the Data link layer adds physical addresses (MAC addresses) of the sender and/or receiver in the header of each frame), error control (provides the mechanism of error control in which it detects and retransmits damaged or lost frames), flow control (provides consistency on both sides else the data may get corrupted thus, flow control coordinates the amount of data that can be sent before receiving an acknowledgment), access control (provides determining of which device has control over the channel at a given time. 

- **Examples:** packet in the Data Link layer is referred to as Frame, data Link layer is handled by the NIC (Network Interface Card), and device drivers of host machines, and switch & Bridge are Data Link Layer devices.

- **Layer 3- Network Layer:** This layer works for the transmission of data from one host to the other located in different networks. It's functions include routing (the network layer protocols determine which route is suitable from source to destination) and logical addressing (identifies each device on Internetwork uniquely, the network layer defines an addressing scheme).

- **Examples:** segment in the Network layer is referred to as Packet and Network layer is implemented by networking devices such as routers.

- **Layer 4- Transport Layer:** This layer provides services to the application layer and takes services from the network layer.
- **Layer 5- Session Layer:**
- **Layer 6- Presentation Layer:**
- **Layer 7- Application Layer:**

### 3. Distinguish which layers are the “hardware layers”, and which layers are the “software layers”. What does that even mean?
- 

### 4. How can the OSI model be used in troubleshooting?
- I think the OSI model can be used in troubleshooting very well. Especially to determine where exactly there might've been a disruption in a home, office, or school network. 

# *What Is Wireshark and How Is It Used?*

### 1. Feel free to stop at “How to Use Wireshark”
- 

### 2. What is Wireshark?
- Wireshark is a network protocol analyzer, or an application that captures packets from a network connection, such as from your computer to your home office or the internet. 

### What is a packet?
- Packet is the name given to a discrete unit of data in a typical Ethernet network.

### What 3 high-level things does Wireshark accomplish? How could these be used for nefarious purposes? For benevolent purposes?
- **Packet Capture:** Wireshark listens to a network connection in real time and then grabs entire streams of traffic – quite possibly tens of thousands of packets at a time.

- **Filtering:** Wireshark is capable of slicing and dicing all of this random live data using filters. By applying a filter, you can obtain just the information you need to see.

- **Visualization:** Wireshark, like any good packet sniffer, allows you to dive right into the very middle of a network packet. It also allows you to visualize entire conversations and network streams.

## Things I want to know more about



