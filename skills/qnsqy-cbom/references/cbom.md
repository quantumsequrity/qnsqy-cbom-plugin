# The CBOM as a file

A Cryptography Bill of Materials (CBOM) is a list of the cryptography in a system, with the place of each entry. The form is CycloneDX 1.6, as JSON.

## Rules

* One entry for each algorithm in each of its uses, and for each certificate, key and protocol. The places where it was found stand together in `evidence.occurrences`, as the path in the project and the line.
* Write only what a file says. Leave a field out when you did not read it. Do not fill in a usual key size, curve or date.
* A library is an entry with the `type` `library`, its name, and its version where the file says it, without `cryptoProperties`. A certificate or a key that a setting only names is an entry too, with the place that names it.
* Leave out passwords, tokens, keys and every other secret. A file with a private key is an entry with its file name only, because it stays closed.
* The words of `primitive`, `cryptoFunctions`, `assetType` and `type` are fixed by the schema. Use only the words below.
* `bom-ref` is a name of your choice, once in the file. `dependencies` and the fields that end in `Ref` use it.
* `aggregate` stays `incomplete`, because only text files were read.
* After writing, read the file once and check that it is correct JSON.

## Words of the schema

These are the words that you need. The schema has a few more.

| Field | Words |
|---|---|
| `type` of an entry | `cryptographic-asset`, `library` |
| `assetType` | `algorithm`, `certificate`, `protocol`, `related-crypto-material` |
| `primitive` | `ae` (authenticated encryption), `block-cipher`, `stream-cipher`, `hash`, `mac`, `kdf`, `signature`, `pke` (encryption with a public key), `key-agree`, `kem`, `drbg`, `xof`, `combiner` (a hybrid), `other`, `unknown` |
| `mode` | `cbc`, `ecb`, `ccm`, `gcm`, `cfb`, `ofb`, `ctr`, `other`, `unknown` |
| `padding` | `pkcs1v15`, `oaep`, `pkcs5`, `pkcs7`, `raw`, `other`, `unknown` |
| `cryptoFunctions` | `generate`, `keygen`, `encrypt`, `decrypt`, `digest`, `tag`, `keyderive`, `sign`, `verify`, `encapsulate`, `decapsulate`, `other`, `unknown` |
| `type` of a protocol | `tls`, `ssh`, `ipsec`, `ike`, `sstp`, `wpa`, `other`, `unknown` |
| `type` of related material | `private-key`, `public-key`, `secret-key`, `signature`, `other`, `unknown` |

`nistQuantumSecurityLevel` is 0 for everything that a quantum computer breaks. ML-KEM-512 and AES-128 have 1, ML-DSA-44 has 2, ML-KEM-768, ML-DSA-65 and AES-192 have 3, ML-KEM-1024, ML-DSA-87 and AES-256 have 5. The sets of SLH-DSA have 1, 3 or 5 for 128, 192 or 256 in their name. Leave the field out for all others.

Two properties carry the result. `qnsqy-cbom:quantum` stands on each algorithm and says in one word what a quantum computer does to it:

* `vulnerable`: breaks it, such as RSA and X25519
* `reduced`: lowers its strength, such as AES-128, Triple DES, MD5 and SHA-1
* `resistant`: such as AES-256 and SHA-384
* `post-quantum`: ML-KEM, ML-DSA and SLH-DSA
* `stateful-hash-based`: LMS and XMSS
* `post-quantum-not-nist-standard`: such as Kyber and Falcon
* `hybrid`: a classical and a post-quantum algorithm together
* `not-applicable`: HMAC, key derivation and password hashes
* `unknown`: the file does not say enough

`qnsqy-cbom:finding` stands on each entry with a finding: the rule, its severity in brackets, the reason, and what to use instead. An entry with two findings has it twice. All that is weak today begins with `weak/`, so that a program can pick it out.

| Group | Severity | Rules |
|---|---|---|
| 1 | critical | `weak/des`, `weak/export-cipher`, `weak/no-encryption` (suites with NULL) |
| 1 | high | `weak/triple-des`, `weak/rc2`, `weak/rc4`, `weak/broken-hash` (MD2, MD4, MD5), `weak/sha1-signature`, `weak/key-size`, `weak/curve`, `weak/rsa-without-padding`, `weak/protocol-version`, `weak/no-authentication` (suites with anon), `weak/random-generator`, `weak/password-hash`, `weak/key-derivation` |
| 1 | medium | `weak/ecb`, `weak/legacy-cipher` (Blowfish, CAST5, IDEA), `weak/dsa`, `weak/rsa-encryption-padding`, `weak/key-exchange` (TLS_RSA_WITH, TLS_DHE, SSH with SHA-1) |
| 2 | high | `quantum/harvest-now-decrypt-later` |
| 3 | medium | `quantum/signature` |
| 4, with an end date | low | `lifecycle/hash-function-ends` |
| not read | medium | `review/not-identified` |

## Example

```json
{
  "bomFormat": "CycloneDX",
  "specVersion": "1.6",
  "version": 1,
  "metadata": {
    "component": { "type": "application", "bom-ref": "shop", "name": "shop" },
    "properties": [
      { "name": "qnsqy-cbom:method", "value": "text files, read by an AI agent" }
    ]
  },
  "components": [
    {
      "type": "cryptographic-asset",
      "bom-ref": "rsa-2048-signature",
      "name": "RSA-2048 with SHA-256",
      "cryptoProperties": {
        "assetType": "algorithm",
        "algorithmProperties": { "primitive": "signature", "parameterSetIdentifier": "2048", "padding": "pkcs1v15", "cryptoFunctions": ["sign", "verify"], "nistQuantumSecurityLevel": 0 }
      },
      "evidence": {
        "occurrences": [
          { "location": "src/orders/receipt.py", "line": 42 },
          { "location": "src/orders/archive.py", "line": 17 }
        ]
      },
      "properties": [
        { "name": "qnsqy-cbom:quantum", "value": "vulnerable" },
        { "name": "qnsqy-cbom:finding", "value": "quantum/signature [medium] A quantum computer breaks RSA. Move to ML-DSA (FIPS 204) or SLH-DSA (FIPS 205)." }
      ]
    },
    {
      "type": "cryptographic-asset",
      "bom-ref": "x25519",
      "name": "X25519",
      "cryptoProperties": {
        "assetType": "algorithm",
        "algorithmProperties": { "primitive": "key-agree", "curve": "X25519", "cryptoFunctions": ["keyderive"], "nistQuantumSecurityLevel": 0 }
      },
      "evidence": { "occurrences": [{ "location": "deploy/web-server", "line": 12 }] },
      "properties": [
        { "name": "qnsqy-cbom:quantum", "value": "vulnerable" },
        { "name": "qnsqy-cbom:finding", "value": "quantum/harvest-now-decrypt-later [high] A quantum computer breaks X25519, and recorded data can be opened later. Move to ML-KEM (FIPS 203), for example in the hybrid X25519MLKEM768." }
      ]
    },
    {
      "type": "cryptographic-asset",
      "bom-ref": "aes-256-gcm",
      "name": "AES-256-GCM",
      "cryptoProperties": {
        "assetType": "algorithm",
        "algorithmProperties": { "primitive": "ae", "parameterSetIdentifier": "256", "mode": "gcm", "cryptoFunctions": ["encrypt", "decrypt"], "nistQuantumSecurityLevel": 5 }
      },
      "evidence": { "occurrences": [{ "location": "deploy/web-server", "line": 11 }] },
      "properties": [{ "name": "qnsqy-cbom:quantum", "value": "resistant" }]
    },
    {
      "type": "cryptographic-asset",
      "bom-ref": "tls-1.0",
      "name": "TLS 1.0",
      "cryptoProperties": {
        "assetType": "protocol",
        "protocolProperties": { "type": "tls", "version": "1.0" }
      },
      "evidence": { "occurrences": [{ "location": "deploy/web-server", "line": 10 }] },
      "properties": [
        { "name": "qnsqy-cbom:finding", "value": "weak/protocol-version [high] TLS 1.0 is a retired version (RFC 8996). Use TLS 1.3." }
      ]
    },
    {
      "type": "cryptographic-asset",
      "bom-ref": "tls-1.3",
      "name": "TLS 1.3",
      "cryptoProperties": {
        "assetType": "protocol",
        "protocolProperties": {
          "type": "tls",
          "version": "1.3",
          "cipherSuites": [
            { "name": "TLS_AES_256_GCM_SHA384", "algorithms": ["aes-256-gcm"] }
          ]
        }
      },
      "evidence": { "occurrences": [{ "location": "deploy/web-server", "line": 10 }] }
    },
    {
      "type": "cryptographic-asset",
      "bom-ref": "receipts-key",
      "name": "private key, not opened",
      "cryptoProperties": {
        "assetType": "related-crypto-material",
        "relatedCryptoMaterialProperties": { "type": "private-key" }
      },
      "evidence": { "occurrences": [{ "location": "deploy/keys/receipts" }] }
    },
    {
      "type": "cryptographic-asset",
      "bom-ref": "server-certificate",
      "name": "shop.example",
      "cryptoProperties": {
        "assetType": "certificate",
        "certificateProperties": { "subjectName": "CN=shop.example", "notValidAfter": "2031-01-01T00:00:00Z", "signatureAlgorithmRef": "rsa-2048-signature", "certificateFormat": "X.509" }
      },
      "evidence": { "occurrences": [{ "location": "deploy/certificates/shop", "line": 1 }] }
    }
  ],
  "dependencies": [
    { "ref": "shop", "dependsOn": ["rsa-2048-signature", "tls-1.0", "tls-1.3"] },
    { "ref": "tls-1.3", "dependsOn": ["x25519", "aes-256-gcm", "server-certificate"] }
  ],
  "compositions": [{ "aggregate": "incomplete", "assemblies": ["shop"] }]
}
```
