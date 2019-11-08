# GandCrab Ransomware - Encryption

![Encryption](https://s3-eu-west-1.amazonaws.com/malwarenotes.com/img/first.png)
1. First it decodes an embedded RSA-2048 public key with the Salsa stream cipher method. The Salsa has an initial state which goes through on a QuarterRound function to generate the key stream. The key stream is XOR-d with the plain text.

<img src="https://s3-eu-west-1.amazonaws.com/malwarenotes.com/img/second.png" width="220">

The initial state of Salsa before the embedded RSA-2048 public key is decoded:

<img src="https://s3-eu-west-1.amazonaws.com/malwarenotes.com/img/third.png" width="650">

The constant is the usual “expand 32-byte k”, the key is “@hashbreaker Daniel J. Bernstei”, the nonce is “@hashbr.”, the position bits are 0 and it is incremented during decoding/encoding. 

2. It uses the CryptGenKey function in order to generate an RSA-2048 public/private key pair.
<img src="https://s3-eu-west-1.amazonaws.com/malwarenotes.com/img/forth.png" width="700">

3. It calls CryptGenRandom twice in order to generate a 32 byte and 8 byte value which will be a Salsa key and nonce.

4. It uses Salsa to encrypt the generated RSA-2048 private key with the Salsa matrix - initialized with the random values (generated at 3. point)

5. It encrypts (CryptEncrypt) the main Salsa key and nonce (generated at 3. point) with the embedded RSA-2048 public key.

6. With the use of RegSetValueEx, the generated RSA public key is written to the HKCU\Software\keys_data\data\public entry and it sets the salsa key and nonce - encrypted by the embedded RSA-2048 public - to the HKCU\Software\keys_data\data\private registry entry.

7. With the generated RSA-2048 public it encrypts the Salsa keys and nonces which are unique to each file (CryptGenRandom – 32 and 8 byte). 

8. With the use of Salsa the key stream is XOR-d with the file contents.

### Encrypted file content
1.	File content encrypted by the Salsa with them unique key and nonce.
2.	Salsa key encrypted by the generated RSA-2048 public.
3.	Salsa nonce encrypted by the generated RSA-2048 public.

### The “GandCrab key” in the ransom note
1.	Salsa key encrypted by the embedded RSA-2048 public
2.	Salsa nonce encrypted by the embedded RSA-2048 public
3.	Generated RSA private key encoded by Salsa (with the previous key and nonce)

<img src="https://s3-eu-west-1.amazonaws.com/malwarenotes.com/img/fifth.png" width="500">