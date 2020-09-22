# Wallet

A wallet has two keys, namely public and a corresponding private key. Public/private key pairs are a part of asymmetric cryptography which we will use to create digital signatures. I **strongly** recommend watching [this 4 minutes video](https://www.youtube.com/watch?v=AQDCe585Lnc) to understand how asymmetric cryptography work. 

Digital signatures allow users to verify the miner which created the block and the transaction. Once a data is signed/encrypted using the private key it can only be verified/decrypted using the public key.

The public key is known to the network and it also serves as the address of the wallet. The private is kept private to the miner. If you lose it, you are screwed. 

## Documentation 

To make things organized, we will create a `utils.js` file to handle all the cryptography stuff.

### `utils.js`
| Function Name    | static? | Parameters      | Returns     |
|------------------|---------|-----------------|-------------|
| generateKeyPairs | yes     |            | A key pair  |
| generateId       | yes     |            | a unique ID |
| generateHash     | yes     | data            | hash        |

### `wallet.js`

| Function Name    | static? | Parameters      | Returns     |
|------------------|---------|-----------------|-------------|
| constructor | yes     |            | A key pair  |
| sign             | no     | hash, publicKey | signature   |
| submitTransaction| no | | |