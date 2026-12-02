---
title: "Insecure Randomness"
date: 2026-12-03
weight: 5
---

## 1. Introduction
- Insecure randomness occurs when web applications use predictable or poorly generated random values, making them vulnerable to attacks. While randomness is essential for securing tokens, session IDs, and cryptographic keys, insecure implementation can allow attackers to exploit these predictable values to bypass authentication, hijack sessions, or even decrypt sensitive data.

- In this session, we will explore techniques to identify and exploit vulnerabilities caused by insecure randomness. This will provide you with the knowledge to assess and enhance the security of web applications by ensuring proper random number generation practices.



## 2. Types of Random Number Generators

### 2.1 True Random Number Generator (TRNG)
- TRNGs generate randomness by relying on unpredictable physical phenomena like thermal noise or radioactive decay. Since these generators stem from natural events, they produce inherently random values.
- TRNGs are commonly used in highly sensitive cryptographic operations, such as generating the keys for algorithms like RSA, or ECC. These keys are then used in tasks like encryptions, digital signatures, and certification creation, where unpredictability is crucial for security. 
- However, TRNG require specialized hardware and can be slower than other RNGs, making them less suitable for tasks for requireing rapid number generation.
![TRNGs](/resources_webapp_redteaming/trngs.svg)


- As shown in the above figure, the basic workflow includes capturing a seeding value from a natural unpredictable physical source. This value is then fed into hardware that performs a non-deterministic transformatin to generate a sequence of truly random, unpredictable numbers. 
- The output of TRNGs cant be predicted or reproduced, making them ideal for  high security cryptographic operations.

### 2.2 Pseudorandom Number Generator (PRNG)
- PRNGs, unlike TRNGs, generate random numbers algorithmically based on an intial seed value. While they may appear random, they are deterministric, meaning the same seed will always produce the same sequence of the numbers.
- PRNGs are faster and more efficient than TRNGs and are suitabel for applications that quickly need large quantities of random numbers, like simulations or gaming. 
- However, since they are algorithmic, predictability becomes risk if an attacker can deduce the seed or its generation method.

#### 2.2.1 Statistical PRNG
- Statistical PRNG are designed to produce numbers that pass statistical randomness tests, meaning the numbers appear random and lack obvious patterns. These generators are widely used in non-security applications such as simulations, statistical sampling, and gaming, where randomness is required but not in a security critical context.
- however, statistical PRNGs are deterministic by nature, meaning the same seed value will always produce the same sequence of numbers. This predictability makes them unsuitable for cryptographic tasks where unpredictability is paramount.


#### 2.2.2 Cryptographically Secure PRNG (CSPRNG)
- A CSPRNG is a form of PRNG designed for cryptographic purposes, where randomness must be unpredictable and resistant to attack. Unlike statistical PRNGs, CSPRNGs produce computationally infeasible outputs to reverse engineer, even if some of the output or internal state is known.
- CSPRNGs are critical in security sensitive applications, including encryptions key generation, sessions tokens, and secure random number generations for protocols. These generators must meet stringent requirements to ensure their output cant be predicted, providing strong protection against cryptographic attacks.
- While they may be slower than statistical PRNGs due to additional security measures, they are essential for ensuring the integrity and security of cryptographic operations.






## 4. Weak or Insufficient Entropy
- This technique will cover a scenario where random number generatin suffers from poor or insufficient entropy. As discussed earlier, entropy refers to the unpredictability or randomness in a system, often derived from sources like environmental factors.
- When these entropy sources are weak or insufficient, the generated random values are not truely random and become vulnerable to attacks.

- For example, if an encryption key is generated using lwo-entropy data, such as a timestamp, an attacker could use this predictable information to reduce the complexity of finding the key. 
- Similarly, poor entropy sources, liek system clocks, or predictable user inputs, can lead to weak randomness in applications.

### 4.1 Practical Scenario
- In this scenario, an attacker can exploit predictability of the entropy to determine the values produced by the random number generator.
- We will see how entropy in token generation leads to security vulnerabilit







































