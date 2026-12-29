# What to use instead

The statements of this page come from the standards and project pages that it names. Judge only what a file says. A key size, a curve or a mode that it does not say stays open.

## 1. Weak or broken today

No quantum computer is needed to attack these. They come first. Each line ends with its source.

* **DES:** its key has 56 bits and can be found by trying all. Use AES-256 in an authenticated mode such as GCM, or ChaCha20-Poly1305 (FIPS 46-3, withdrawn in 2005).
* **Triple DES:** NIST does not allow it for encryption after 2023. Use what replaces DES (SP 800-131A Rev. 2).
* **RC4:** its key stream is biased: a text that is encrypted many times can be recovered. Use what replaces DES (RFC 7465).
* **RC2, Blowfish, CAST5, IDEA, Skipjack:** old ciphers with blocks of 64 bits, not approved by NIST for encryption. Use what replaces DES (SP 800-131A Rev. 2, section 2).
* **A block cipher in ECB mode:** equal blocks of text give equal results. Use an authenticated mode such as GCM (SP 800-38A, section 6.1).
* **MD2, MD4, MD5:** two inputs with the same result can be made. Use SHA-256, SHA-384 or SHA-3 (RFC 6149, RFC 6150, RFC 6151).
* **SHA-1 in a signature or a certificate:** two inputs with the same result can be made, and NIST does not allow it for new signatures. Use SHA-256 or SHA-384 (SP 800-131A Rev. 2).
* **RSA, DSA or Diffie-Hellman below 2048 bits, a curve below 224 bits:** below the 112 bits of security that NIST asks for. Use a new key of an allowed size now, before the post-quantum move (SP 800-131A Rev. 2).
* **DSA:** approved only for checking old signatures, not for making new ones. Use ML-DSA, or ECDSA or EdDSA until the move (FIPS 186-5).
* **RSA encryption with the padding of PKCS1, version 1.5:** software that shows whether the padding was right lets an attacker decrypt. NIST does not allow it for keys after 2023. Use RSA-OAEP with SHA-256 until the move to ML-KEM (RFC 8017, section 7.2, and SP 800-131A Rev. 2).
* **RSA without a padding:** the bare calculation is not meant to give security by itself. Use OAEP to encrypt, PSS to sign (RFC 8017, section 5).
* **SSL 2.0, SSL 3.0, TLS 1.0, TLS 1.1:** retired versions. Use TLS 1.3, and TLS 1.2 where a partner needs it (RFC 6176, RFC 7568, RFC 8996).
* **TLS suites with NULL, anon or EXPORT in their name:** no encryption, no check of the other side, or a key that is too short. Use a suite of TLS 1.3 (RFC 9325, section 4.1, and RFC 5246, appendix A.5).
* **TLS suites that begin with TLS_RSA_WITH, TLS_DHE or TLS_DH:** not allowed in TLS 1.2 since July 2026. With TLS_RSA_WITH, a server key that leaks later opens every recorded connection. Their names in OpenSSL: AES256-SHA, AES128-GCM-SHA256, DHE-RSA-AES256-GCM-SHA384 and the like. Use TLS 1.3, or a suite with ECDHE (RFC 10015).
* **The names ssh-rsa and ssh-dss in a list of algorithms:** a signature with SHA-1. Use rsa-sha2-256, rsa-sha2-512 or ssh-ed25519 until the move (RFC 8332).
* **The names diffie-hellman-group1-sha1 and diffie-hellman-group-exchange-sha1:** a key exchange with SHA-1 in SSH, the first one with 1024 bits. Use mlkem768x25519-sha256 (RFC 9142).
* **Dual_EC_DRBG:** a generator of random numbers that NIST has withdrawn. Whoever made its constants may be able to predict its numbers. Use the generator of the operating system, and new keys (SP 800-90A Rev. 1, SP 800-131A Rev. 2).
* **Passwords stored as MD5-crypt or DES-crypt, or as a plain hash:** fast to guess. Use a salted password hash with a high cost, such as PBKDF2 (SP 800-132), scrypt (RFC 7914) or Argon2id (RFC 9106), as SP 800-63B-4, section 3.1.1.2, asks.
* **PBKDF1, or a key made from a password with one pass of a hash:** fast to guess. Use PBKDF2 with a high number of iterations, scrypt or Argon2id (RFC 8018).

HMAC with MD5 is not broken by this, but new designs should not use it. As a checksum against errors, such as the name of a page in a cache, MD5 can stay (RFC 6151).

## 2. What a quantum computer breaks

* **Group 2, key exchange, and encryption of keys or data:** RSA, ECDH, X25519, X448, Diffie-Hellman and ElGamal. Move to ML-KEM (FIPS 203), alone or in a hybrid.
* **Group 3, signatures and certificates:** RSA, ECDSA, Ed25519, Ed448 and DSA. Move to ML-DSA (FIPS 204) or SLH-DSA (FIPS 205).
* **Group 3, signed updates of devices:** the same algorithms, for firmware and software. Move to LMS or XMSS (SP 800-208), or to ML-DSA.

Group 2 comes before group 3. Data that is recorded today can be opened later: Harvest Now, Decrypt Later.

* NIST recommends ML-KEM-768 as the default (FIPS 203, section 8). ML-DSA-65 has the same security category, 3 (FIPS 204, table 1). CNSA 2.0 asks for ML-KEM-1024 and ML-DSA-87.
* A larger RSA key or another curve does not help against a quantum computer.
* A public key that only checks old signatures is less urgent than one that signs. NIST calls this legacy use, with a risk that grows over time (SP 800-131A Rev. 2).
* **Hybrids for TLS 1.3:** X25519MLKEM768, SecP256r1MLKEM768 and SecP384r1MLKEM1024 (RFC 10024).
* **Hybrids for SSH:** mlkem768x25519-sha256, mlkem768nistp256-sha256 and mlkem1024nistp384-sha384 (RFC 10042). The name sntrup761x25519-sha512 (RFC 9941) is a hybrid too, with an algorithm that is not a standard of NIST. For the keys of servers and users, OpenSSH 10.6 has ssh-mldsa44-ed25519, and 10.7 has ssh-mldsa87-p384 too: ML-DSA together with a classical signature.
* **WireGuard:** no setting changes its key exchange. A pre-shared key adds a layer that a quantum computer does not break, if it was handed over in a safe way (its page Known Limitations).
* **Certificates:** RFC 9881 gives the form for ML-DSA, RFC 9909 for SLH-DSA.
* **Signed tokens (JWT):** the names are ML-DSA-44, ML-DSA-65 and ML-DSA-87 (RFC 9964).
* **LMS and XMSS:** each one-time key inside them may sign only once. SP 800-208 asks for a hardware module that makes the keys and the signatures.

## 3. What can stay

* AES-256 and ChaCha20-Poly1305. AES-128 is approved by NIST too, but CNSA 2.0 does not name it.
* SHA-256, SHA-384, SHA-512, SHA-3, and HMAC, HKDF and PBKDF2 with them
* ML-KEM, ML-DSA, SLH-DSA, LMS and XMSS
* **Only until 2030:** SHA-1 inside HMAC, HKDF or PBKDF2 or as a checksum, and SHA-224. They are not broken there today, but NIST ends them in 2030 (IR 8547, section 4.1.3 and table 8). Give them a place in the plan before that year.

Kyber, Dilithium and SPHINCS+ are the earlier forms from which NIST made ML-KEM, ML-DSA and SLH-DSA. They do not work together with the standards, so change to the final form. NIST is still writing the standards for HQC and Falcon (FN-DSA).

## 4. Dates

* **Everybody who follows NIST:** RSA, ECDSA, EdDSA, Diffie-Hellman and ECDH are deprecated after 2030 and not allowed after 2035 (IR 8547).
* **US federal agencies,** for high value assets and high impact systems, without the national security systems: post-quantum key exchange by 31 December 2030, and post-quantum signatures by 31 December 2031 (Executive Order 14412).
* **US national security systems:** from 1 January 2027 on, everything that is newly bought supports CNSA 2.0. By 31 December 2031 the use of CNSA 2.0 is mandatory, unless the NSA notes otherwise (FAQ of the NSA on CNSA 2.0).

These are dates of policy. They do not say when a large quantum computer exists.

## 5. The CNSA 2.0 list

The algorithms of the NSA for US national security systems, as its FAQ on CNSA 2.0 (version 2.2, October 2026) prints them:

* encryption: AES with 256-bit keys
* key exchange: ML-KEM-1024
* signatures: ML-DSA-87
* hashes: SHA-384 or SHA-512
* signatures for firmware and software: LMS or XMSS with the parameters of SP 800-208 and one tree, or ML-DSA-87

SLH-DSA is not on this list. SHA3-384 and SHA3-512 are only for the inside of hardware. The NSA does not ask for hybrids, and one counts only where the NSA itself has named it (the same FAQ). Its drafts for TLS 1.3 and for SSH, with the names MLKEM1024 and mlkem1024-sha384, have ML-KEM-1024 alone (IETF, December 2026).

This is a reading of the public list, an aid for comparing. It is not an assessment by the NSA and not a certification.

## 6. How a place is changed

* **A call in program code:** the code is changed, and the program is built and delivered again. Check first whether the library has the new algorithm, and what was written with the old one.
* **A setting of a server:** the setting is changed. Check first whether the program and the other side know the new version or group. With TLS 1.2, check also whether a suite stays that fits the key of the certificate: ECDHE-RSA for RSA, ECDHE-ECDSA for ECDSA and EdDSA (RFC 8422).
* **A certificate:** a new key, and a new certificate issued for it. Check first whether the issuer gives out certificates with ML-DSA or SLH-DSA, and whether everyone who checks it can read them.
* **A key that protects stored data:** a new key, and the data encrypted again. Check first where copies and backups are. A copy that was taken earlier stays exposed.
* **A library:** a version that has the algorithms. Check first what else depends on it.

Post-quantum key exchange in TLS needs TLS 1.3 (RFC 9851). The new keys, ciphertexts and signatures are longer. Check database columns, message fields, smart cards and time limits.

First versions with these algorithms, as each project says (December 2026):

* Version 3.5 of OpenSSL, version 1.79 of Bouncy Castle for Java, version 3.6 of Botan: ML-KEM, ML-DSA and SLH-DSA
* Version 24 of Java (JDK): ML-KEM and ML-DSA. The hybrids for TLS 1.3 come with version 27
* Version 1.24 of Go: ML-KEM, and X25519MLKEM768 in TLS
* Version 9.9 of OpenSSH: the key exchange mlkem768x25519-sha256, the default from 10.0 on
* Version 0.23.22 of rustls: X25519MLKEM768, with the provider aws-lc-rs
* Version 1.0.22 of libsodium: ML-KEM-768 and X-Wing
* Version 1.12 of Libgcrypt: ML-KEM and ML-DSA
* Version 1.22 of cert-manager: certificates with ML-DSA, an early feature that is off at first
* The key service KMS of Amazon: key types for ML-KEM and ML-DSA. A key keeps its type, so the move needs a new one

These build on version 3.5 of OpenSSL, or a newer one:

* Version 10 of NET, the runtime of Microsoft: ML-KEM, ML-DSA and SLH-DSA, also on a Windows that has them
* Version 24.8 of Node, the runtime for JavaScript: ML-KEM, ML-DSA and SLH-DSA
* Version 48 of cryptography, the library for Python: ML-KEM and ML-DSA
* The web server nginx: X25519MLKEM768 in the setting ssl_ecdh_curve

The version alone does not decide. A system can leave the new groups out of its settings, as the defaults of Red Hat Enterprise Linux 9 do. So check whether X25519MLKEM768 stands in the list of groups. When you do not know the version, say so.
