We are using the following algo/parameter/nbits scheme

| Algo/param         | libgcrypt algorithm name | libgcrypt nbits |
| ----               | ----                   | ---             |
| ML-DSA-44          | mldsa                  | 128             |
| ML-DSA-65          | mldsa                  | 192             |
| ML-DSA-87          | mldsa                  | 256             |
| ML-KEM-512         | mlkem                  | 128             |
| ML-KEM-768         | mlkem                  | 192             |
| ML-KEM-1024        | mlkem                  | 256             |
| SLH-DSA-SHA2-128s  | slh_dsa_sha2_s         | 128             |
| SLH-DSA-SHAKE-128s | slh_dsa_shake_s         | 128             |
| SLH-DSA-SHA2-128f  | slh_dsa_sha2_f         | 128             |
| SLH-DSA-SHAKE-128f | slh_dsa_shake_f         | 128             |
| SLH-DSA-SHA2-128s  | slh_dsa_sha2_s         | 192             |
| ...                | ...                    | ...             |
| SLH-DSA-SHAKE-256f | slh_dsa_sha2_f         | 256             |


## Reference implementation

### SPHINCS⁺ 

Scott Fluhrer 2023-11-23 on pqc-forum@list.hist.gov: "The implementation that matches the draft FIPS 205 is in the consistent-basew branch."