# What's this mess with all the implementations ? 

Kyber:
* K1: Straightforward adaptation of [Coron et al](https://eprint.iacr.org/2021/1615) for Cortex-M4. Available [here](https://github.com/uclcrypto/pqm4_masked/files/8049274/implems.zip).
* [K2/K3](https://github.com/uclcrypto/pqm4_masked/tree/master/crypto_kem/kyber768/m4fspeed_masked): Our new implementations. K2 is C-only masked gadgets (hence broken by lower-order leakage), K3 has ASM masked gadgets to prevent transitions. In this repository, integrated in the [PQM4](https://github.com/mupq/pqm4) framework.

Saber:
* S1: Straightforward adaptation of [Coron et al](https://eprint.iacr.org/2021/1615) for Cortex-M4. Available [here](https://github.com/uclcrypto/pqm4_masked/files/8049274/implems.zip).
* [S2/S3](https://github.com/uclcrypto/pqm4_masked/tree/master/crypto_kem/saber/m4fspeed_masked): Our new implementations. S2 is C-only masked gadgets (hence broken by lower-order leakage), S3 has ASM masked gadgets to prevent transitions. In this repository, integrated in the [PQM4](https://github.com/mupq/pqm4) framework.

