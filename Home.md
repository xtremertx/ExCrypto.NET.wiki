## Welcome to the ExCrypto.NET wiki!

### What is ChaCha20, Salsa20 and Poly1305?

ChaCha20
It is a refinement of the Salsa20 algorithm, and uses a 256-bit key. Is is an enchanced and more secure variant.

ChaCha20 and Salsa20, a synchronous stream ciphers; and Poly1305, a code authenticator. All three of these cryptographic primitives were invented by Professor Dan Bernstein (djb) back in 2008 and 2005. They have been thoroughly vetted by academia and battle tested in Chrome for over a year. 

> The ChaCha20 cipher is designed to provide 256-bit security.<br />
> The Poly1305 authenticator is designed to ensure that forged messages are rejected with a probability of 1-(n/(2^102)) for a 16n-byte message, even after sending 2^64 legitimate messages, so it is SUF-CMA in the terminology of [AE](http://cseweb.ucsd.edu/~mihir/papers/oem.html).

### Why should I prefer ChaCha20 over AES?
* Intrinsically simpler than AES (easier to review and understand)
* Easier to implement (less prone to errors)
* As an ARX¹ design, doesn't need S-boxes, and so doesn't leave a cache footprint (cache-timing attacks)
* Designed against side-channel attacks (Plain AES is vulnerable)
* Has free key setup
* Is a stream cipher by default (allowing random access over AES²)
* Does not need padding³ the output over AES⁴
* Designed for performance without requiring HW instructions (AES-NI⁵)
* Crypto analysed, not broken by any attack to this date
* Adopted by IETF as RFC 7539 standart, used in SSH and TLS 1.3 Cipher Suites

> _¹ Addition-Rotation-Xor_<br />
> _² AES-CTR supports random access_<br />
> _³ In order to keep the ciphertext the same length as the plaintext_<br />
> _⁴ AES-CTR does not require padding_<br />
> _⁵ Instruction set for CPUs to support AES HW acceleration_

### ChaCha parameters

* Key - secret key/passphrase using 256-bit<br />
> 🔑 **Secret field.** The original algorithm also specified 128-bit keys.<br />
* Nonce - a unique non-repeating number<br />
> 📢 **Public field.** Bitness depends on the cipher variant. Does not need to be random, can be sequential.<br />
* Counter - identifies a block to encipher/decipher<br />
> 📢 **Public field.** Bitness depends on the cipher variant.<br />
* Rounds - tradeoff between security and speed<br />
> 📢 **Public field.** (recommended tradeoffs: 8 = speed, 12 = balanced, 20 = security). Implementation can handle 2^32.

### Chacha variants
Currently there are three variants of ChaCha20 (_as of 2020_)

* **ChaCha20** (256-bit key, 64-bit nonce, 64-bit counter)
    > 🛈 First original version released by D. J. Bernstein (implemented)
* **IETF ChaCha20** (256-bit key, 96-bit nonce, 32-bit counter)
    > 🛈 IETF slightly tweaked version as RFC 7539 for networking (implemented)
* **XChaCha20** (256-bit key, 192-bit nonce, 64-bit counter)
    > 🛈 Another version released after original by D. J. Bernstein

***
### Further reading
<https://blog.cloudflare.com/do-the-chacha-better-mobile-performance-with-cryptography/><br />
<https://tools.ietf.org/html/draft-nir-cfrg-chacha20-poly1305-06><br />
<https://cr.yp.to/chacha/chacha-20080128.pdf>
<https://www.ecrypt.eu.org/stream/salsa20p3.html>