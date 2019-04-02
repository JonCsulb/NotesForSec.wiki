Cryptography Basics
* Obfuscation - the action of making something obscure, unclear, or unintelligible.
* Cryptography - practice of disguising information in a way that looks random 
* Plaintext - Message we want to encrypt 
* Cryptanalysis - Breaking encrypted code
* Vignere Cipher - more complicated version of the Ceasar cipher by adding more confusion 
* Algorithm - 
* Key - 
* Data at rest - Data that is stored (Hard Drives)
* Data in transit - Data that is moving(Internet)
* Data in process - Data that is getting proccesed (RAM, CPU)

Cryptographic Methods 
*Cryptosystems - Defines key properties, communication requirements for the key exchange and actions taken through encryption and decryption process
* Symmetric Encryption - Both needs the same key to encrypt and decrypt, with this encryption it is easy to send encrypted text but hard to send the key
  - Primary way to encrypt data
  - Session key - 
  - In-Band - Send key with the encrypted data
  - Out-of-Band - Send key via other means (Physical Handover)
* Ephemeral key - Temporary key that is only used once and never used again
                - If done right provides perfect forward secrecy (Knowledge of a key used in a previous session cant be used to crack the current session)
* Asymmetric Encryption - Uses a key pair (Public and Private), big problem is slow compared to Symmetric encryption
  - Used mostly to encrypt keys for Symmetric Encryption
  - Public Key - Given to anybody, used only to encrypt
  - Private Key - Kept by one, used to only decrypt

Symmetric Cryptosystems
* Symmetric Key Algorithm - Same key for encrypting and decrypting
* Block - Takes x amount of data in the beginning and encrypt and sends. The next x amount of data goes through the same process until everything is sent
* (DES)Data Encryption Standard Encryption - Block Cipher
  - Short key and hackable 
  - 1) Gets 64 bits from data (Block)
  - 2) Initial Permutation (Data is mixed/stirred)
  - 3) Drop the last 8 bits from key and split it into 2 28bits
  - 4) Grab first 24 bits from both chunks and combine it into a 48 bit SubKkey
  - 5) Perform Feistel Function on the 64 bit data
  - 6) Repeat the process on the same data for total of16 rounds
* Blowfish - Keys can be variable length
* TripleDES - Main difference compared to DES is that the whole process 3 times to get 56*3=168 bit key
*(AES) Advanced Encryption System - Government encryption standard supposrted by NIST, unhackable and powerful symmetric encryption 
  - Block Cipher
  - 128 bits block size 
  - Key size: 128,192,256
  - Rounds: 10,12,14 depending on key size
*Streaming Ciphers - Encrypt one bit at a time 
*(RC4) - Streaming Cipher
  - 1 bit at a time 
  - 1 round 
  - Key size: 40-2048 bits

Symmetric Block Modes
* Electronic Code Book (ECB) - NO ONE USES anymore, Blocks come out identical as long as the input and key is the same, this causes pattern to appear
* Block Modes - Encrypt something and use that encryption to encrypt the next one 
  - (CBC) Cipher Block Chaining - Uses initialization vector to encrypt first block, and the first block is used to encrypt second block etc
  - (CFB) Cipher Feedback - Encrypts initialization factor and output is used for first block,  
  - Output Feedback - Encrypt initialization factor, 
  - (CTR) Counter - Nonce value + counter value that increases and is encrypted and used for first block, and increases after every block

RSA Cryptosystems 
* RSA - bunch of protocols on how a host generates keys and how to give out public keys, downside is keys have to be big 
   - Public keys are paired with a private key(Key Pair) when using RSA Asymmetric cryptosystems
* ECC - Elliptic Curve Cryptography, it can provide small keys that is as robust as a big key from RSA, based on elliptic curve formula

Diffie-Hellman 
* Diffie-Hellman - An assymetric algorithm that does not provide encryption, it only provide a methodology for 2 parties to come up with the same session key
  - Key exchange protocol
  - 1) Both parties generate a random value/private key and mix it with the public key
  - 2) Both parties exchange keys and add their own random value to the mixed public key they received
  - 3) This will somehow create the same value 
  - So even though a third party knows the public key and the mixed keys, they cant crack it without the private random value/key

(PrettyGoodPrivacy)PGP/GPG
* PGP Encryption - Encryptor create random key and encrypt data using random key and encrypt the random key with receiver's key
* PGP Decryption - Separate encrypted message and key, decrypt key with private key, and use the decrypted key to decrypt the data
* PGP Certificate
* Web of Trust - One certificate trust another certificate and so on and so forth, compared to PKI(Public Key Infrastructure) where you need Certificate authority and intermediate authority 
* PGP Certificate
  - Symantec Corporation - Encrypts mass storage, signing, disk encryption, bitlocker, filevault, not free
  - Open PGP - Free, encrypt email, PKI support, S/MIME
* ProtonMail - fully encrypted email, that uses open PGP
* (GPG)GNU Privacy Guard - Free, file and disk encryption that is based on PGP

Hashing 
* Hash - Provides integrity, one-way
* Hash types
  - 1) MD5 - Ron Rivest, **128bit hash**, collisions prone (Two diff type of data can generate same hash)
  - 2) SHA-1(Secure Hash Algorithm) - NIS, **160bit hash, SHA-1 was collisions prone**
  - 3) SHA-2,SHA-256,SHA-512 - Uses longer hash
  - 4) RIPEMD - Open standard, **128, 160, 256, 320 bits**

HMAC
* (HMAC)Hash based message authentication code - Generate hash using key that encrypts the message

Steganography 
* Steganography - Science of taking data and hiding it in other data 

Certificates and Trusts 
* Solves Problem in the key exchange(asymmetric key), the person who he says he is and the key is from him
* Digital Signature - is just basically hash
  - Electronic verification of the sender, Authenticate, Non-Repudiation, Integrity
  - A host hashes a webpage/data/whatever that a client is on, and then encrypts the hash with his own private key 
  - The client then receive both the data and the hash, then encrypt the hash with the public key, if it can't decrypt the hash, then it is not from the intended person
  - If hash is the same, then can confirm integrity of the data by hashing the decrypted data with the same hash algorithm
  - https://www.youtube.com/watch?v=TmA2QWSLSPg
* Digital Certificate - How public keys are sent given out by authroity, a certificate will contain the 1) public key, 2)public key's owner's certificate, 3) a third party that they both trust digital signature. 
* Unsigned certificate - No third party vouching for the certificate
* PKI(Public Key Infrastructure) - Certificate Authority(Big companies like VeriSign), Intermediate Authority (takes load off certificate authority) 

PKI
* Top Certificate - Root certificate that is owned by root authority (companies like VeriSign)
* Intermediate Authority - Trusted by the root authority that create trusts to users
* PKCS - Defacto standard for certificates
* PKCS7 - way to store individual certificates as individual files 
* PKCS12 - way to store certificates and private key as a package
* CRL - Certificate revocation list, used to check if certificate is good, might have 24hour delay
* OCSP - Online certification status protocol, faster than CRL to check if certificate is good or not, realtime

Cryptographic Attacks
* Hashing Attack - keep generating hash until the hash matches the stored hash, once it matches, attacker will know what the password is
* Brute force attack - keep trying different combination until hash generated matches stored hash
* Dictionary attack - uses text file with text words
* Rainbow Table - Pre generated hash table, index of hashes
* Salt - add value to the text password before hashing it
* Key stretching - makes a key go through several process such as multiple hashes to make it harder for people to crack the key 


**REVIEW**
A good algorithm is always public information, allowing anyone to find out how the algorithm works on the public domain. The key is only available when provided in a data exchange and is considered public, but the key is provided in relationship to the data. In a key pair, only the shared key is public, the private key is not shared and is not public.

The key term here is cryptographic method. Data confidentiality can be provided using symmetric or asymmetric cryptography. Hashing, key exchange, blocking, and streaming are all processes that are done to support the two cryptographic methods.

Which symmetric block encryption has a variable key size between 32-448 bits?
Blowfish is correct. DES has 56-bit keys, Triple DES has 168-bit keys, and AES has key sizes of 128, 192, or 256-bits.

In Diffie-Hellman, the key is generated as part of the two-party communication, generating a session key that’s shared by the two parties. The security resides in a mathematical computation that is generated on each side by a secret number, each party using the secret number to mathematically and separately derive the same session key. Therefore, the session key is never saved or transmitted. Because it doesn’t use certificates or generated key pairs, Diffie-Hellman is considered very low overhead, and faster, compared to other asymmetric encryptions.


  **MUST REVIEW THE ACROYNYMS**



 






