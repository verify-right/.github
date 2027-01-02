# Verify right

> Let's make software right (reliable, secure, based on good models), mathematics understandable; AI works for not against us.

Results from large AI generated & assisted proofs (math AI slop) are mined, into `human friendly`, [`elegant`](https://www.youtube.com/watch?v=n2CBSNAVHVg), `constructive` proofs ([more `general`](https://martinescardo.github.io/HoTT-UF-in-Agda-Lecture-Notes/HoTT-UF-Agda.html#introduction); [easier to `understand`](https://www.youtube.com/watch?v=bNG53SA4n48); easy to `run` as programs not just typecheck!; easy [to refactor](https://refactoring.com/catalog/)). Attribute previous work to `acknowledge` the giants on whose shoulders we stand and people taking time to explain [`beauty of mathematics`](https://www.youtube.com/c/3blue1brown).

Focus on supporting `formal verification` software based on mathematical models ([typed FP languages](https://plfa.github.io/#part-2-programming-language-foundations); right [models for concurrency](https://www.youtube.com/watch?v=IT8W9bL-tXM); distributed systems) and `defensive cryptography`. You [can formally verify the popular languages, but it is hard](https://www.youtube.com/watch?v=Awsv0BlJgbo), modern software design was not [design or correctness](https://www.youtube.com/watch?v=xcB_LF3cdqw) - [vulnerabilities reported in such amounts that, it is near impossible to process](https://www.cybersecuritydive.com/news/nist-national-vulnerability-database/712826/), [cyberattacks surges](https://www.google.com/search?q=cybersecurity+attacks+increasing), overwhelm OS software maintainers, and cybersecurity professionals, using AI to attack is cheaper and [time to exploit is near zero](https://zerodayclock.com/).

Feel free to use (Apache 2.0), contribute (just make it clear if audience is AI or human) and [give back](https://github.com/97-things/97-things-every-programmer-should-know/blob/master/en/thing_08/README.md) - if we collectively work to strengthen cryptography, formal verification, right way to create software (based on mathematical models, not ad-hoc) - we can make software AI and quantum secure collectively, everywhere, rather than fighting in isolation against swarms of attackers.


## Conventions
branches: `develop` (AI readable, not ready for humans yet); `main` (human reviewed, explained)

## Mathematics focused on human understanding (human review, tutorials, programs)

| for AI (AI created & reviewed) | for humans (reviewed) | Content |
|---|---|---|
| [agda-tensor-geometry#ai](https://github.com/verify-right/agda-tensor-geometry/tree/develop) | [agda-tensor-geometry](https://github.com/verify-right/agda-tensor-geometry/tree/main) | Arithmetic tensor geometry |
| [agda-probability#ai](https://github.com/verify-right/agda-probability/tree/develop) | [agda-probability](https://github.com/verify-right/agda-probability/tree/main) | Finite probability, sampling, security bounds |
| [agda-polynomial-algebra#ai](https://github.com/verify-right/agda-polynomial-algebra/tree/develop) | [agda-polynomial-algebra](https://github.com/verify-right/agda-polynomial-algebra/tree/main) | Polynomial algebra, interpolation |
| [agda-coding-theory#ai](https://github.com/verify-right/agda-coding-theory/tree/develop) | [agda-coding-theory](https://github.com/verify-right/agda-coding-theory/tree/main) | Error-correcting codes and decoding |
| [agda-finite-fourier#ai](https://github.com/verify-right/agda-finite-fourier/tree/develop) | [agda-finite-fourier](https://github.com/verify-right/agda-finite-fourier/tree/main) | DFT, NTT, Walsh transforms |
| [agda-number-theory#ai](https://github.com/verify-right/agda-number-theory/tree/develop) | [agda-linear-algebra](https://github.com/verify-right/agda-linear-algebra/tree/main) | Number theory and modular arithmetic |
| [agda-linear-algebra#ai](https://github.com/verify-right/agda-linear-algebra/tree/develop) | [agda-linear-algebra](https://github.com/verify-right/agda-linear-algebra/tree/main) | Vectors, matrices, Gaussian elimination, determinants, rank, kernels, tensors |
| [agda-combinatorics#ai](https://github.com/verify-right/agda-combinatorics/tree/develop) | - | combinatorics |
| [agda-module-theory#ai](https://github.com/verify-right/agda-module-theory/tree/develop) | - | modules theory |
| [agda-math#ai](https://github.com/verify-right/agda-math/tree/develop) | - | constructive mathematics not yet integrated |

## Translated results - for AI consumption (not reviewed yet)

https://github.com/verify-right/agda-tensor-geometry/tree/develop

- Constructive Strassen preorder, tensor restrictions and finite separation certificates
- Multiplicative catalysts and asymptotic tensor comparison
- Arithmetic tensor geometry: adelic inequalities, Smith-minor bounds and valuation profiles
- Finite Gaussian response bounds, frame invariance and weighted matrix-product estimates
- Harder–Narasimhan filtrations and slope inequalities
- Standard basis theorem for integral Specht modules, including Garnir straightening and independence

https://github.com/verify-right/agda-curves/tree/develop

- Hasse–Weil bound for odd-degree hyperelliptic curves over prime fields, for arbitrary genus parameter:  (N-q-1)^2 <= 4g^2q
- Constructive Bombieri–Stepanov point-counting bounds.
- Pole semigroups and explicit dimension formulas.
- Projective-line zeta function and Euler product.
- Conditional zeta rationality and Riemann–Roch infrastructure.

## Formal verification for defensive cryptography

Zero-knowledge (ZK):
- https://github.com/verify-right/agda-nightstream - [LFDT Decentralized Trust]([https://github.com/LFDT-Nightstream](https://github.com/LFDT-Nightstream/Nightstream))
- https://github.com/verify-right/agda-smallwood
- https://github.com/verify-right/agda-sumcheck
- https://github.com/verify-right/agda-lattice-commitments
  
Post quantum/post AI cryptography ([PQC](https://csrc.nist.gov/projects/post-quantum-cryptography)):
- ML-KEM (Kyber) - FIPS 203: https://github.com/verify-right/agda-ml-kem
- ML-DSA (Dilithium) - FIPS 204: https://github.com/verify-right/agda-ml-dsa
- SLH-DSA (SPHINCS+) - FIPS 205: https://github.com/verify-right/agda-hqc
- FN-DSA (Falcon) - FIPS 206: https://github.com/verify-right/agda-falcon
- HQC: https://github.com/verify-right/agda-hqc
- XMSS and LMS - NIST SP 800-208: https://github.com/verify-right/agda-hash-signatures

Fully Homomorphic Encryption (FHE):
- https://github.com/verify-right/agda-fhe

## Tools translating proofs to software:
- https://github.com/verify-right/agda2scala

## Formal verification hardening software

Verified web apps templates:
- https://github.com/verify-right/verified-web-app

## Formal verification ensuring quantum computing correctness
- QEC: https://github.com/verify-right/agda-qec

## Software supporting understanding of mathematics
- https://github.com/dancewithheart/modern-cryptography-kata
