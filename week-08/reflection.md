# Week 8 Reflection — Practical Cryptography

**Student Name:** Aisha Shadrawy

**Date:** November 29, 2026

Answer each question in 3–5 sentences.

1. How are encryption and hashing different?

```text
Encryption is used to protect information so that others cannot read it without the correct key. Hashing is more like giving a file its own fingerprint. If something within the file changes, the hash value will also change. Unlike encryption, hashing cannot be reversed to retrieve the original information. 
```

2. How are symmetric and asymmetric cryptography different?

```text
Symmetric cryptography uses one key to encrypt and decrypt information. Asymmetric cryptography uses two separate keys that work together. One key can be shared with others, while the other needs to remain private. 
```

3. Why does a private key need stronger protection than a public key?

```text
The private key is something that only the owner should have access to. If someone else gets access to it, they could potentially pretend to be the owner. The public key does not need the same level of protection because it is meant to be shared. 
```

4. What changed between Week 6 password-based SSH and Week 8 key-based SSH? What stayed the same?

```text
In Week 6, I had to enter my account password to log in through SSH. In Week 8, I used the key pair that I created in one of the previous labs. I was still accessing the same VM, using the same username and protocol. What changed was how I proved my identity when logging in. 
```

5. Which Week 8 task felt most connected to a real cybersecurity job, and why?

```text
I would say the lab where we used hashing to determine if a file had been changed. I enjoy investigating things and figuring out what happened, so I can see how this would be useful when investigating a security incident. I also found it interesting that changing something as small as one line could produce a completely different hash value.
```

6. What question do you have about certificates, identity, or trust before Week 9?

```text
I would like to know a system determines whether a certificate can be trusted. What happens if someone creates a fake certificate? I am curious to see how a system can tell the difference between a legitimate certificate or a fake one. 
```
