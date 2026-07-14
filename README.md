# QRNG-Agent-Arms - Pre-Registration (prereg-v1)

Public pre-registration deposit for the experiment **QRNG-Agent-Arms**: a two-arm,
blinded-evaluation, fixed-N test of whether an autonomous agent's exploratory cognition
differs when steered by live quantum entropy (ANU vacuum-fluctuation QRNG) versus seeded
pseudorandom entropy through an otherwise identical, frozen pipeline.

**Frozen:** 2026-07-14, git tag `qrng-agent-arms-prereg-v1` in the (private) execution
repository. Hypotheses (PROTOCOL.md section 2) and confirmatory analyses (section 5.2)
are immutable from this deposit forward; pre-freeze amendments A-1 through A-7 are logged
with rationale in section 7a.

## Contents

- `PROTOCOL.md` - the complete pre-registered protocol
- `experiment.json` - frozen run configuration (hashed into every run record)
- `questions.json` - the pre-committed question list (268 questions)
- `randomization.json` - pre-committed arm/order assignment and CSPRNG master seed
- `SHA256-MANIFEST.json` - per-file SHA-256 hashes
- `osf-deposit-qrng-agent-arms-prereg-v1.zip` - the exact deposit bundle
- `osf-deposit-qrng-agent-arms-prereg-v1.zip.ots` - **OpenTimestamps proof**: the zip's
  SHA-256 (fcfc7053f900cff821e753d735cf61a95640142004b58782050b592d12e28618) is anchored
  in the Bitcoin blockchain, giving a cryptographic proof-of-existence independent of
  this repository. Verify with `ots verify osf-deposit-qrng-agent-arms-prereg-v1.zip.ots`.

## Outcome commitments

Both outcomes publish: BF01 >= 10 as an invariance demonstration; BF10 >= 10 as an anomaly
candidate chained to a pre-registered escalation ladder (artifact audit, independent
replication, certified-randomness source). No result is claimed at deposit time; the
main-phase Q-vs-P contrast is unexamined as of this freeze.
