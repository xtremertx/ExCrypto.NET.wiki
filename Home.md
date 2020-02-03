## Welcome to the ExCrypto.NET wiki!

### What is ChaCha and Salsa?

ChaCha20 is a Synchronous Stream Cipher and was invented by Professor Dan Bernstein (djb) back in 2008. It received some crypto analysis
ChaCha20, a stream cipher; and Poly1305, a code authenticator. Both of these cryptographic primitives were invented by Professor Dan Bernstein (djb) back in 2008 and 2005. They have been thoroughly vetted by academia and battle tested in Chrome for over a year. 

### Why should I prefer ChaCha20 over AES?
* Intrinsically simpler than AES (easier to review and understand)
* Easier to implement (less prone to errors)
* As an ARX¹ design, doesn't need S-boxes, and so doesn't leave a cache footprint (cache-timing attacks)
* Designed against side-channel attacks (Plain AES is vulnerable)
* Has free key setup
* Is a stream cipher by default (allowing random access over AES³)
* Designed for performance without requiring HW instructions (AES-NI²)
* Crypto analysed, not broken by any attack to this date
* Adopted by IETF as RFC 7539 standart, used in SSH and TLS 1.3 Cipher Suites. Tested in Chrome by Google.

> _¹ Addition-Rotation-Xor_<br />
> _² Instruction set for CPUs to support AES HW acceleration_<br />
> _³ AES-CTR supports random access_

### ChaCha parameters

Key - secret key/passphrase using 256-bit (variant with 128-bit key exists)
Nonce - a unique non-repeating number (random or sequential, depens on variant)
Counter - identifies a block to encipher/decipher (depens on variant)

### Chacha variants

> 🛈 Currently there are three variants of ChaCha20 (_as of 2020_)

* **ChaCha20** (256-bit key, 64-bit nonce, 64-bit counter)
    > 🛈 First original version released by D. J. Bernstein (implemented)
* **IETF ChaCha20** (256-bit key, 96-bit nonce, 32-bit counter)
    > 🛈 IETF slightly tweaked version as RFC 7539 for networking (implemented)
* **XChaCha20** (256-bit key, 192-bit nonce, 64-bit counter)
    > 🛈 Another version released after original by D. J. Bernstein

***
### Further reading
<https://blog.cloudflare.com/do-the-chacha-better-mobile-performance-with-cryptography/>