# Routing

### *Reading: VirtualBox Network Settings: Complete Guide*

### Which network mode in VirtualBox can be used to emulate unplugging the Ethernet cable from the network?
- Not attached which can be useful for testing. 

### Which network mode would be best if you wanted to run a server on a VM that could be fully accessible from your physical local area network?
- NAT (Network Address Translation).

### What are the three options of promiscuous mode and what does each do?
  1. Deny. Any traffic that is not intended to the virtual network adapter of the VM is hidden from the VM. This option is set by default.
  2. Allow VMs. All traffic is hidden from the VM network adapter except the traffic transmitted to and from other VMs.
  3. Allow All. There are no restrictions in this mode. A VM network adapter can see all incoming and outgoing traffic.

The Promiscuous mode can be used not only for the Bridged network mode, but also for NAT Network, Internal Network and Host-Only Adapter modes.

### What is Port Forwarding?
- This allows Internet traffic to flow to a certain computer or application more quickly and efficiently. 
