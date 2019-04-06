Risk Management
* CIA - Confidentiality, Integrity, Availability
* Confidentiality - Prevents unauthorized disclosure of data 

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
* Framework - Process idea/list of big things that gotta do to provide IT security to infrastructure
* Types of Framework 
  - Regulatory
  - Non-Regulatory 
  - National Standards
  - International Standards 
  - Industry-Specific Frameworks 
* Risk Management Framework (6)
  - 1)Categorize (work flows, processes, inputs, outputs, vendors, assets)
  - 2) Select Security Controls 
  - 3) Implement Security Controls
  - 4) Assess Security Control (Before we put the security controls and make sure everything works the way we want it to)
  - 5) Authorize Security control (Actually doing the controls)
  - 6) Monitor (Watch control, is it doing the job we want it to do, is it in the way, make a judgement on the control)
  
Quantitative Risk Calculations
* Asset Value - Cost of asset, cost to replace, cost in revenue
* Exposure Factor - Percentage of the asset that is lost from one incident (From 0-1)
* (SLE)SINGLE LOST EXPECTANCY = Asset Value * Exposure Factor 
* (ARO)Annualized rate of occurrence - Chances of this particular incident taking place (0-1)
* (ALE) Annualized Lose Expectancy = SLE * ARO 
* (MTTR) Mean time to repair = Time between failures to repair
* (MTTF) Mean time to failure = Time it takes for it to fail again
  - Applied to things you cant fix (lightbulbs)
* (MTBF) Mean time between failure = Time from one failure to another failure, including the time to repair it
  - Only applied to things that can be repaired 

Business Impact Analysis 
* Business Impact Analysis - Study or analysis of impact on organization if there is a disruption
  - Define mission critical processes(function)
  - Identify critical systems (the important equipments) 
  - Single point of failure - if one thing fails, everything doesn't work (must avoid)
  - Identify Resource requirements - What we need for all these resources 
  - Identify recovery priority - if everything goes down, what are the steps to make everything goes right 
* Impact 
  -Property(Servers, Code, Van)
  -People(Safety,Life)
  - Finances(Money, Ability to get Money, Cash Flows)
  - Reputation 
* Privacy Impact Assessment - If the privacy that we are in charge of got out, how would it impact us? (Laws, Reputation)
* Privacy Threshold Assessment -  Where is our private data stored, where is it, what is the data
* (RTO) Recovery time objective - Minimum time necessary to restore a critical system to operation, Time a critical system can be down without substantial impact 
* (RPO) Recovery Point Objective - Maximum amount of data that can be lost without substantial impact  

Organizing Data
* Organizing Data 
  - Public Data(No restriction and available to anyone) Least concerned about
  - Confidential Data (Data that one party offers to one party and no one else)
  - Private Data (Data that is limited to individual whom the information is shared) 
    - (PII)Personally Identifiable Information 
  - Proprietary(Like Private but at a corporate level)
  - (PHI)Private Health Information 
    - HIPAA
* Data Roles 
  - Owner- Person or corporation that is responsible and owns the data
  - Steward/Custodian - People, group, organization that is responsible for maintain accuracy and  the integrity of the data
  - Privacy Officer - Ensure data is adhering to privacy policies and procedures
* Roles 
  - User - Standard amount of permission to do whatever they need to do for that system
  - Privileged Users - Increase access to data and some control relative to a user
  - Executive Users - Set policy on data and incident response actions 

Security Training 
* Onboarding - Taking someone outside your system and bringing them in (new workers, contract workers)
  - Require good background check  
  - Non-Disclosure Agreement
  - Know standard operation procedures
  - Specialized issues (Clean desks)
  - Rules of behavior (Acceptable use policy)
  - General Security Policies 
* Offboarding 
  - Disable accounts (Do not delete)
  - Return credentials 
  - Exit interview (know where all the data is, how its sotred etc)
  - Knowledge Transfer
* Personnel Management Control
 - Mandatory vacation (Two weeks at a time, solves dependencies issues, makes fraud harder, prevents collusion)
 - Job Rotation (Redundancy and Back up)
 - Separation of duties (requires dual execution)
* Role Based Data Controls
 - System Owner - Management level, maintains security of system, define system administrator, works with data owner to ensure data security 
 - System Administrator - Day-to-day administration of system, implement controls
 - Data Owner - People in charge of data in that system, define sensitivity of data, defines protection of data, works with system owner to protect data, define access to data 
 - User - Access the data and use it 
 - Privileged User - Special access data beyond regular user, works closely with system adminstrator
 - Executive User - Have read only access to all data 

Third Party Agreements 
* Business Partner Agreement - Two entities that wants to do business together
  - Primary entities
  - Timeframe 
  - Dissolution if necessary 
  - Financial 
  - Auditing methods
  - Management 
* (SLA) Service level agreement 
  - Service to be provided
  - Minimum downtime/uptime
  - Response time (contacts)
  - Start and end date
* (ISA) Interconnection Security Agreement 
  - Statements of requirement (Why and who is interconnecting)
  - System Security Considerations (What information, and where information is going, and what services are involved, what encryption is needed)
  - Topological drawing 
  - Signature Authority - Timeframe for interconnection, technical and security reviews for the connection 
* (MOA/MOU)Memorandum or Understanding/Agreement 
  - Purpose of interconnection 
  - Relevant authorities (people who is in charge)
  - Specify responsibilities
  - Define terms of the agreement 
  - Termination or reauthorization 

*** FIRST REVIEW ***
A self-directed security plan that includes administrative, physical, and technical controls is referred to as defense in depth. Vendor diversity, IT governance, and AAA are all forms of controls used in a defense in depth plan, but by themselves don’t represent the defense in depth concept. Any of the controls should be used in a good security plan.

Governance is correct. Governance is an overarching set of conduct rules that includes laws and regulations, best practices, and common sense.

A privacy threshold assessment (PTA) is a process that a company uses to analyze how personal information is protected within an IT system. This process reviews how the information is collected, manipulated, transferred, or transmitted. This is not only related to HIPPA information, although HIPPA governance will be involved for any medical information requiring compliance with those regulations. It is not used directly to determine how to mitigate loss, although it is likely that some of the outcomes of this analysis would be considered in a loss prevention assessment.



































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













