## Introduction
It is a refinement of the Salsa20 algorithm, and uses a 256-bit key. I do recommende it as more secure variant over Salsa20.

## Usage
```c#
using(var chacha = SymmetricAlgorithm.Create("ChaCha20"))
{

}
```
## Safety
1. Always try to use non-predictable randomly chosen key to improve security
2. Remember that (key, nonce) pair must be unique; same nonce cannot be reused with same key and vice versa
3. Encrypted ciphertext has same length as plaintext; (use it as advantage to pre-allocate buffers, some other alg. may require padding the output)

## Considerations
* None at the moment