# LayerZero V2 Audit Notes

Security research notes from the LayerZero x Stellar Endpoint audit competition on Code4rena (April 2026, prize pool $101,000 USDC).

**Scope:** LayerZero V2 Soroban/Rust implementation · 5,002 SLoC  
**Result:** Finding submitted as HIGH · Ruled duplicate (133 competing submissions on same vector)

---

## Finding: Security Config Downgrade During Receive Library Grace Period

**Severity:** HIGH (submitted) · Duplicate of primary submission S-401  
**Category:** Temporal state vulnerability / access control logic

### Summary

During the grace period when a receive library is being rotated, a malicious or compromised party can exploit the transition window to downgrade security configuration. The protocol temporarily accepts messages validated by the old library while the new library has already been set — creating a window where weaker security parameters remain effective.

### Root Cause

The grace period mechanism allows the old `receiveLibrary` to remain valid for a configurable time after rotation. However, security-critical configuration (executor config, ULN config) is not frozen at the moment of library rotation — it remains mutable during the grace period by the original library's authority.

This creates a TOCTOU (Time-of-check-to-time-of-use) condition:

```
t=0   New library set, grace period starts
t=1   Attacker downgrades security config on old library
t=2   Messages validated by old library with degraded config ← exploit window
t=T   Grace period expires, old library invalidated
```

### Impact

- Messages can be validated with fewer required DVNs than the application intended
- Confirmation threshold can be reduced below safe levels
- Attack window scales with grace period duration (configurable, potentially days)

### Proof of Concept

Working PoC test written in Rust/Soroban — demonstrates the vulnerability by:
1. Setting a new receive library with a grace period
2. Downgrading security config on the old library during grace period
3. Showing that messages are accepted with degraded validation

Test result: `1 passed; 0 failed`

### Recommended Fix

Freeze security-critical configuration for the old library at the moment of rotation initiation. Any config changes to the outgoing library after rotation should be rejected or require the grace period to restart.

---

## Audit Context

**Environment setup:** WSL2 · Ubuntu · Rust 1.85 · wasm32-unknown-unknown target · Stellar CLI  
**Methodology:** Manual code review, architectural analysis, temporal state vulnerability patterns  
**Submission:** Code4rena platform · Ethereum address registered for payouts

### Vulnerability Categories Reviewed

- Temporal state / grace period mechanics
- Access control during library rotation
- DVN configuration mutability
- Cross-library message validation logic
- Executor config inheritance across library transitions

---

## References

- [LayerZero V2 Documentation](https://docs.layerzero.network)
- [Code4rena Contest](https://code4rena.com)
- [Soroban Smart Contracts (Stellar)](https://soroban.stellar.org)

---

*Part of [DenisZDV](https://github.com/DenisZDV) Web3 security research*
