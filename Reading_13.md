# Readings: Active Directory

# What is Active Directory?

**1. What exactly is “Active Directory” and are the key services it provides?**

- This is Microsoft’s directory and identity management service for Windows domain networks. The key services it provides are user authentication, user and group management, single sign-on, domain services, directory services, group policy management, DNS services, certificate services, lightweight directory access protocol, and federation services. 

**2. What are the differences between a domain, forest, and tree in Active Directory?**

-A domain is a collection of objects (e.g. users, devices) that share the same Active Directory database. A domain is identified by a DNS name like company.com.

- A tree is a collection of one or more domains with a contiguous namespace (they have a common DNS root name like marketing.company.com, engineering.company.com, and sales.company.com).

- A forest is a collection of one or more trees that share a common schema, global catalog, and directory configuration—but aren’t part of a contiguous namespace. The forest typically serves as the security boundary for an enterprise network.

**3. How can objects (e.g. users, devices) within a domain be grouped?**

- Objects within a domain can be grouped into organizational units (OUs) to simplify administration and policy management. Administrators can create arbitrary organizational units to mirror functional, geographical, or business structures, and then apply group policies to OUs to simplify administration. OUs also make it easier to delegate control over resources to various administrators.


**4. Explain the benefits of Active Directory, as you would to a family member.**

- By being able to provide **security** to a business this can help prevent malicious intentions to their network resources and in turn save them more mone because prevention is more budget-friendly than having to deal with the outcome of a security breach. 

-Extensibility 
Simplicity 
Resiliency