# VPC

# *What is a virtual private cloud (VPC)?*

*A virtual private cloud (VPC) is a private cloud hosted within a public cloud.

### 1. How can one host within a VPC any services that need to be public?
- One can host a public subnet and a private subnet within a VPC at the same time. That way you can have specific users to access specific services.

### 2. What are examples of services that would live in the publicly-accessible part of the VPC? 
*According to ChatGBT:

**Publicly-accessible services:**

- Web servers: Websites or web applications that need to be accessible over the public internet are typically hosted in the publicly-accessible part of the VPC. Users can access these services through the internet using their web browsers.

- Load balancers: Public-facing load balancers distribute incoming network traffic to multiple instances of an application or service hosted in the VPC. They act as an entry point for the public to access the services behind them.

- Content Delivery Networks (CDNs): CDNs cache and distribute static content, such as images, videos, or files, across multiple geographically distributed servers. CDNs are often used to improve the performance and availability of websites or applications by bringing the content closer to the end-users.

**Privately-accessible services:**

- Database servers: Databases, such as MySQL, PostgreSQL, or MongoDB, often reside in the privately-accessible part of the VPC. They store sensitive data and are typically not directly exposed to the public internet. Access to these databases is usually restricted to specific applications or services within the VPC.

- Application servers: Backend application servers that process business logic or handle data processing tasks are commonly placed in the privately-accessible part. They communicate with other services or databases within the VPC but are not directly reachable from the public internet.

- Internal APIs: Services that provide internal APIs or microservices used by other components within the VPC are often kept private. These APIs enable communication and data exchange between different parts of an application or service architecture.

### 3. What are the trade-offs of using a VPC vs traditional infrastructure?

- Better overall ability because a VPC is hosted by a public cloud provider, customers can add more computing resources on demand.

- Easy hybrid cloud deployment because it's easier to connect a VPC to a public cloud or to on-premises infrastructure via the VPN. 

- Better performance: Cloud-hosted websites and applications typically perform better than those hosted on local on-site servers.

- Better security: The public cloud providers that offer VPCs have more resources for updating and maintaining the infrastructure, especially for small and mid-market businesses. This is less of an advantage for large enterprises or companies that face extremely tight data security regulations.



