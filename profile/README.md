# Verify right

Formal verification `strengthening cryptography defensive` progress and `formal verification of software`.  
Use `constructive mathematics` and `best software development practices` (refactoring, FP, agile) to build `elegant`, `reusable`, `easy to understand by humans` and AI mathematics.  
For every result, we aim to reference prior research and acknowledge the giants on whose shoulders we stand.

Results are mined from large AI-assisted Lean developments including: [FLT](https://github.com/ImperialCollegeLondon/FLT), [flt-regular](https://github.com/leanprover-community/flt-regular)
[openai/math](https://github.com/openai/math), [anthropics/formal-math](https://github.com/anthropics/formal-math),
[google-deepmind/formal-papers](https://github.com/google-deepmind/formal-papers),
[facebookresearch/atlas-lean](https://github.com/facebookresearch/atlas-lean/),
[GRH](https://github.com/lsernau/grh-lean), [riemann-hypothesis](https://github.com/leanprover-community/riemann-hypothesis),
[google-deepmind/superhuman](https://github.com/google-deepmind/superhuman).
  
and Lean libraries based on from them: [TauCeti](https://github.com/TauCetiProject/TauCeti).
also [mathlib4](https://github.com/leanprover-community/mathlib4) and specialized: [PrimeNumberTheoremAnd](https://github.com/AlexKontorovich/PrimeNumberTheoremAnd), [ArkLib](https://github.com/Verified-zkEVM/ArkLib),
[CompPoly](https://github.com/Verified-zkEVM/CompPoly)
[Stat-Lean](https://github.com/StatLean/Stat-Lean), [LeanInfoTheory](https://github.com/serhatemrecoban/LeanInfoTheory),
[PQSB](https://github.com/EspressoSystems/PQSB/tree/main/pqsb-lean), [arlib](https://github.com/meelgroup/arlib), [AddCombi](https://github.com/leanprover-community/add-combi)

Reusable and applicable to cryptography fragments are translated and improved into constructive proofs in Agda:

General purpose mathematical foundations:
- https://github.com/verify-right/agda-probability - finite probability, sampling, security bounds
- https://github.com/verify-right/agda-polynomial-algebra - polynomial algebra, interpolation
- https://github.com/verify-right/agda-coding-theory - error-correcting codes and decoding
- https://github.com/verify-right/agda-finite-fourier - DFT, NTT, Walsh transforms
- https://github.com/verify-right/agda-number-theory - number theory and modular arithmetic
- https://github.com/verify-right/agda-tensor-geometry - arithmetic tensor geometry
- https://github.com/verify-right/agda-math - general constructive mathematics

Cryptography targets:

Agda ZK:
- https://github.com/verify-right/agda-nightstream
- https://github.com/verify-right/agda-smallwood
- https://github.com/verify-right/agda-sumcheck

Repos PQC:
- ML-KEM - FIPS 203: https://github.com/verify-right/agda-ml-kem
- ML-DSA - FIPS 204: https://github.com/verify-right/agda-ml-dsa
- SLH-DSA - FIPS 205: https://github.com/verify-right/agda-hqc
- FN-DSA - FIPS 206: https://github.com/verify-right/agda-falcon
- NIST SP 800-208: https://github.com/verify-right/agda-hash-signatures

Other cryptography:
- https://github.com/verify-right/agda-lattice-commitments - lattice-based commitments
- https://github.com/verify-right/agda-fhe - fully Homomorphic Encryption

Quantum computing correctness:
- QEC: https://github.com/verify-right/agda-qec

Tools to extract proofs into software
- https://github.com/verify-right/agda2scala

Verified web apps templates:
- https://github.com/verify-right/verified-web-app

All developments released on Apache 2.0 feel free to use and contribute. Let's make mathematics works for us, not against us!
