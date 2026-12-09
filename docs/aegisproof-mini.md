# AegisProof-mini — results

Repository: https://github.com/zenoamo/AegisProof-mini

## Claim tested
A claim about a secret can be proved and verified without revealing the secret, with artifact integrity checked end to end.

## Results
- Root protocol: one public signal, `commitment = Poseidon(secret)`, Groth16 proof generation and verification.
- Experimental mini 0.2.0: five public signals — commitment, nullifier, contextHash, policyId, epoch.
- Tamper tests pass: modified r1cs, wasm, zkey, and verification key are each detected (SHA-256 or cryptographic verification), and a failed install leaves the original intact.
- Field-element parsing rejects non-canonical, out-of-range, and wrong-type inputs.
- 40 tests passing, including error-cause preservation.
- Dependency overrides keep known-vulnerable transitive packages out (glob, minimatch, ws updated after Dependabot alerts).

## Limits
Experimental reference implementation, not production. The development ceremony is single-contributor; a production trusted setup is not established. Mixed generations (root, mini 0.2.0, FrozenCore, local-TEE, Sepolia) are mapped in `docs/STATUS.md` in that repository.
