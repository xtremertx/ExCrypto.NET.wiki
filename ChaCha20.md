## Introduction
It is a refinement of the Salsa20 algorithm, and uses a 256-bit key. Is is an enchanced and more secure variant.

## Usage
```c#
using(var chacha = SymmetricAlgorithm.Create("ChaCha20"))
{

}
```

## Considerations
1. Always try to use non-predictable random key to improve security
2. Remember that (key, nonce) pair must be unique; same nonce cannot be reused with same key
3. Encrypted ciphertext has same length as plaintext