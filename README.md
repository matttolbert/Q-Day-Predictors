# Q-Day-Predictors
Critical Metrics to Watch
1. Below-Threshold Error Correction
This is the most important milestone. The ability to operate below the error-correction threshold, where adding more qubits to a code actually reduces the logical error rate instead of making it worse, represents a fundamental shift from NISQ to fault-tolerant quantum computing ￼.
What to monitor:
   ∙    Error suppression factor (Λ) — systems should achieve Λ > 2, meaning logical error is reduced by more than 2× when increasing code distance ￼
   ∙    Whether logical qubit lifetimes exceed the best physical qubit lifetimes
   ∙    Google’s Willow chip demonstrated this in late 2024/early 2025, showing exponential error suppression with each increase in code size from 3×3 to 5×5 to 7×7 lattices ￼
2. Logical Qubit Count and Quality
Breaking RSA-2048 requires approximately 1,730 logical qubits and on the order of 2^36 quantum gate operations ￼.
Red flags to watch for:
   ∙    Systems reaching hundreds, then thousands of true fault-tolerant logical qubits
   ∙    Be wary of misleading claims — some companies stretch the term “logical qubit” to include distance-2 codes that can only detect errors, not correct them, or Clifford-only qubits that cannot run Shor’s algorithm ￼
3. Physical Qubit Requirements
Each logical qubit requires hundreds to thousands of physical qubits for error correction, meaning factoring RSA-2048 may require a few million physical qubits with reasonable error rates ￼.
Current status:
   ∙    Current systems across all architectures lack both the qubit connectivity and gate fidelities needed for cryptographically relevant computation, even when they exceed 1,000 physical qubits ￼
4. Target Error Rates
Useful quantum computations require achieving logical error rates of 10^-15 to 10^-18, a massive gap from the current one-in-a-thousand error rates ￼.
Threshold benchmarks:
   ∙    The quantum threshold theorem shows that error correction works if individual quantum gate error rates stay below 1-3% ￼
   ∙    Current state-of-the-art quantum computers have error rates in the range of 1% to 0.1% (one error per 100-1000 operations) ￼
5. ECDLP Challenge Ladder Progress
A new benchmark system provides a “transparent, fine-grained ruler” for measuring quantum progress, spanning from 6-bit challenges up to the full 256-bit secp256k1 curve used in Bitcoin ￼.
What to track:
   ∙    Public announcements of solving progressively larger challenges (30-bit, 64-bit, 128-bit, etc.)
   ∙    Each successful challenge provides concrete evidence of where quantum computers stand in the race between encryption and quantum decryption ￼
Warning Timeline
Based on current trajectories:
   ∙    2026-2027: Expect to see expanded below-threshold demonstrations and scaling to tens of logical qubits
   ∙    Late 2020s: Systems potentially solving smaller ECDLP challenges (64-128 bit range)
   ∙    Early 2030s: Industry consensus places the probability of a CRQC existing by 2035 at greater than 50% ￼
What NOT to Worry About Yet
Claims of “quantum advantage” currently target contrived tasks, and quantum annealers with thousands of qubits cannot run Shor’s algorithm — only gate-model machines can attack public-key cryptography ￼.
The bottom line: Monitor progress in below-threshold error correction, true fault-tolerant logical qubit counts, and ECDLP challenge ladder completions.
