# What to use instead

The statements of this page come from the standards and project pages that it names. Judge only what a file says. A key size, a curve or a mode that it does not say stays open.

## 1. Weak or broken today

No quantum computer is needed to attack these. They come first.

| You find | Why | Use instead | Source |
|---|---|---|---|
| DES | its key has 56 bits and can be found by trying all | AES-256 in an authenticated mode such as GCM, or ChaCha20-Poly1305 | FIPS 46-3, withdrawn in 2005 |
| Triple DES | NIST does not allow it for encryption after 2023 | the same | SP 800-131A Rev. 2 |
| RC4 | its key stream is biased: a text that is encrypted many times can be recovered | the same | RFC 7465 |
| RC2, Blowfish, CAST5, IDEA, Skipjack | old ciphers with blocks of 64 bits, not approved by NIST for encryption | the same | SP 800-131A Rev. 2, section 2 |
| a block cipher in ECB mode | equal blocks of text give equal results | an authenticated mode such as GCM | SP 800-38A, section 6.1 |
| MD2, MD4, MD5 | two inputs with the same result can be made | SHA-256, SHA-384 or SHA-3 | RFC 6149, RFC 6150, RFC 6151 |
| SHA-1 in a signature or a certificate | two inputs with the same result can be made, and NIST does not allow it for new signatures | SHA-256 or SHA-384 | SP 800-131A Rev. 2 |
| RSA, DSA or Diffie-Hellman below 2048 bits, a curve below 224 bits | less than the 112 bits of security that NIST asks for | replace the key now, and do not wait for the post-quantum move | SP 800-131A Rev. 2 |
| DSA | approved only for checking old signatures, not for making new ones | ML-DSA, or ECDSA or EdDSA until the move | FIPS 186-5 |
| RSA encryption with the padding of PKCS #1 version 1.5 | software that shows whether the padding was right lets an attacker decrypt. NIST does not allow it for keys after 2023 | RSA-OAEP with SHA-256 until the move to ML-KEM | RFC 8017, section 7.2; SP 800-131A Rev. 2 |
| RSA without a padding | the bare calculation is not meant to give security by itself | OAEP to encrypt, PSS to sign | RFC 8017, section 5 |
| SSL 2.0, SSL 3.0, TLS 1.0, TLS 1.1 | retired versions | TLS 1.3, and TLS 1.2 where a partner needs it | RFC 6176, RFC 7568, RFC 8996 |
| cipher suites with NULL, anon or EXPORT in their name | no encryption, no check of the other side, or a key that is too short | a suite of TLS 1.3 | RFC 9325, section 4.1; RFC 5246, appendix A.5 |
| cipher suites that begin with TLS_RSA_WITH, TLS_DHE or TLS_DH, in the names of OpenSSL those such as AES256-SHA, AES128-GCM-SHA256 and DHE-RSA-AES256-GCM-SHA384 | not allowed in TLS 1.2 since July 2026. With TLS_RSA_WITH, a server key that leaks later opens every recorded connection | TLS 1.3, or a suite with ECDHE | RFC 10015 |
| in SSH: `ssh-rsa` or `ssh-dss` in a list of algorithms | a signature with SHA-1 | `rsa-sha2-256`, `rsa-sha2-512` or `ssh-ed25519` until the move | RFC 8332 |
| in SSH: `diffie-hellman-group1-sha1`, `diffie-hellman-group-exchange-sha1` | a key exchange with SHA-1, the first one with 1024 bits | `mlkem768x25519-sha256` | RFC 9142 |
| Dual_EC_DRBG | a generator of random numbers that NIST has withdrawn. Whoever made its constants may be able to predict its numbers | the generator of the operating system, and new keys | SP 800-90A Rev. 1, SP 800-131A Rev. 2 |
| passwords stored as MD5-crypt or DES-crypt, or as a plain hash | fast to guess | a salted password hash with a high cost: PBKDF2 (SP 800-132), scrypt (RFC 7914) or Argon2id (RFC 9106) | SP 800-63B-4, section 3.1.1.2 |
| PBKDF1, or a key made from a password with one pass of a hash | fast to guess | PBKDF2 with a high number of iterations, scrypt or Argon2id | RFC 8018 |

MD5 inside HMAC is not broken by this, but new designs should not use it. As a checksum against errors, such as the name of a page in a cache, it can stay (RFC 6151).

## 2. What a quantum computer breaks

| You find | Used for | Move to | Group |
|---|---|---|---|
| RSA, ECDH, X25519, X448, Diffie-Hellman, ElGamal | key exchange, and encryption of keys or data | ML-KEM (FIPS 203), alone or in a hybrid | 2 |
| RSA, ECDSA, Ed25519, Ed448, DSA | signatures and certificates | ML-DSA (FIPS 204) or SLH-DSA (FIPS 205) | 3 |
| the same, for firmware and software | signed updates of devices | LMS or XMSS (SP 800-208), or ML-DSA | 3 |

* Group 2 comes before group 3. Data that is recorded today can be opened later: Harvest Now, Decrypt Later.
* NIST recommends ML-KEM-768 as the default (FIPS 203, section 8). ML-DSA-65 has the same security category, 3 (FIPS 204, table 1). CNSA 2.0 asks for ML-KEM-1024 and ML-DSA-87.
* A larger RSA key or another curve does not help against a quantum computer.
* A public key that only checks old signatures is less urgent than one that signs. NIST calls this legacy use, with a risk that grows over time (SP 800-131A Rev. 2).
* **TLS 1.3:** the hybrids are `X25519MLKEM768`, `SecP256r1MLKEM768` and `SecP384r1MLKEM1024` (RFC 10024).
* **SSH:** the hybrids are `mlkem768x25519-sha256`, `mlkem768nistp256-sha256` and `mlkem1024nistp384-sha384` (RFC 10042). `sntrup761x25519-sha512` (RFC 9941) is a hybrid too, with an algorithm that is not a standard of NIST. For the keys of servers and users, OpenSSH 10.6 has `ssh-mldsa44-ed25519`, and 10.7 has `ssh-mldsa87-p384` too: ML-DSA together with a classical signature.
* **WireGuard:** no setting changes its key exchange. A pre-shared key adds a layer that a quantum computer does not break, if it was handed over in a safe way (its page Known Limitations).
* **Certificates:** RFC 9881 gives the form for ML-DSA, RFC 9909 for SLH-DSA.
* **Signed tokens (JWT):** the names are `ML-DSA-44`, `ML-DSA-65` and `ML-DSA-87` (RFC 9964).
* **LMS and XMSS:** each one-time key inside them may sign only once. SP 800-208 asks for a hardware module that makes the keys and the signatures.

## 3. What can stay

* AES-256 and ChaCha20-Poly1305. AES-128 is approved by NIST too, but CNSA 2.0 does not name it.
* SHA-256, SHA-384, SHA-512, SHA-3, and HMAC, HKDF and PBKDF2 with them
* ML-KEM, ML-DSA, SLH-DSA, LMS and XMSS
* **Until 2030:** SHA-1 inside HMAC, HKDF or PBKDF2 or as a checksum, and SHA-224. They are not broken there today, but NIST ends them in 2030 (IR 8547, section 4.1.3 and table 8). Give them a place in the plan before that year.

Kyber, Dilithium and SPHINCS+ are the earlier forms from which NIST made ML-KEM, ML-DSA and SLH-DSA. They do not work together with the standards: move to the final form. NIST is still writing the standards for HQC and Falcon (FN-DSA).

## 4. Dates

| Who | What | Until |
|---|---|---|
| everybody who follows NIST (IR 8547) | RSA, ECDSA, EdDSA, Diffie-Hellman and ECDH | deprecated after 2030, not allowed after 2035 |
| US federal agencies, for high value assets and high impact systems, without the national security systems (Executive Order 14412) | post-quantum key exchange | 31 December 2030 |
| the same | post-quantum signatures | 31 December 2031 |
| US national security systems (FAQ of the NSA on CNSA 2.0) | everything that is newly bought supports CNSA 2.0 | from 1 January 2027 |
| the same | the use of CNSA 2.0 is mandatory, unless the NSA notes otherwise | 31 December 2031 |

These are dates of policy. They do not say when a large quantum computer exists.

## 5. The CNSA 2.0 list

The algorithms of the NSA for US national security systems, as its FAQ on CNSA 2.0 (version 2.2, October 2026) prints them:

| For | On the list |
|---|---|
| encryption | AES with 256-bit keys |
| key exchange | ML-KEM-1024 |
| signatures | ML-DSA-87 |
| hash | SHA-384 or SHA-512 |
| signing firmware and software | LMS or XMSS with a parameter set of SP 800-208 and one tree, or ML-DSA-87 |

SLH-DSA is not on this list. SHA3-384 and SHA3-512 are only for the inside of hardware. The NSA does not ask for hybrids, and one counts only where the NSA itself has named it (the same FAQ). Its drafts for TLS 1.3 and SSH name ML-KEM-1024 alone: `MLKEM1024` and `mlkem1024-sha384` (IETF, December 2026).

This is a reading of the public table, an aid for comparing. It is not an assessment by the NSA and not a certification.

## 6. How a place is changed

| Where it stands | How it is changed | What to find out first |
|---|---|---|
| a call in program code | change the code, then build and deliver the program again | whether the library has the new algorithm, and what was written with the old one |
| a setting of a server | change the setting | whether the program and the other side know the new version or group. With TLS 1.2, whether a suite stays that fits the key of the certificate: ECDHE-RSA for RSA, ECDHE-ECDSA for ECDSA and EdDSA (RFC 8422) |
| a certificate | make a new key, and have a new certificate issued for it | whether the issuer gives out certificates with ML-DSA or SLH-DSA, and whether everyone who checks it can read them |
| a key that protects stored data | make a new key, and encrypt the data again | where copies and backups are. A copy that was taken earlier stays exposed |
| a library | move to a version that has the algorithms | what else depends on it |

* Post-quantum key exchange in TLS needs TLS 1.3 (RFC 9851).
* The new keys, ciphertexts and signatures are longer. Check database columns, message fields, smart cards and time limits.

First versions with these algorithms, by what each project says (December 2026):

| Library or program | From version | What it has |
|---|---|---|
| OpenSSL | 3.5 | ML-KEM, ML-DSA and SLH-DSA |
| Java (JDK) | 24 | ML-KEM and ML-DSA. The hybrids for TLS 1.3 come with 27 |
| .NET | 10 | ML-KEM, ML-DSA and SLH-DSA, with OpenSSL 3.5 or newer, or a Windows that has them |
| Go | 1.24 | ML-KEM, and X25519MLKEM768 in TLS |
| OpenSSH | 9.9 | the key exchange mlkem768x25519-sha256, the default from 10.0 on |
| Bouncy Castle for Java | 1.79 | ML-KEM, ML-DSA and SLH-DSA |
| Botan | 3.6 | ML-KEM, ML-DSA and SLH-DSA |
| cryptography for Python | 48 | ML-KEM and ML-DSA, with OpenSSL 3.5 or newer |
| rustls | 0.23.22 | X25519MLKEM768, with the provider aws-lc-rs |
| libsodium | 1.0.22 | ML-KEM-768 and X-Wing |
| Libgcrypt | 1.12 | ML-KEM and ML-DSA |
| Node.js | 24.8 | ML-KEM, ML-DSA and SLH-DSA, with OpenSSL 3.5 or newer |
| nginx | with OpenSSL 3.5 | X25519MLKEM768 in the setting ssl_ecdh_curve |
| cert-manager | 1.22 | certificates with ML-DSA, an early feature that is off at first |
| AWS KMS | a service | key types for ML-KEM and ML-DSA. A key keeps its type: make a new one |

The version alone does not decide. A system can leave the new groups out of its settings, as the defaults of Red Hat Enterprise Linux 9 do: look for `X25519MLKEM768` in the list of groups. When you do not know the version, say so.
