# HE³DB — Optimized Homomorphic Encrypted Database

**Developer: Suraj Kumar**

This project is an extended and optimized implementation based on the HE³DB encrypted database system.

My work focuses on improving the execution performance of encrypted database queries by identifying independent homomorphic operations and parallelizing them using **OpenMP**.

On my benchmark workload, the optimized implementation achieved **up to 2.5× speedup** compared with sequential execution.

---

## Overview

Fully Homomorphic Encryption (FHE) allows computations to be performed directly on encrypted data without decrypting it first.

This makes it possible to perform database operations while keeping the underlying data encrypted.

The overall workflow is:

```text
Database Records
       ↓
    Encryption
       ↓
Encrypted Records
       ↓
Homomorphic Operations
       ↓
Encrypted Query Evaluation
       ↓
Encrypted Result
       ↓
    Decryption
       ↓
   Final Result
