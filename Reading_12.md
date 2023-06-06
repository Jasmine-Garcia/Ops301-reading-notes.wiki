# Domain Controller

# *What is a Windows Domain and How Does It Affect My PC?*

### **1. Explain the role of a Domain Controller?**
- A domain controller is a server that assists with a Windows Server's operating system. It mainly manages and controls access to a network.

### **2. What is the benefit of being able to login with the same username and password on any computer joined to the domain? What are the security risks?**
- The benefit is allowing businesses or schools to flexibly/remotely manage computers they provide to their employees or students since the computers are managed by the domain controller and not the own local user accounts. If there are any worries of a user making any adjustments, network admins can override any local settings by changing group policy settings.

### **According to ChatGBT, there are 7 security risks to consider:**

- **Domain Credential Compromise** which is when an attacker gains illegal access to domain credentials and as a result take over multiple resources within the domain, compromising confidential information.

- **Pass-the-Hash Attacks** happens when user information is stored in the form of hashes. Attackers who gain access to these hashes can use  Pass-the-Hash to authenticate themselves as legitimate users and escalate their privileges.

- **Domain Controller Compromiser** when an attacker gains control over the domain controller, manipulate user accounts, modify access controls, and compromise the entire domain.

- **Group Policy Manipulation** happens when domain-joined computers rely on Group Policies to enforce security configurations and settings. If an attacker gains control over Group Policy settings, they can manipulate these policies to weaken security measures or share malicious software across the domain.

- **Trust Relationships** happen when domains can establish trust relationships with other domains or external entities. If an attacker compromises a trusted domain, they may be able to exploit the trust relationship to gain illegal access to resources within the target domain.

- **Insider Threats** happen in a domain-joined computer setting and when an administrator abuses their privileges or their credentials are compromised, they can pose a significant security risk by accessing or modifying sensitive information.

- **Domain Enumeration** happens when attackers can perform reconnaissance activities to gather information about the domain structure, user accounts, and network resources. This information can be used to plan targeted attacks or exploit vulnerabilities within the domain environment.

### **3. Describe how group policies are used in domains?**
- Group policies are created by Network Administrators. Any computer that belongs to the domain will adhere to the group settings which will help override any setting the user might've specified on the PC. Therefore, the organization is managing and configuring that computer belonging to that domain remotely. There will be specific computer and user configurations set up in group policy settings. 

### **4. In what other ways can you think of that domains could be used beyond what was presented in the reading?**
- Aside from what was presented in the reading. The other domains I'm familiar with are domains that folks might use for their personal website, blog, or email address. 

### **Summary/Things I Want To Know More About:**

- During these last few months, I've seen tik toks of people, unfortunately, being laid off from their tech jobs. In some of these tik toks, I noticed how they would show themselves as no longer being able to log into their work laptop anymore. Sometimes that would be the way they find out that they were let go which is really horrible..and I think a poor way of communicating termination. But after reading these articles and working on lab 11-13 AND listening to a few podcast episodes of Darknet Diaries, I now see why they might've done this from a security standpoint. I guess why question here is, was this from a security standpoint or were these companies not putting in the effort of providing an ethical termination?
