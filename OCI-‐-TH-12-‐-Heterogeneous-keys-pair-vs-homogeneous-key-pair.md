# Heterogeneous keys pair vs homogeneous key pair

### 1 Homogeneous Key Pair (Symmetric Topology)

A homogeneous key pair relies on identical key types or algorithms for both encryption
and decryption-most commonly implemented using Symmetric Encryption (AES)@

**How it works**

The exact same secret key (or identical key material shared across a
single topology) is used to both lock (encrypt) and unlock (decrypt) data.

**Supported OCI Algorithm** 

Advanced Encryption Standard ( AES ) with key lengths of
128, 192, or 256 bits.

**Primary Use Cases**

Encrypting data at rest across OCI services such as Block
Volumes, Object Storage buckets, File Storage, and Autonomous Databases.

It offers fast performance and simple management within a single
environment, but securely sharing the secret key across external systems or untrusted
networks carries higher risk.

### 2 Heterogeneous Key Pair (Asymmetric / Mixed Topology)

A heterogeneous key pair involves two different, mathematically linked keys (or distinct
key algorithms across different layers) where one key performs an operation that only the
other can reverse-implemented using Asymmetric Encryption

**How it works** 

The pair consists of a Public Key (which can be freely distributed to
encrypt data or verify signatures) and a Private Key (kept strictly secret inside OCI Vault
to decrypt data or generate digital signatures). In broader enterprise architectures, it can
also refer to pairing different key algorithms (eg, RSA for key exchange and AES for bulk
data encryption, known as envelope encryption).

**Supported OCI Algorithms** 

RSA (2048, 3072, or 4096 bits) and ECDSA (Elliptic Curve
Digital Signature Algorithm).

**Primary Use Cases** 

Digital signing, code verification, SSL/TLS certificates, SSH
instance authentication, and secure cross-system data exchange where the sender
should not have decryption access.

. It eliminates the need to share private secrets across environments, but
it is computationally slower than symmetric encryption and requires stricter lifecycle
management for public/private key pairs.
