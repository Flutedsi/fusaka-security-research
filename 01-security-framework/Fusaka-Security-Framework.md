# Fusaka Upgrade Security Assessment Framework

## Scope
This repository contains an independent security assessment of three components scheduled for the Fusaka hard fork.

## 1. PeerDAS (EIP-7598)
**Objective**  
Evaluate data-availability guarantees under the new 1/8 k=8 sampling model.

**Questions**  
- Fault tolerance when a large fraction of blobs are withheld in specific subnets  
- Detection and recovery latency for unavailable data  
- DoS vectors related to blob reconstruction or row/column encoding

## 2. EIP-7251 – MAXEB and Consolidation Requests
**Objective**  
Measure consensus client behavior under extreme validator exit / consolidation load.

**Questions**  
- Resource usage when processing thousands of exit or consolidation messages in a single slot  
- Differences between Prysm, Lighthouse, Teku, and Nimbus under sustained load  
- Risk of temporary finality loss during mass exits

## 3. secp256r1 Precompile (EIP-7212) and Passkey Integration
**Objective**  
Analyze security implications of adding secp256r1 signature verification as a precompile and its use in smart-contract wallets.

**Questions**  
- New trust assumptions introduced by device-bound keys (Secure Enclave / StrongBox)  
- Impact on key recovery and user sovereignty  
- Possible signature downgrade or malleability issues

## Methodology
- Full-node operation on Fusaka devnets / testnets  
- Targeted load and fault-injection testing  
- Client source-code review  
- Public disclosure of all results and reproducers

Research logs are maintained per topic in the respective directories.
