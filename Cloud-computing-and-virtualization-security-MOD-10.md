# Cloud Computing

***

Cloud computing is a model for enabling convenient, on demand network access to a shared pool of computing resources.

(the companies that offer cloud computing services are called 'Cloud Service Providers')


***


Cloud computing Cost savings is due to the following factors:

> -Elasticity and scalability (allowing for increased resources during peak traffic)

> -Pay per use (a pay as you go type model where you only pay for the computing resources that you use)

> -On demand (the user can make changes to the backend instantly without the drawback of taking their service offline to add resources)

> -Resiliency (as these services are hosted in datacenters that have the backing of large corporations, they are more secure)


***
## Types of Clouds

![image](https://github.com/user-attachments/assets/479436ab-8163-422d-88b3-57bb0aaae81b)


there are many different types of clouds, their configurations and security ranging

> Public cloud - services and infrastructure are offered to all users with access provided remotely through the internet

> Community cloud - A cloud that is only open to specific organizations that have common concerns

> Private cloud - Created, maintained, and only accessible through a private network (could be accessible through a VPN)

> Hybrid cloud - a combination of public and private clouds

(an example of a decentralized cloud)

![image](https://github.com/user-attachments/assets/7dfd49a9-2f82-4a78-9082-241cbb493b9a)


***

## Cloud locations


### On-premises

Computing resources located on the campus of the organization

Desktop computer, local area network, data center


***


### Off-premises 

A computing resource hosted and supported by a third party

Remote backup facility


***


### Fog 

A decentralized computing infrastructure in which data, compute capabilities, storage, and applications are located between the data source and the cloud

Automated guided vehicles on an industrial shop floor


***


### Edge 

Computing that is performed at or very near to the source of data instead of relying on the cloud or on-prem for processing

Internet of Things device


***


### Cloud 

A remote facility for computing 

Artificial intelligence processing engine


***

## Cloud Models

>Software as a Service (SaaS) – the vendor provides access to the vendor’s software applications running on a cloud infrastructure

>Platform as a Service (PaaS) – consumers install and run their own specialized applications on the cloud computing network

>Infrastructure as a Service (IaaS) – the vendor allows customers to deploy and run their own software, including OSs and applications

>Anything as a Service (XaaS) – a broad category of subscription services related to cloud computing


***

## Cloud Vulnerabilities

Unauthorized access to data >Improper cloud security configurations can result in data being left exposed

Lack of visibility >Organizations have limited or no visibility into the security mechanisms of the cloud provider and thus Cannot verify the data

Insecure APIs >While APIs help cloud customers customize their PaaS by providing data recognition, access, and effective encryption, threat actors can exploit a vulnerable API

Compliance regulations > Maintaining compliance requires that an organization know where their data is, who can access it, and how it is protected, but this can be difficult in an opaque cloud system where the transparency is lacking

System vulnerabilities >A cloud infrastructure is prone to system vulnerabilities due to complex networks and multiple third-party platforms


***

## Virtualization

Virtualization is used to consolidate multiple physical servers into VMs that can run on a single physical computer

• The VM monitor program is called a hypervisor, which manages the VM operating systems

• There are two types of hypervisors:

− Type I – run directly on the computer’s hardware instead of the underlying OS

− Type II – run on the host OS, much like an application

![image](https://github.com/user-attachments/assets/903a70a3-4212-45de-a137-a156a105dd14)

### Advantages of Virtualization
• New virtual server machines can be made available (host availability), and resources can easily be expanded or contracted as needed (host elasticity)
• Virtualization can reduce costs
− Fewer physical computers must be purchased and maintained
• It can provide uninterrupted server access to users
− Virtualization supports live migration, which allows a virtual machine to be moved to a different physical computer with no impact to users


***

### Containers

A container holds only the necessary OS components that are needed for that specific application to run

− It reduces the necessary hard drive storage space and RAM needed

− It allows for containers to start more quickly because the OS does not have to be started

• A common application of virtualization is virtual desktop infrastructure (VDI), which is the process of running a user desktop inside a remote VM that resides on a server

**Infrastructure as Code**

A software-defined network (SDN) virtualizes parts of the physical network so that it can be more quickly and easily reconfigured

− This is accomplished by separating the control plane from the data plane

• If traffic needs to flow through the network:

− It receives permission from the SDN controller, which verifies the communication is permitted by the network policy of the enterprise

− Once approved, the SDN controller computes a route for the flow to take and adds an entry for that flow in each of the switches along the path

### Security concerns for virtual environments

Test latest security updates by downloading on a virtual machine before installing on production computers

− A snapshot of a particular state of a virtual machine can be saved for later use

− Testing the existing security configuration (security control testing) can be performed using a simulated network environment

− VMs can promote security segregation and isolation


