Risk Management
* CIA - Confidentiality, Integrity, Availability
* Non-Repudiation - User cant deny that they did a certain action
* OSINT - Open Source Intelligence
* Threat Actors 
       External
                - Script Kiddies (Trivial Knowledge)
                - Hacktivist (Intent is motivation)
                - Organized Crime 
                - Nation State / Advanced Persistent Threat (APT) Motivation is intelligence
                   - APT - hacks into a system and it stays there
       Internal 
               - Employees (Janitors to Office workers)
               - Competing Companies


* Vulnerabilities - Weakness that allows assets to be exploited 
* Threats - Action that exploits vulnerabilities to harm asset
* Threat Agent - initiates attack (Hurricanes, hackers, disgruntled employees)
* Likelihood - Level of certainty something bad will happen
* Impact - Actual harm caused by a threat
*  Threats * Vulnerabilities = Risk
* NIST SP 800-30 - Document used as a starting place for risk management

1) Risk Assessment - Define all assets, Vulnerability assessment, threat assessment
2) Risk Mitigation - Use of firewall, anti malware
3) Risk Transference - Cloud services, insurance
4) Risk Acceptance - Likelihood and impact of risk is less than cost of mitigating the risk (Meteor hitting my 
                     servers)
5) Risk Avoidance - Don't hold sensitive data

* Framework - Workflow/methodology on how to deal with risk management
* Security Control - Action to protect IT infrastructure or remediate problems that exist, set up things to do to protect IT infrastructure, comes from Policies and Standards
  - Administrative Controls -Laws, policies, best practices(What do people do, Control action towards IT Security)
  - Technical Controls - Firewalls, password length, encryption (Controls action IT system toward IT Security)
  - Physical Controls - Gates, guards, keys 
* Security Control Functions 
  - Deterrent - deters the actors from ATTEMPTING threat
  - Preventative - deters actors from PERFORMING the threat
  - Detective - RECOGNIZE threat and may or may not do something about it
  - Corrective - MITIGATE the impact of threat
  - Compensating - provide alternative fix to any above functions when we cant do them the way we want
* Interesting  Security Control 
  - Mandated Vocations - Detects fraud and unauthorized activity
  - Job rotation - Enable rapid replacement, get rids of jealousy
  - Multi person control - More than one person is required to perform a task (launching missle, formating drives)
  - Seperation of duties- single individual should not perform all critical/privilege activities accross the board
  - Principle of least privilege - Need to know basis

* Defense in Depth/Layered Security (Diversity vs Redundancy)
  - Redundancy - Repeating same controls at various intervals 
  - Diversity - Using a variety of controls 
  - 
Governance
* Governance - Set of overarching rules how organization and individuals conduct themselves
* IT Security Governance - Set of rules on how to conduct IT security
* Sources for IT Security Governance 
  - Laws and Regulations - HIPA
  - Standards - Government Standards / Industry Standards 
  - Best Practices - 
  - Common Sense
* Policies - A document that defines how we are going to be doing stuff, Acceptable use policy
  - Broad in nature
  - Used as Directive
  - Used to define roles and responsibilities
* Organization Standards - Define the acceptable level of performance of policy 
  - Much more detailed than policies 
* Procedure - Step by step process on how to do things
* Guidelines - Optional, How we tend to do things 

Security Policies
* Acceptable Use Policy - What a person can and cannot do with company's asset 
* Data sensitivity and classification policies - How important data are and what to do with them
* Access Control Policy - How to get access to data or resources, what type of data users have access to, data access and classification restrictions
* Password Policy - Password recovery, log in, retention, reuse, bad log in
* Care and Use of equipment - How to maintain, borrow, responsibilities for it, what to do if broken
* Privacy Policy - Are often for customers, defines how your data or data usage will be shared with other resources
* Personnel Policy - Background checks, security clearance, job rotations, mandatory vocation

Framework
* Framework - Process 
* Types of Framework 
  - Regulatory
  - Non-Regulatory 
  - National Standards
  - International Standards 
  - Industry-Specific Frameworks 
































* RAT = Remote Acess Trojans
* Logic Bomb = if something happens bomb is fired
* Rootkits = a piece of software that grabs adminstrative privileges so it can do things to other stuff on computer
* Backdoor =  piece of software to get into computer ( remote acess a computer)
* Poalymorphic malware = malware that changes itself
* Armored Virus = make it hard for anti malware to know whats going on, make it hard to find malware itself and decoy codes

Cryptographic Attacks
* Rainbow Table Attack = Pregenerated Hash table (index)
* Salt = Add predetermined values to the end of password before hashing it
* * Key Stretching = takes some other values and generates a complicated key to be passed thru networks (if done right its almost impossible to be messed with)

Man In the Middle Attack
* Spoofing = Make the attackers address to make it look like victim 
* ARP Poisoning = Lie to systems that particular IP Address have a particular Mac address, really noisy
* DNS poisoning = when victim request dns, give fake dns
* Typosquatting = directed to diff site due to typo (google vs goggle)
* Domain Hijacking = when domain expires, someone else jacks it 
* Replay Attack = 
* Downgrade Attack = 

Denial of Service
* Volumetric Attack = Do a lot of talking so servers cant help anyone else
** Ping Flood = keep sending pings without waiting for response
** UDP Flood = Send a lot of UDP request to ports on servers
* Protocol Attack =
** TCP/Ip = Keep sending SYN packets
* Application Attack 
** 
*DDOS = Multiple computer attacking a server

Host Hardening
* Disabling unnecessary services
* Default Passwords
* Disable unnecessary accounts
* Patch Management - Test, Evaluate, Deploying, Documenting, 
* Anti-Malware = Training
* IDS = Intrusion Detection System
* Host Firewall

Network Models
* 7 Layer Models = Physical(Fiber), Datalink , Network(IP Addresses), Transport, Session, Presentation(Convert Data into a format application can read), Application(API)
* TCP/IP Models = Network Interface ( Network Card, wires), Internet (Ip Address, routers), Transport( TCP, UDP), Application ( Email, FTP)

TCP - Transmission Control Protocol 
ICMP - INternet Control Message Protocol, only have one packet at a time to do simple stuff like pings

Transport Layer Security
* SSL - Secure Socket Layer, establishes secure link 

IPsec (IP layer, transport and tunnel mode) 
* VPN 
* RADIUS/TACAS+ - 
* Encrypt Non-Secure Protocols - 

NAS and SAN
* NAS - Network attached Storage, file based sharing protocol, run over regular network, everything is done on the storage

* SAN - Storage attached Network, relies on technology to transfer data, block level, will show up as a hard drive under disk management instead of a hard drive on the network
** FC - Fiber Channel, commonly used to link host to SAN
** iSCSI - Poor man's version of SAN

RAID Security
* RAID 0 - Speed things up by splitting data into multiple drives, but if you lose one drive you lose everything (no integrity)
* RAID 1 - Copy file to both drives (No speed increase but increased integrity)
* RAID 2 - Needs at least 2 drives and a dedicated parity drive
* RAID 5 - Do not need parity drive as parity is distributed across all drives (Cannot lose more than 2 drives)
* RAID 6 - Needs at least 4 drives, makes 2 identical parity across diff drives
* RAID 0+1 - Files are mirrored with 2 drives,  and split (4 drives needed) 
* RAID 1+0 - Files are split and mirrored
* There are hybrid RAIDS
** RAIDS increase disk access / improve fault tolerance / integrity , helps secure data on systems

Securing Data
* Data Integrity - 
* Speed / Quick Access
* Availability
* Clustering - Combines several resource so they appear as one logical resource and are able to service clients request even if one member is down
* Load Balancing - used to improve concurrent user capacity and overall reliability
* Virtualizating Servers - cost effective way to secure data 

Disk Encyption

Static Hosts (IoT)
* Securing - change default user and password, turn off unnecessary services, monitor and manage updates, 
* Defense in depth - layers of defense, such as network segmentation

LAN
* Switches - sorts using MAC addresses (Layer 2)
* Routers - sorts using IP addresses  (AKA Layer 3 switch)
* STP -  Used against flooding
* NAT - Given 1 ip address by ISP routers convert it into multiple address for devices in network
* 













