Cryptography Basics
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
* Symmetric Encryption - Both needs the same key to encrypt and decrypt, with this encryption it is easy to send encrypted text but hard to send the key
  * Primary way to encrypt data
  * Session key - 
  * In-Band - Send key with the encrypted data
  * Out-of-Band - Send key via other means (Physical Handover)
* Ephemeral key - Temporary key that is only used once and never used again
  - Provides perfect forward secrecy (Knowledge of a key used in a previous session cant be used to crack the current session)
* Asymmetric Encryption - Uses a key pair (Public and Private), big problem is slow compared to Symmetric encryption
  * Used mostly to encrypt keys for Symmetric Encryption
  * Public Key - Given to anybody, used only to encrypt
  * Private Key - Kept by one, used to only decrypt






