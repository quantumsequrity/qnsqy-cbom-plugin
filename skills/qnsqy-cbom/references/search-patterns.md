# What to search for

Each block holds one regular expression. "Ignore letter case" means that capitals and small letters are the same. "Letter case matters" means that they are not. A hit is a candidate, and the place decides: see [how to read a hit](#how-to-read-a-hit).

**Every search leaves out** files with secrets, files with environment variables included, and hidden files and folders, except those that step 3 of the skill names. The names of the files and the numbers of hits come first, then only the matched words with their line numbers, never whole lines. If your tool can only show whole lines, stay with the names and numbers, and read the place.

## 1. Certificates and public keys in text form

Letter case matters. Ask for file names only. The block itself is not readable as text, and the same file can hold a private key.

```text
BEGIN ([A-Z0-9]+ )*(CERTIFICATE|PUBLIC KEY|DH PARAMETERS|X509 CRL|PKCS7|CMS|PGP MESSAGE|PGP SIGNATURE)
```

Sometimes the algorithm stands beside the block in plain words. Letter case matters.

```text
(Signature|Public Key) Algorithm:|Public-Key: \([0-9]+ bit|Not After ?:
```

Without such words the algorithm of a certificate is "not read". Say that its text form would show it.

## 2. Public-key algorithms by name

Ignore letter case.

```text
(^|[^A-Za-z0-9])(rsa|dsa|ssh-dss|ecdsa|ecdh|ecdhe|eddsa|ed25519|ed448|x25519|x448|curve25519|ecc|ecies|elgamal|dhe?|diffie[-_ ]?hellman|dhparams?)([^A-Za-z]|$)
```

## 3. Public-key algorithms inside longer names

Letter case matters.

```text
(^|[^A-Z])(RSA|DSA|ECDSA|ECDH|EdDSA)[A-Z][A-Za-z]|(RSA|Rsa|DSA|Dsa|ECDSA|Ecdsa|ECDsa|ECDH|Ecdh|EdDSA|EdDsa|DiffieHellman|Ed25519|X25519|Curve25519)[A-Z][a-z]|[a-z0-9](RSA|Rsa|DSA|Dsa|ECDSA|Ecdsa|ECDsa|ECDH|Ecdh|EdDSA|EdDsa|Ed25519|X25519)\b|[A-Za-z0-9]DiffieHellman\b|[Ww]ith(RSA|DSA|ECDSA|EdDSA)|\bEC(Key|Private|Public|Curve|Gen|Parameter|Domain|Point)|[a-z]E[Cc]Key|KeyTypeEC|_EC\b|["']EC["']|\becrecover\b
```

## 4. Curves and groups

Ignore letter case.

```text
(^|[^A-Za-z0-9]|curve)(secp[0-9]{3}[kr]1|prime(192|256)v1|sect[0-9]{3}[kr]1|brainpoolp[0-9]{3}[rt]1|nistp?[-_]?(192|224|256|384|521)|p[-_]?(224|256|384|521)|k256|bls12[-_]?381|modp[-_]?[0-9]{3,4}|ffdhe[0-9]{4})([^A-Za-z0-9]|$)
```

## 5. Old hash functions and ciphers

Ignore letter case.

```text
md5|(^|[^A-Za-z0-9])md[24]([^A-Za-z0-9]|$)|sha[-_]?1([^0-9]|$)|ripemd|3des([^A-Za-z]|key|$)|(^|[^A-Za-z0-9])des3([^A-Za-z0-9]|$)|(^|[^A-Za-z0-9])des[-_]?ede|triple[-_ ]?des([^A-Za-z0-9]|$)|tripledes|(^|[^A-Za-z0-9])(tdea|arc4|cast5|cast128)([^A-Za-z0-9]|engine|$)|arcfour|blowfish|skipjack
```

RC2 and RC4 have a pattern of their own, because release candidates have such names too (1.0.0-rc4). Ignore letter case.

```text
(^|[^-._0-9a-z]|[^0-9][-._])rc[24]([^A-Za-z0-9]|engine|crypto|key|param|managed|$)
```

DES and IDEA are also ordinary words, and RC4 can stand at the end of a longer name. Letter case matters.

```text
(^|[^A-Z0-9])DES([^A-Za-z0-9]|[A-Z][a-z]|$)|\bdes[-_](cbc|cfb|ecb|ofb|ede|crypt|ncbc)|\bdes[-_]set|\bdes\.New|["']des["']|EVP_(des|idea)|\b(IDEA|idea)[-_](CBC|CFB|ECB|OFB|cbc|cfb|ecb|ofb)|\bIDEAEngine|[a-z](RC2|RC4|Rc2|Rc4)\b
```

## 6. Old modes and paddings

Ignore letter case.

```text
(^|[^A-Za-z0-9]|crypt)ecb([^A-Za-z0-9]|$)|pkcs1[-_]?(v1|padding|1[._]5)|padding\.pkcs1\b|rsa_no_padding|dual_?ec
```

## 7. Versions of SSL and TLS

Ignore letter case.

```text
(^|[^A-Za-z0-9]|version|protocols?)(ssl|tls)[-_ ]?v?[1-3]([._]?[0-3])?([^A-Za-z0-9]|$)
```

## 8. Names of cipher suites

Letter case matters.

```text
\b(TLS|SSL)_[A-Z0-9_]*WITH_[A-Z0-9_]+|\bTLS_(AES|CHACHA20)_[A-Z0-9_]+|\b(ECDHE|DHE|ECDH|ADH|AECDH|EXP|PSK|AES(128|256)|DES-CBC3?|RC4)-(ECDHE|ECDSA|EDH|RSA|DSS|PSK|AES|CHACHA20|CAMELLIA|ARIA|SEED|GCM|CCM|CBC|SHA|NULL|RC[24]|3?DES|MD5)|\b(aNULL|eNULL)\b
```

## 9. Settings of TLS, SSH, IPsec, Kerberos and WireGuard

Ignore letter case.

```text
\b(ssl[-_]?protocols?|ssl[-_]?ciphers?|ssl[-_]?policy|ssl_ecdh_curve|ssl_(min|max)_protocol_version|sslciphersuite|cipher[-_]?(suites?|list|string)|(min|max)(imum)?[-_]?((tls|ssl)[-_]?)?protocol([-_]?version)?|(min|max)(imum)?[-_]?(tls|ssl)[-_]?version|curve[-_]?preferences|supported[-_]?groups|kexalgorithms|hostkeyalgorithms|pubkeyaccepted(algorithms|keytypes)|casignaturealgorithms|securityprotocoltype|disabledalgorithms|(permitted|supported|default_tkt|default_tgs)_enctypes|wireguard|ssl_?certificate(file)?|(smtpd_)?(ssl|tls)[-_]cert([-_]file)?|ssl crt|certificate_arn|listenandservetls|load_cert_chain|loadx509keypair)\b
```

## 10. Algorithms of signed and encrypted tokens (JWT)

The names of the algorithms. Letter case matters.

```text
\b(HS|RS|ES|PS)(256|384|512)K?\b|\bRSA1_5\b|\bRSA-OAEP|\bECDH-ES\b
```

Calls of the libraries that sign or check such a token. Often the algorithm stands in a setting and not in the call. Ignore letter case. Only in files of program code. The pattern is for names of functions.

```text
(jwt[a-z_]*|\bjw[se]|\bjose|jsonwebtoken)(\.|::?|->)(encode|decode|encrypt|decrypt|sign|verify|parse|builder|create|require|new)|(sign|signed|verify|encode|decode|encrypt|create|generate|issue|validate|parse)_?jwt|jwt_?(sign|verify|encode|decode|encrypt|decrypt|bearer|security|strategy|module|required|auth)|jsonwebtokenhandler|signingcred|tokenvalidationparameters|\b(en|de)codingkey::|\bcompact(sign|verify|encrypt|decrypt)\b|\bsignwith\(|make_signed_token|expressjwt|["'](jsonwebtoken|jose)["']
```

## 11. Calls of cryptography libraries

Letter case matters. It finds places where the algorithm stands in a variable or a setting.

```text
\b(KeyPairGenerator|KeyGenerator|KeyAgreement|KeyFactory|KEM|Signature|Cipher|MessageDigest|Mac|SecretKeyFactory|SSLContext)\.getInstance|\b(HashAlgorithm|KeyedHashAlgorithm|SymmetricAlgorithm|AsymmetricAlgorithm)\.Create|\bCryptoConfig\.|\b(generateKeyPair(Sync)?|create(Sign|Verify|ECDH|DiffieHellman|Cipher|Cipheriv|Decipheriv|Hash|Hmac)|publicEncrypt|privateDecrypt|privateEncrypt|publicDecrypt|hash_hmac|hash_init|HASHBYTES)\(|\bcrypto[:.](hash|mac|sign|verify|generate_key|compute_key|crypto_one_time)|\bsubtle\.[a-z]+|\bEVP_[A-Za-z0-9_]+|\bEC_KEY_[a-z]+|\bSecKey[A-Z][A-Za-z]+|\b[BN]Crypt[A-Z][A-Za-z]+\(|\bopenssl_[a-z_]+\(|\b(OpenSSL|Crypt|Digest)::[A-Z][A-Za-z0-9]*|\bhashlib\.|\bhmac\.new|\belliptic\.P[0-9]+|\bcipher\.New[A-Z]+|\b(sodium_)?crypto_(box|sign|kx|secretbox|aead|auth|pwhash|scalarmult|generichash|kem)|\bnacl[./](box|sign|secretbox|public|signing|secret|pwhash)\b|\b(SealedBox|SecretBox)\(
```

## 12. Functions that hash a password or derive a key from one

Ignore letter case. Only in files of program code. The pattern is for names of functions.

```text
pbkdf[12]|pbewith|rfc2898derivebytes|passwordderivebytes|bcrypt|scrypt|argon2|evp_bytestokey|password_hash|passwordhasher|md5_?crypt|des_?crypt|sha(256|512)[-_]?crypt
```

## 13. Libraries

Ignore letter case. Only in the project's lists of dependencies.

```text
\b(openssl|boringssl|libressl|wolfssl|gnutls|mbedtls|botan|libsodium|sodium|libgcrypt|nettle|bouncycastle|bcprov|bcpkix|conscrypt|tink|cryptography|pycryptodomex?|pycrypto|pynacl|pyopenssl|paramiko|rsa|ecdsa|pyjwt|python-jose|jwcrypto|node-forge|node-rsa|jsencrypt|crypto-js|elliptic|tweetnacl|jsonwebtoken|jose|jsrsasign|openpgp|jjwt|nimbus-jose-jwt|java-jwt|jsch|ring|rustls|aws-lc|ed25519-dalek|x25519-dalek|x/crypto|phpseclib|liboqs)\b
```

## 14. Ciphers and hash functions that can stay

Ignore letter case. This one is for a complete CBOM. The key size decides whether AES is on the CNSA 2.0 list.

```text
(^|[^A-Za-z0-9]|hmac|with|crypt|algorithm)aes([^A-Za-z]|gcm|cbc|ctr|ccm|siv|key|engine|managed|crypto|$)|x?chacha20|x?salsa20|poly1305|camellia|fernet|sha[-_]?(224|256|384|512)|(^|[^A-Za-z0-9])sha[-_]?[23]([^A-Za-z0-9]|$)|shake[-_]?(128|256)|keccak|blake[23]|hkdf|hmac|cmac
```

## 15. Post-quantum algorithms that are already there

Ignore letter case.

```text
ml[-_]?kem|ml[-_]?dsa|slh[-_]?dsa|kyber|dilithium|sphincs|sntrup|frodo[-_]?kem|mceliece|\bhqc\b|\bxmss|\b(lms|hss)[-_](sha|shake)|\bfalcon[-_]?(512|1024)|\bfn[-_]?dsa
```

## The size of a key in settings

Ignore letter case.

```text
(size|bits|length)["']?\s*[:=]\s*["']?[0-9]{3,5}
```

## Names alone, before you read a file of settings

Letter case matters. Only on lines with a hit, and only with a tool that shows the matched words alone. It shows the name at the start of the line. If the name says that the value is a secret, or if nothing is shown, do not read the line: the matched words are enough.

```text
^\s*(export\s+|-\s+|[#;]+\s*)?["']?[A-Za-z_][A-Za-z0-9_.-]*["']?(\s*:|\s+=|=["']?\b)|^\s*([#;]+\s*)?[A-Za-z0-9_./-]*([Cc]iphers?([Ss]uites?)?|[Pp]rotocols?|[Cc]urves?|[Aa]lgorithms|KeyTypes|MACs)["']?(\s|:)
```

## How to read a hit

* **Switched off is not in use.** In a list of suites or versions, an exclamation mark or a minus in front of a name takes it out. A list of disabled algorithms names what is refused.
* **A name in a comment, a document or a test is not a use.** Count it apart, or leave it out and say so.
* **A cipher suite names several algorithms.** In ECDHE-RSA-AES256-GCM-SHA384 the key exchange is ECDHE (group 2), RSA signs (group 3), and AES-256 encrypts (group 4).
* **RSA does two things.** Encryption of a key or of data belongs to group 2. A signature belongs to group 3. If the place does not say which, treat it as group 2.
* **A hybrid counts as post-quantum,** although a classical name stands in it, as in X25519MLKEM768 and ssh-mldsa44-ed25519.
* **A certificate has two algorithms:** that of its own key, and that of the signature by its issuer. In a root certificate, which signs itself, only the key counts (RFC 5280, section 6.1).
* **TLSv1 alone means TLS 1.0.** So does PROTOCOL_TLSv1, and so does the value Tls of SslProtocols.
* **TLS 1.2 and TLS 1.3 are current, and their usual key exchange is still classical.** Look for a group such as X25519MLKEM768.
* **A named policy of a cloud provider** stands for versions and suites that the file does not show. Name the policy, and say that the page of the provider lists what is in it. ELBSecurityPolicy-2016-08 is weak today, because it accepts TLS 1.0 and 1.1 (AWS, Security policies for your Application Load Balancer).
* **A setting that only names a certificate** leaves the versions and algorithms of TLS to the defaults of the program. Name the place, and write "not read" for them.
* **RSA/ECB/PKCS1Padding in Java** is RSA with an old padding. The ECB in it is a part of the name, not a finding.
* **The name ssh-rsa in a list of algorithms** is an RSA signature with SHA-1, weak today. In front of a public key it only says that the key is an RSA key.
* **Signed tokens:** HS256 is HMAC with SHA-256 (group 4). RS256 and PS256 are RSA signatures, ES256 is ECDSA (group 3).
* **WireGuard has no setting for its algorithms.** It always uses Curve25519, ChaCha20-Poly1305 and BLAKE2s. Its settings file holds a private key, so leave it closed: the name of the file or of its folder is enough.
* **NaCl and libsodium name the purpose, not the algorithm.** crypto_box and crypto_kx use X25519, crypto_sign uses Ed25519, crypto_secretbox uses XSalsa20-Poly1305.
* **Fernet** is AES-128 in CBC mode with HMAC and SHA-256.
* **A checksum with MD5 or SHA-1** against accidents, such as a cache key, can stay (group 4). Say what it is for.
* **A checksum in a list of locked packages** belongs to the package. It is not a use in the program.
