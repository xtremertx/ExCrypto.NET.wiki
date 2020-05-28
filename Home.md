## Welcome to the ExCrypto.NET wiki!

* Symmetric stream ciphers<br />
    * [ChaCha](ChaCha20)<br />
    * [Salsa](Salsa20)<br />
* Message authentication code
    * [Poly 1305 OTK](Poly1305)

> [AEAD](https://en.wikipedia.org/wiki/Authenticated_encryption) is a better solution then directly using any of the listed algorithms; it ensures better integrity and can prevent developer errors.

### What is ChaCha20, Salsa20 and Poly1305?

ChaCha20 and Salsa20, a symmetric stream ciphers; and Poly1305, a code authenticator. All three of these cryptographic primitives were invented by Professor Dan Bernstein (djb) back in 2008 and 2005, respectively. They have been thoroughly vetted by academia and battle tested in Chrome for over a year.

### Why should I prefer ChaCha20 over AES?
* Intrinsically simpler than AES (easier to review and understand)
* Easier to implement (less prone to errors)
* As an ARX¹ design, doesn't need S-boxes, and so doesn't leave a cache footprint (cache-timing attacks)
* Designed against side-channel attacks (AES without using AES-NI is vulnerable)
* Has free key setup
* Is a stream cipher by default (allowing random access over AES²)
* Does not need padding³ the output unlike AES⁴
* Designed for performance without requiring HW instructions (AES-NI⁵)
* Crypto analysed, not broken by any attack to this date
* Adopted by IETF as RFC 7539 (obsolete), RFC 8439 standart, used in SSH and TLS 1.3 Cipher Suites, Microsoft added support for ChaCha20 in Windows 10.

> _¹ Addition-Rotation-Xor_<br />
> _² AES-CTR supports random access_<br />
> _³ In order to keep the ciphertext the same length as the plaintext_<br />
> _⁴ AES-CTR does not require padding_<br />
> _⁵ Instruction set for CPUs to support AES HW acceleration_

### Can Quantum machines break symmetric ciphers?

They are just more efficient in some calculations than normal machines as they can exploit specific features of quantum computing. However best known attack (_Grover’s algorithm_) on a safe 256-bit symmetric cipher would still require ~2^128 operations (which is considered a lot) using brute-force attack to break it. So answer is no, not a chance...

> Symmetric block ciphers and stream ciphers tend to use highly non-linear components which destroy any useful relations between inputs/outputs.

> Any quantum solution to the problem needs to evaluate the function ![Ω(sqrt(N))](http://www.sciweavers.org/tex2img.php?eq=%20%5COmega%20%20%28%5Csqrt%7BN%7D%29&bc=White&fc=Black&im=png&fs=12&ff=arev&edit=0) times, so Grover's algorithm is asymptotically optimal.

***
### Further reading
<https://blog.cloudflare.com/do-the-chacha-better-mobile-performance-with-cryptography/><br />
<https://tools.ietf.org/html/rfc7539><br />
<https://tools.ietf.org/html/rfc8439><br />
<https://tools.ietf.org/html/draft-nir-cfrg-chacha20-poly1305-06><br />
<http://cr.yp.to/snuffle/salsafamily-20071225.pdf><br />
<https://cr.yp.to/chacha/chacha-20080128.pdf><br />
<https://cr.yp.to/snuffle/xsalsa-20110204.pdf><br />
<https://cr.yp.to/mac/poly1305-20050329.pdf><br />
<https://cr.yp.to/mac.html><br />
<https://cr.yp.to/papers.html><br />
<https://www.ecrypt.eu.org/stream/salsa20p3.html><br />
<https://eprint.iacr.org/2013/759.pdf><br />
<https://crypto.stackexchange.com/questions/58056/quantum-resistance-characteristics-why-symmetric#58067>