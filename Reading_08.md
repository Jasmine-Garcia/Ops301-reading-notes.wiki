# RADIUS Authentication

# *Computer Network | AAA (Authentication, Authorization and Accounting)*

### Explain each of the three A’s as you would to a non-technical family member. Use an analogy or a story.

**1. Authentication:** In simpler terms, this is the process of verifying a user in order for them to get into a network. For example, any time you enter a new country, they will need to review your passport and give you a stamp of approval to enter.

**2. Authorization:** In simpler terms, this is the process of giving a user access once in a network. For example, even though you might have gotten your passport reviewed and stamped for approval you might not be able to apply for a job as a visitor and will need to apply for a visa in addition which will need to be approved by the country's government. 

**3. Accounting:** In simpler terms this is the process of monitoring user's access once they're in the network and utilizing different forms of access and resources. For example, in this case, the entity or people monitoring outside visitors or tourists might be Interpol if let's say they were in Europe. 

### What should the administrator do if the ACS server fails to authenticate a user during AAA implementation?
- If the ACS server fails to authenticate, the administrator should mention using the local database of the device as a backup, in the method list, to implement AAA.

### What is the role of the NAS in the AAA implementation using an ACS server? Use a diagram.
- The client or Network Access Server (NAS) sends authentication requests to the ACS server and the server takes the decision to allow the user to access the network resource or not according to the credentials provided by the user. 

# *RADIUS (Remote Authentication Dial-In User Service)*

### What are the benefits of using RADIUS for authentication and authorization?
- It enables companies to main user profiles in a central database that all remote servers can share. The central database offers companies better security, it also enables the implentation of policies that can be applied to a single administered network point, and it's budget friendly in the way that its easier to keep track of billing for network usage access and usage. 

### What is RADIUS and what does it stand for?
- Radius stands for Remote Authentication Dial-In User Service. It's a client-server protocol and software that offers remote access servers to talk with central server to berify dial in users and let them accesss a requested system or service. 

### Research: What encryption algorithms does RADIUS use?
- According to [Oracle](https://docs.oracle.com/cd/E19957-01/805-6061/archi-19/index.html), RADIUS uses MD5, XORing with a shared secret. Although according to ChatGBT, it explains that It's important to note that the choice of encryption algorithms may vary depending on the specific RADIUS implementation, configuration, and security requirements. Organizations can choose the appropriate encryption algorithms based on their security policies and the compatibility between the RADIUS client and server components. Therefore, this can include: password encryption, TLS, IPSsec, or EAP.

## Things I want to know more about
The last question, on Oracle's website, it said a shared secret..what is the shared secret..unless it's what chat GBT sort of explained. 
