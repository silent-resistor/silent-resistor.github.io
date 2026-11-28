---
title: "Breaking Cryto the Simple Way"
date: 2026-11-28
weight: 1
---

## 1. Introduction
- Cryptography is desgined to protect sensitive data, but its only effective when implemented correctly. Even small mistakes in how cryptographic systems are set up can open the door for the attackers. 
- These mistakes are surprisingly common and often become "Quick wins" during penetration testing or real world attacks.
- For example, using a weak encryption key or a predictable random number generator can amke encryption easier to break. Similarly, exposing secrets like API keys in client-side code gives attackers  everything they need to bypass cryptographic protections. The key takeway here its that it's not always the algorithm itself that's flawed - It's how its used.


## 2. Brute-forcing keys
- Cryptography relies on the premise that keys used in encryption are computationally infeasible to guess. A "Strong" key is one that provies a high level of entrophy (unpredictability) and sufficient length to make brute force attacks impractical. 
- For example, a 128-bit key has 2^128 possible combinations, which would take centuries to brute-force using modern hardware.

### 2.1 Charcteristics of Strong keys
```txt
- Longer keys, higher computational effort to bruteforce
- Entrophy - keys must be random, not derived from predictable inputs like timestamp or user data.
- Uniqueness - keys must be unique across different encryptions or systems to prevent correlation attacks.
```
- When these principles are violated, keys become vulnerable to brute-force or mathematical attacks.

### 2.2 Math of RSA
- RSA encryption, named after its inventors Rivest, Shamir, Adleman, is based on the difficulty of factoring large numbers
- **A public key: (n, e)**
    - Anyone in the world is allowed to see these two numbers to lock (encrypt) messages for you.
    - `n = p × q` (The Outer Clock Size):
        - What it is: You pick two massive, secret prime numbers (`p` and `q`) and multiply them together to get n.
        - `n` is the size of the main clock where your actual secret message gets scrambled and unscrambled. Because `n` is huge (often 2048 bits long), nobody can work backward to figure out which two primes `p` and `q` were multiplied to make it.
    - `e = 65537` (The Locking Power):
        - (Quick note: The standard public exponent is 65537, and have no inverse—just like 3 on a 12-hour clock failed earlier because they are not-coprimes! 65537 is prime, means pairing with any number, makes that pair coprimes, and guarentess an inverse exists.)
        - Instead of multiplying your message(`m`) by `e`, RSA raises your message `m` to the power of e on the n-clock: `Encrypted message (c) = m^e φ(n)`

- **The Private Key: (n, d)**
    - Only you know these numbers. They are built using your secret primes p and q so that only you can unlock the message.
    - `φ(n) = (p - 1) × (q - 1)` (The Secret Inner Clock Size):
        - Euler's totient function φ(n) counts how many numbers smaller than n don't share any factors with n. Because p and q are prime, there is a fast shortcut to find it: (p - 1)(q - 1).
        - Clock meaning: By Euler's Theorem, exponents on the outer n-clock naturally repeat every \(\phi(n)\) steps. That makes φ(n) the hidden inner clock that controls how exponents wrap around.
        - Why it's secure: Anyone can see n, but only someone who knows the secret primes p and q can calculate φ(n).

    - `d = inverse(e,φ(n))` the unlocking power
        - Python's inverse(e, phi_n) finds the exact whole number d that makes `e × d` land on 1 on the φ(n)-clock: `e x d = 1 φ(n)`
        - When you raise the encrypted message `c` to the power of `d` on the outer n-clock, the exponents combine: 
            - `c^d = (m^e)^d = m^(exd) = m^(1+kφ(n)) = m (mod n)`, where `e x d = 1 + kφ(n)`
            - `c^d (mod n) = m`
            - `m = pow(c, d, n)` where n is clock size to wrap c^d around.
        - Remember, how do we choose `d=inverse(e, φ(n))`, that guarenteed `e x d` wraps around the inner `φ(n) - clock` and lands on 1:  `e x d = 1 + kφ(n)`
        - Because `e × d` wraps around the inner φ(n)-clock and lands right on 1. and original secret message `m` pops right back.
  
- the security of RSA depends on the difficulty of factoring (n) into its prime components (p) and (q). However, if (p) or (q) is poorly generated or shared across keys, this foundationla assumption breaks down.

### 2.3 How Factorization Time Increases Exponentially
- To demonstrate how factoring time grows with larger primes, we will test factorization for different values of (`n= p*q`) using the python.
```python
import time
from sympy.ntheory improt factorint

# small n (productt of two small primes)
n_small = 253 # 11 x 23
start = time.time()
factorint(n_small)
print(f"Time to factor {n_small}: {timetime() - start:.6f} seconds")

# medium n
n_medium = 988027 #941 x 1051
start = time.time()
factorint(n_medium)
print(f"Time to factor {n_medium}: {timetime() - start:.6f} seconds")

# large n
n_large = 2147483647 # a large prime
start = time.time()
factorint(n_large)
print(f"Time to factor {n_large}: {timetime() - start:.6f} seconds")
```
- The above script wil have an output of 
```txt
Time to factor 253: 0.000019 seconds
Time to factor 988027: 0.000041 seconds
Time to factor 2147483647: 0.000094 seconds
```
- As prime numbers grow larget, factorism time increases exponentially, making brute-force factorization infeasible for properly generated RSA keys.

### 2.4 What is "P's and Q's"
- The [paper](https://www.cl.cam.ac.uk/archive/rja14/Papers/psandqs.pdf) "P's and Q's" by Ross Anderson and Serge Vaudenay explores how poor randomness in RSA key generation can lead to server vulnerabilites. It outlies key weakness that attackers can exploit.

- **Predictable Primes:**
    - If (p) and (q) are generated using a weak random generator (eg. seeded with the system time), an attacker can recreate the key generation process and derive the primes.

- **Shared Primes Across the keys:**
    - When multiple RSA keys share a common prime(p), the attacker can use the greatest common divisor (GCD) method to factor `n1=pxq1` and `n2=pxq2`, breaking both keys.

- **Small differences between primes:**
    - If (p) and (q) are too close in value, efficient algorithms such as `Fermat's factorisation` method can quickly factor (n).

- **Mathematical Exploits Using GCD:**
    - The GCD of two public keys that share a prime can be computed in polynomial time: `GCD(n1,n2) = p`

- These vulnerabilites highlight the critcal importance of randomness and diversity in prime generation fro RSA security.

### 2.5 Exercise
- **Note:** Remember to include all values and required imports. The factoring step is not required in the script.
- Using the c,n and e, which are crucial components fo the encryption process. The RSA algorithm also utilises two large prime numbers, p and q. Can you uncover the below hidden text behind it ? Follow along to build a script that will uncover the hidden text.
```txt
Public Key: n = 43941819371451617899582143885098799360907134939870946637129466519309346255747  
Exponent: e = 65537  
Ciphertext: c = 9002431156311360251224219512084136121048022631163334079215596223698721862766
```

- your task is to recover the plaintext by factoring `n` and deriving the private key. the challenge assumes `n` is a product of two weakly generated primes p,q

### 2.6 Factoring
- Since (n) is the product of two large primes (p,q), factorism is the first step. Modern factoring tools liek `MSIEVE` or `YAFU`, can be used for purpose. However, for educational purposes, we can use python and a libary liek `sympy`.
- Use the following python code to factor (n) into (p) and (q):
- Note: This computation takes a lot of processing power, so if you are using attackbox, we strogly recommend that you skip this step and follow along.
```python
from sympy import factorint
from Crypt.Util.number import inverse, long_to_bytes

# Given values
# public key (n, e) 
n = 43941819371451617899582143885098799360907134939870946637129466519309346255747
e = 65537

# Cipher text
c = 9002431156311360251224219512084136121048022631163334079215596223698721862766

# FActor n
factors = factorint(n)
p,q = factors.keys()

# gather from the factordb.com by entering n there.
# p = 205237461320000835821812139013267110933
# q = 214102333408513040694153189550512987959
print("prime numbers:")
print("p=",p) 
print("q=",q) 
#Alternatively, you can use [factorDB](https://factordb.com/) and search for the prime numbers of (n).


#Compute phi
#Using the two prime numbers, calculate phi(n), where
phi_n = (p-1) * (q-1)
print("Phi(n)= ", phi_n)

#finding private key
# private key component (d) is the modular inverse of (e) modulo (ϕ(n))
d = inverse(e, phi_n)
print("private key (d): " d)

#decrypting the cyphere text
# now we have the (d), decrypt the given cyphertext (c)
plaintext = pow(c, d, n) #  where n is clock size 
flag = long_to_bytes(plaintext)
print(flag.decode())
print("Decrypted plaintext: ", flag)
```

## 3. Breaking Hashes
- Hashing is a cryptographic process that transforms an input into a fixed-size string. Often called Hash.
- The transformation is one-way, meaning its not feasible to reverse the hash to recover the original input. Hashing is used for 
    - **Password Storage**: Instead of storing plaintext passwords, systems store their hashes, during login, the input password is hashed and compared to the stored hash.
    - **Data Integrity**: Hashes verify that data has not been altered during the transmission
    - **Message Authentication**: Hashes combined with the secret key verify that a message hasnt been tamepared.

### 3.1 Common Vulnerabilities in Hashing.
- **Weak Hash Algorithms:** 
    - Older algorithms like MD5 and SHA-1 are considered insecure due to their susceptibiity to collisions (two input producing same hash). Attackers can exploit this to craft malicious data with the same hash.
- **Lack fo Salting**: 
    - When the same input consistently produces the same hash, attackers can precomputed databases (rainbow tables) to reverse the hash to its original value. Salting - adding a unique, random value to each input before hashing - prevents this.

- **Insecure HMACs**
    - Hash based Message Authentication Codes (HMACs) rely on hash function combined with the secret key to ensure message authenticaity. Weaknesses arise when:
        - Hash function is insecure
        - the key is short, predictable or reused.
    

### 3.2 SHA-256 Isnt Ideal for Password Hashing
- SHA-256 is a widely used cryptographic hash function, particularly for verifying data integrity in digital signatures and fire verification.
- Its designed to be fast and efficient, which is perfect for thos applications. However, when it comes to password hasing, speed is the enemy.

- Attackes rely on brute force and dictionary attacks to guess the passwords. The faster a hash function runs, the faster it can test password guesses. SHA-256, like MD5, SHA-1, is optimizzed for speed, making it a poor choic for password storage.
- On modern GPUs, attackers can compute billions of SHA-256 hashes per second, making brute force attacks highly effective. This is why Password Hashing Schemes (PHS) like Argon2, bcrypt, and PBKDF2 exist. These functions are specifically designed to be computationally expensive, slowing down brute force attacks.

- One of key advantage of password hasing schemes is adaptability. SHA-256 takes fixed amount of time to compute the hash, but bcrypt and Argon2 allow developers to adjust their cost parameters, mean that as computing power increases, the functions can be reconfigured to stay slow, keeping attacks impractical.

- To put this into perspective, here's a rough comparision of how many hashes per second different alogirithms can process using GUP acceleration.

| Hash Function   |  Hashes per second (approximate, gpu accelerated) |
|-----------------|---------------------------------------------------|
| MD5               |  ~100 billion H/s |
| SHA-256 | ~1 billion H/s |
| bcrypt (cost=12)  | ~1000 H/S |
| Argon2id          | ~100 H/S  |


### 3.3 Choosing the Right Hashing Function

| Purpose           | Recommeded Hasing Method | Why ? |
|-------------------|--------------------------|-------|
| Storing Passwords | Argon2, bcrypt, PBKDF2   | Designed to be slow and adaptive making brute force attacks impractical |
| Data Integrity    | SHA-256, SHA-3, BLAKE2    | Fast, efficient, but unsuitable for password security |
|Message Authenication (HMAC) | HMAC-SHA256, HMAC-SHA3 | used for verify message integrity, not for storing passwords | 


### 3.4 Challenge
- HMAC is crytpographic method to verify the integrity and authenticity of a message. It combines a cryptographic hash function with secret key. If an attacker can determine the secret key, they can forge valid HMACs and manipulate messages.

- In this challenge, you are given a message along with HMAC-SHA1 digest, however the secret key used for signing is weak. Your objective is to recover the key.

- Below is the message and sha1 digest of the Message.
```
Message: CanYouGuessMySecret
SHA1-Digest: 1484c3a5d65a55d70984b4d10b1884bda8876c1d
```

### 3.5 Solution
- Since we know the format is HMAC-SHA1, we will use hashcat with mode 150.
```bash
echo -n "1484c3a5d65a55d70984b4d10b1884bda8876c1d:CanYouGuessMySecret" > digest.hash
hashcat -a -0 -m 150 digest.txt /usr/share/wordlists/rockyou.txt
```


## 4. Exposed Keys
### 4.1 Risks of Exposing Cryptogrphic keys in Cliet-side code

- Exposing cryptographic keys in the client-side code is common yet critical mistake. When keys are included in code that runs in the user' browser, anyone with access to the application can retrieve and misuse those keys. This defeats the purpose of encryption and authentication, as the attacker gain direct access to the mechanism meat to protect the data.

- Key risks include
    - Unauthorized Access.
    - Data Tampering
    - API Abuse.

- Common Scenarios of Key Exposure.
    - hardcosed API keys in Java script.
    - Encryption keys in client-side frameworks 
    - Unsecured configuration files

### 4.2 Exercise

```python
# install pycryptodome, requests 
import requests
import base64
from Crypto.Cipher import AES
from Crypto.Util.Padding import pad

# configuration
url = "http://bcts.thm/labs/lab3/process.php"
encryption_key = b"1234567890123456"
wordlist_path = "wordlist.txt"

def encrypt_messege(word, iv):
    padded_messege = pad(word.encode(), AES.block_size)
    cipher = AES.new(encryption_key, AES.MODE_CBC, iv)
    ciphertext = cipher.encrypt(padded_messege)
    base64_ciphertext = base64.b64encode(ciphertext).decode()
    base64_iv = base64.b64encode(iv).decode()
    return base64_ciphertext, base64_iv

def send_payload(ciphertext, iv):
    payload = {"data": ciphertext, "iv": iv}
    response = requests.post(url, json=payload)
    return response.text

def bruteforce():
    with open(wordlist_path,"r") as f:
        words = f.readlines()

    for word in words:
        word = word.strip()
        iv = AES.get_random_bytes(16)
        ciphertext, iv_base64 = encrypt_messege(word, iv)
        response = send_payload(ciphertext, iv_base64)
        print(f"Response: {response}")
        if "Access granted!" in response:
            print(f"[+] Found the correct message: {word}")
            break


if __name__ == "__main__":
    bruteforce()
```



## 5. Bit Flipping Attacks
### 5.1 Uauthenticated Encryption
- It refers to encryption that does not include a mechanism to verify the integrity or authenticity of cipertext. This means that an attacker can modify data data is in transit, and the system will still accept and process it without detecting any tampering.
- When the application decrypts tamepered ciphertext without verifying its integrity, an attacker can manipuate the paintext in predictable ways. This is root cause of bit-fliping attacks.
- A classic example is AES in CBC (Cipher Blocking chaining) mode without an authentication tag. AES-CBC encrypts data securely but does not ensure integrity. If an attacker modify the ciperhtext, they can manipulate certain bits of teh decrypted plaintext without the encryption.
- This leads to bit-flipping attacks, where an attacker changes ciphertext in a way that resulst in controlled modifications in the plaintext.


### 5.2 Bit Flipping Attacks
- Bit flipping attacks target systems that use unauthenticated encryption, allowing attacker to modify ciphertext so that decrypted plaintext is manipulated in predictable ways. This type of attack is particularly dangerous when systems assume encrypted data is inherently safe to trrust without verifying its integrity.

- Encryption schemes like AES-CBC, are vulnerable to bit flipping when no integrity check, such as MAC is applied, In CBC mode,
    - The plaintext is XORed with the previous ciphertext block before encryption.
    - If an attacker alters bits in a cipher text block, it changes the corresponding plaintext block during decrytpion.

- For example, consider an encrypted payload: `{"role": "0"}`
- If this ciphertext is tampered with, the role could be escalted to "1". Without integrity protection, the system would accept the manipuated plaintext as legitimate.
```python
import base64, sys
from binascii import unhexlify, hexlify

original_token = sys.argv[1] # Your encrypted role token goes here

try:
    cipher_bytes = bytearray(unhexlify(original_token))
except ValueError:
    print("Invalid token format! Make sure it's a valid hex string.")
    exit(1)

# AES block size
block_size = 16

# Debug: Print IV (first 16 bytes) before modification
print("\n[DEBUG] Original IV (First 16 Bytes):", hexlify(cipher_bytes[:block_size]).decode())

guest_offset = 0

xor_diff = [
    0x01,  # '0' -> '1'
]

# Apply bit flipping to the IV (first 16 bytes)
for i, diff in enumerate(xor_diff):
    print(f"[DEBUG] Modifying byte at offset {guest_offset + i}: {hex(cipher_bytes[guest_offset + i])} XOR {hex(diff)}")
    cipher_bytes[guest_offset + i] ^= diff

print("\n[DEBUG] Modified IV (First 16 Bytes):", hexlify(cipher_bytes[:block_size]).decode())

# Encode the modified token back to hex
modified_token = hexlify(cipher_bytes).decode()

print("\nModified Token:")
print(modified_token)
print("\nUse this token as the new 'role' cookie in your browser to log in as admin.")
```



































