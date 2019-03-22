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













