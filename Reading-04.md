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

### Non-Question Notes:
- I never exactly paid attention to the adapter part when setting up a new server in the virtual box but it looks like the default one has been: Intel PRO/1000 MT Desktop (82540EM) which according to the article works perfectly with Windows Vista and newer Windows versions. Most Linux distributions support this adapter as well.

- You can edit VirtualBox network settings in the command line if you're unable to use the GUI or don't want to use it

- To add a new NAT network with VBoxManage by using the command: VBoxManage natnetwork add –netname natnet1 –network “192.168.22.0/24” –enable

- To configure a VM network adapter in order to use the NAT Network mode with VBoxManage, run the following command: VBoxManage modifyvm VM_name –nic1 natnetwork

- The main difference between NAT and NAT network is that NAT translates private IPs to public IP]s, while NAT network is a virtual network used by VMs to access the internet through a single public IP. NAT can be used in both physical and virtual network environments, while NAT network is specific to virtual environments.

## Things I want to know more about:

- Difference between Intel Pro 1000 T Server and Intel Pro 1000 MT Server?
- According to ChatGBT: the Intel PRO/1000 MT Server (82545EM) is a more advanced NIC than the Intel PRO/1000 T Server (82543GC), with better performance and more advanced features. However, the 82543GC may be a better choice for systems running older operating systems, or for those with less demanding network requirements.

### Summary: 

This topic matters to what we're discussing because we've we started using different virtual box network settings in 201 and we'll be continuing to use them as we move forward. So far we've mainly used NAT and Bridged. 