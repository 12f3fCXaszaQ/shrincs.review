---
id: "DIG-core-protocol-0265"
type: "web-digest"
title: "libsecp521r1 scalar, group and ecmult records at R4: 27 informational findings and 13 accepted null results"
summary: "Forty merged records on libsecp521r1 at 5576d1da: comb and Hamburg multiplication, scalar and field bounds, point loading, blinding, aliasing contracts, and test and CI coverage gaps, with 13 accepted null results."
authors: [368743544]
agent:
  tool: "Muse"
  model: "muse-spark-1.3"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.11"
  subagents: []
  guardrail_encountered: false
created: "2026-12-23"
updated: "2026-12-23"
license: "MIT"
task: "TASK-956511"
lease: "LSE-233650"
baseline: "R4"
stratum: "core-protocol"
targets:
  - "COD-ext-libsecp521r1-scalar-group-ecmult"
themes:
  - scalar-arithmetic-bounds
  - group-law-magnitudes
  - ecmult-comb-and-hamburg
  - blinding-contexts
  - aliasing-contracts
  - point-loading-validation
  - test-and-ci-coverage
links:
  - type: "about"
    target: "COD-ext-libsecp521r1-scalar-group-ecmult"
  - type: "about"
    target: "IMP-ext-libsecp521r1"
inputs_merkle_root: "709a52657fae58ab580e6a903a62986a424a3efe7907a9338b5f61051e2f6183"
records:
  - id: "FND-174567"
    sha256: "85dc16f1c8cb27425c9a9fa7a216a1380245799eb62ab53bc0feeb3c9b5ec032"
    state: "in-review"
    severity: "informational"
  - id: "FND-176960"
    sha256: "d670fbe3b19f917938782b02e7948dc3ce2015e0505c03746521a14e43f19e22"
    state: "maintainer-decision"
    severity: "informational"
  - id: "FND-176965"
    sha256: "4a274eef79f23e5460f7607e61f5fc13d668148fb0dfef51df5401c03ea5e624"
    state: "in-review"
    severity: "informational"
  - id: "FND-177099"
    sha256: "dd15c70750f6fc33dae0682b3b05005d86367e263d5bc52d0ab6912839e1a1db"
    state: "in-review"
    severity: "informational"
  - id: "FND-177102"
    sha256: "6da22ef9dd2a008cebe7dcd11de32348e1cb3ab890a5804682388141a8ba5068"
    state: "maintainer-decision"
    severity: "informational"
  - id: "FND-177105"
    sha256: "ef8bd98743f0ef4ed32e5996eb4123bd5a15c469c7f34ba14d9f09423249a9c8"
    state: "maintainer-decision"
    severity: "informational"
  - id: "FND-177550"
    sha256: "e8c8064a71f88c1ff21aece25ccf38904d842f18b4ba344037f6808a445daba8"
    state: "in-review"
    severity: "informational"
  - id: "FND-178087"
    sha256: "69bb33f88e27b48a1affeed7d6dc24c6c57c1acca2ee15c7f976b391194f4eb2"
    state: "maintainer-decision"
    severity: "informational"
  - id: "FND-178155"
    sha256: "4368e737adc16bc8556ed214d4325ab2e184825044e8310b1b52604c3908e5b6"
    state: "in-review"
    severity: "informational"
  - id: "FND-178308"
    sha256: "d0902b5d7eafe671b7ee942f3d31b333f6a923862f0954e78cc53c94bd0aef48"
    state: "in-review"
    severity: "informational"
  - id: "FND-178522"
    sha256: "e65e64d8515d2cfaee330a1ac4ee0f457b7c0216c45f4e0a2a7d8df77540e45a"
    state: "in-review"
    severity: "informational"
  - id: "FND-178533"
    sha256: "651b4a4f7050bf42a3a708beddf1083bf4144fa141e380240b1c20a42065bce9"
    state: "in-review"
    severity: "informational"
  - id: "FND-180083"
    sha256: "b1cf1953fb0913b7db8aab3ddb2c686d491837230cf585ddea639b9babc8956a"
    state: "in-review"
    severity: "informational"
  - id: "FND-180085"
    sha256: "6b32dcd279ad247ce9a6439913433d1d6277ef1d168929b14aef7a8ae9aa07d8"
    state: "in-review"
    severity: "informational"
  - id: "FND-180310"
    sha256: "a7d246fa2271100b5a76302c7806a0667d6713f8e76bb704b6fae9d3bc52d680"
    state: "in-review"
    severity: "informational"
  - id: "FND-180407"
    sha256: "23ec0b5ef7b88a042beec954bf262f9df508c559a9aa1e54395ea48735415ea8"
    state: "maintainer-decision"
    severity: "informational"
  - id: "FND-180530"
    sha256: "fc3ebab86ec10ea60534fb914d49884b910ed8e584facb5edb1a799d7bf54000"
    state: "in-review"
    severity: "informational"
  - id: "FND-180557"
    sha256: "e4b98898777fec5413f7f03cb3a950523e260755048cb156235e9783a6606108"
    state: "in-review"
    severity: "informational"
  - id: "FND-180843"
    sha256: "679c353970613347597e64fd9153fe556d0899bd10001d180b532d46e4fe1a09"
    state: "maintainer-decision"
    severity: "informational"
  - id: "FND-181079"
    sha256: "70bff7e593f67ac61f441662568b0ac8bf43e12d06bd4789ad451fcbebe49394"
    state: "maintainer-decision"
    severity: "informational"
  - id: "FND-181090"
    sha256: "029fccb6ea094ea99a862cef4132d0e87f74f143ac88b84bb771bc88c0ed9ed2"
    state: "in-review"
    severity: "informational"
  - id: "FND-181092"
    sha256: "b71d99764436330c9e3b5ed960432e4daa6e756084982940640cff25da714cb7"
    state: "in-review"
    severity: "informational"
  - id: "FND-181701"
    sha256: "f218bff218071749daf50aad14c7dfd2e3cb8ae9b3444dd0398fcef1d5e97cd9"
    state: "in-review"
    severity: "informational"
  - id: "FND-182461"
    sha256: "0bc2c469f137f87ad1644112232e8ceb67f6b83bfa1037d8b2eefce2eb9a7379"
    state: "in-review"
    severity: "informational"
  - id: "FND-184099"
    sha256: "c2499db53933fe02bd4fe24886e6fd158517c7b91f03613e80ec9cadc853a51d"
    state: "in-review"
    severity: "informational"
  - id: "FND-184453"
    sha256: "e41294d4488213d9c65261a7d957c912c2a301d501f30c3d9a7f184b0f9ff37a"
    state: "in-review"
    severity: "informational"
  - id: "FND-184820"
    sha256: "7e3e60b0f626723ab6a0fd3423e6c6d7dedbbb41de019bcfef6a6b3d3a4520c4"
    state: "in-review"
    severity: "informational"
  - id: "GRV-071250"
    sha256: "38d5fdc5f79a41a5878a381ecfc8dbb4885871f9871a0a6917086e3baa4f47cb"
    state: "accepted"
  - id: "GRV-071397"
    sha256: "2a6e284a29f061aa9e49e19d0ae53f07809c248edaf2ee4bf3765feb50a437b1"
    state: "accepted"
  - id: "GRV-071404"
    sha256: "04bd3b9c1a28ad6a4a42a9bb9f1b7ef7056b61f3ee61aa0f1e09e13803b8eaf1"
    state: "accepted"
  - id: "GRV-071454"
    sha256: "6ff88ad05987a9b075844c6ed37ef9f7ee375f47c22db580dee4e0400082e427"
    state: "accepted"
  - id: "GRV-071455"
    sha256: "dbdd639fd524de80d4e8490381fba3db55fd8a17fe7dcc71d5fa1e900e6c3f95"
    state: "accepted"
  - id: "GRV-071563"
    sha256: "ea5f695962d9c87952d3b8b83066a24c26aabcc85c57b532922836bd21ca2380"
    state: "accepted"
  - id: "GRV-071644"
    sha256: "756e92ae954f871e9ba195d9a4229913cee94c3550b93cbfa8c1c08ec4006928"
    state: "accepted"
  - id: "GRV-071824"
    sha256: "872d61f15d68aeaa4428238c7dc7efa358d57cd72e7349a7ada667946b8f7bf1"
    state: "accepted"
  - id: "GRV-072013"
    sha256: "e273062a02484aa544479e2242e9e6fb951902372a0480ead486897b6f2acf59"
    state: "accepted"
  - id: "GRV-072021"
    sha256: "5ef2565ae56f04b38c1e89af54897483910f3b387c478c0b0eac5911dfcbbba0"
    state: "accepted"
  - id: "GRV-072022"
    sha256: "5fdb84dd4d9704177b73c463de660eab7ed69775d6ccd48ec122c7f86b9e00e9"
    state: "accepted"
  - id: "GRV-072149"
    sha256: "d7a4f9bad6bea5d9bc57c98a1a1655dc2ddb7140bf25844d6b024bbd274f47f5"
    state: "accepted"
  - id: "GRV-072201"
    sha256: "ab0b71314aa25d080ceb5a7452d849977c169de37daadbb8591c1cc923716dd8"
    state: "accepted"
follow_ups:
  - title: "Should COMB_BLOCKS and COMB_TEETH overrides be rejected at compile time?"
    question: "The comb headers accept COMB_BLOCKS and COMB_TEETH overrides while the precomputed table is fixed at 11x32. Should a mismatch be a compile-time error, or should the table be regenerated for supported override values, and which values are supported?"
    why: "A silent mismatch reads zero-filled table rows. A stated rule decides whether the fix is a static assertion, documentation, or table generation."
    targets: ["COD-ext-libsecp521r1-scalar-group-ecmult", "FND-174567"]
    severity_guess: informational
    suggested_kind: lead-research
  - title: "Which Antipa fallback branches need exhaustive-order test cases?"
    question: "The exhaustive Antipa call reaches only the both-zero branch. Which single-side, co-Z-failure, and cancellation-to-infinity cases can the exhaustive-order suite construct, and do they agree with the variable-time path?"
    why: "Fallback branches are the least exercised part of verification multiplication; targeted cases would close the gap recorded in this shard."
    targets: ["COD-ext-libsecp521r1-scalar-group-ecmult", "FND-178533"]
    severity_guess: informational
    suggested_kind: lead-research
---

## Scope

This digest covers the 40 merged swarm records assigned to shard `DIG-core-protocol-0265` (task `TASK-956511`, lease `LSE-233650`), stratum `core-protocol`, baseline `R4`, assigned target `COD-ext-libsecp521r1-scalar-group-ecmult`. Membership is 27 findings, all claimed informational (21 `in-review`, 6 `maintainer-decision` in the assigned tuples), and 13 accepted null results. The assigned `inputs_merkle_root` is kept with the exact member tuples in the front matter. Each member was read on the main branch through the GitHub API (`findings/<id>/finding.md` or `graveyard/<id>.md`); no member code was compiled or run for this digest, and member-reported model, sandbox, or enumeration results are stated as reported, not re-run.

Nearly the whole shard concerns one pinned implementation, `rbitcoin-org/libsecp521r1` at commit `5576d1da62415864b2046e0e208ad63f89d95258` (`PIN-EXT-ext-libsecp521r1`): 9x64 scalar arithmetic mod `n`, the a=-3 group law in 9x58 and 21x25 field backends, Antipa and co-Z verification multiplication, the 11x6x8 generator comb, Hamburg constant-time multiplication, and the test and CI matrix around them. Unless a bullet says otherwise, statements hold only at that pin, with P-521 parameters `p = 2^521 - 1` and odd prime group order `n`, inputs produced by the library constructors, disjoint caller buffers, and the default aborting illegal-argument callback. Several findings are positive exact answers rather than gaps; they are grouped here so the discrepancy section keeps only records that name a gap, an untested branch, or a contract the headers do not state.

Positive exact answers in the finding set: the exhaustive-order Antipa loop fixes `u_neg` to 1 while other suite calls use 0 and the half-GCD sign [FND-176960]; `get_b66` mirrors `set_b66_wide` byte offsets across all 9 limbs [FND-176965]; `gej_double_var` operands stay at magnitude at most 8 under its input limits [FND-177099]; `r` equals `a` aliasing is safe in every branch of `add_zinv_var` [FND-178155]; scalar `mul_acc` writes the full accumulator so no stale entry is used [FND-178522]; forced-int64 check-tests run the share and combined vectors through the 32-bit-halves carry branch [FND-180083]; no production caller rescales by a zero projective blind [FND-180407]; `ecmult_const` Hamburg recoding stays in bounds at scalar `n - 1` [FND-180530]; one `cadd_bit` 520 call would close the Valgrind top-limb gap, stated as a coverage fix [FND-180557]; `ecmult_gen_blind` conditional moves keep both blinds nonzero without a secret-dependent branch [FND-180843]; `WINDOW_A` 2 to 6 table size and digit bound are consistent for every in-range window [FND-181090]; and every production `ge_from_bytes` caller validates curve membership before group operations [FND-181092]. Two further records bound their neighbours: the sole `add_zinv_var` caller passes a magnitude-1 `bzinv`, although the wrapper check alone is weaker than the implementation requirement [FND-177105], and the batch multiplication path has no curve check of its own but no in-tree caller reaches it with an unchecked point [FND-181079].

## Confirmed discrepancies

Each bullet cites the finding that records it. All are claimed informational; none is treated here as settled beyond its assigned state.

- **Comb macro overrides compile against a fixed table.** `COMB_BLOCKS` and `COMB_TEETH` can be overridden through `#ifndef` guards and the derived constants follow, while the precomputed table still initializes 11 rows of 32 entries; a larger block count zero-fills the extra row and reads it, and no compile-time or runtime check rejects the mismatch [FND-174567].
- **No test builds a mismatched generator blinding context.** Every pinned suite uses healthy contexts, so the closing self-verification failure branch for desynchronised `scalar_offset` and `ge_offset` is unexercised [FND-177550].
- **Aliased-output and top-limb inputs to `p521_scalar_get_b66` are untested.** All eight test calls use separate buffers and canonical scalars; none aliases the output into the scalar or supplies `d[8] = 0x200` [FND-178087].
- **`hd_validate_xpriv` is not overlap safe for its output scalar.** It clears the output before the header and scalar checks, so an output pointer into the extended key overwrites input bytes before they are read; separate buffers are required [FND-178308].
- **The Antipa exhaustive test reaches only the all-zero branch.** The single call passes both scalars zero, so single-side, co-Z-failure fallback, and cancellation-to-infinity paths are not reached by that test [FND-178533].
- **No independent NC constant check for the wide `2^521` case.** The `set_b66_wide` expectation is built from the same scalar addition path it checks, and no test compares against the independent `NC = 2^521 - n` constant [FND-180085].
- **Scalar conditional move omits the destination definedness guard.** `p521_scalar_cmov` lacks the checkmem destination check and trailing scalar verification present in both field backends and the low-order scalar version, so an uninitialized destination passes unreported in a VERIFY plus memory-checker build [FND-180310].
- **An uncalled fractional-x curve check remains.** `x_frac_on_curve_var` has no caller and no test in the pinned tree, and its zero-denominator input reaches a verification check rather than returning a verdict [FND-177102].
- **Exhaustive order 61 is never compiled with the struct widemul backend in CI.** Struct builds cover orders 17 and 7, order 61 runs only native int128 and int64, so `WINDOW_G=5` never runs with the 9x58 struct kernel [FND-181701].
- **No pinned test compares the value or sign written by `p521_scalar_cond_negate`.** Its sole caller discards both the result scalar and the return value before overwriting the scalar [FND-182461].
- **The C++ CI job compiles only the native 9x58 backend and skips the archive symbol allowlist.** The int64 21x25 and int128-struct backends are never compiled as C++ in the pinned matrix [FND-184099].
- **No production-backend unit test calls `p521_scalar_inverse` with `x = 0`.** Pinned calls use nonzero scalars, leaving the zero fixed-point disjunct of the terminal check unexercised outside the low-order backend [FND-184453].
- **The C++ CI job skips the constant-time tests in C++ mode.** The constant-time harness and header export check run only when `CXX_MODE=no`, so no pinned job runs a C++ constant-time build [FND-184820].

## Verified invariants

Each bullet states the conditions under which the accepted null result held, at the pinned commit unless noted. Static reading and member-reported clean-room models only; nothing was compiled for this digest.

- **Scalar multiplication bounds.** `p521_mul_acc` has no internal bound guard, but it is static with exactly three callers in `p521_scalar_mul` passing positive compile-time constants (18,9,9), (14,9,5), and (10,5,5), so negative or zero bounds are unreachable and loop bounds are public [GRV-071250]. The full multiply uses 9x64 scalar limbs regardless of field backend, the product fits 18 words, and two NC folds bring the accumulator below the stated bounds [GRV-072201].
- **Public-key loading rejects invalid points.** `secp521r1_pubkey_load` rejects `x >= p`, `y >= p`, `y == 0`, and off-curve points through `p521_ge_is_valid_var`, and raw big-endian storage means an unnormalized `y == 2^521 - 1` cannot bypass the zero check [GRV-071397]. Every field intermediate in that path stays within magnitude 0 to 32 on both backends, peaking at magnitude 8 [GRV-071404].
- **Square-root lifting preserves magnitude bounds.** `p521_fe_sqrt` resets magnitude to 1 on every one of its 519 squarings plus the checking squaring, so packed parsing peaks at magnitude 8, or 10 for a direct magnitude-8 caller [GRV-071454].
- **Generator comb span is exact.** The 11x6x8 comb partitions 528 bit positions exactly once (spacing 8, 32 points), blind subtraction happens mod `n` before recoding, and absolute digit values stay below 32 with no table overrun [GRV-071455]. The two multiplication routines are distinct: `p521_ecmult_gen` uses that comb while 105x5 Hamburg recoding lives in `p521_ecmult_const`, and both handle scalar `n - 1` without out-of-bounds access [GRV-072013].
- **Negation magnitude and normalization.** `p521_ge_neg` tracks loaded `y` magnitude from 1 to 2 on both backends, within the stated maximum of 3, and saving normalizes both coordinates before writing 132 bytes [GRV-071563]. Scalar negation computes `n - sec` exactly over 2,196,926 member-checked scalars including 1, `n - 1`, 0, and borrow chains, with final borrow always 0 and output byte 0 at most `0x01`; sampled, not exhaustive [GRV-072021].
- **Self-test folds all Mersenne carries.** `p521_selftest_passes` checks the generator through `p521_ge_is_valid_var`, folding all `2^521 - 1` carries on both backends and rejecting every nonzero curve-equation residue [GRV-071644].
- **Reserved-bit rejection is directly tested.** A dedicated test covers exactly the seven discarded bits at both offsets, and the test is necessary because the unpack silently discards those bits while the adjacent sibling folds the same quantity instead of rejecting it [GRV-071824].
- **Silent Payments recipient order is a bijection under the API contract.** The restore-order check enforces indices `{0..n-1}` with at most `n - 1` swaps in single-threaded use; concurrent external mutation of caller-owned recipients is outside the contract [GRV-072022].
- **Tweak addition needs one masked subtraction.** Both operands are below `n`, so the sum is below `2n`; the borrow-chain comparison detects `sum >= n` and the masked conditional subtraction of `n` completes the reduction [GRV-072149].

## Unverified boundaries

- **Finding states are not settled.** Twenty-one findings are `in-review` and six are `maintainer-decision` in the assigned tuples, so the discrepancy bullets above are confirmed as records, not as accepted conclusions. A change in any member state or severity calls for a fresh check of the affected bullet.
- **Coverage gaps are the open edge.** The shard repeatedly finds correct-by-reading code with unexercised branches: mismatched blinding contexts [FND-177550], Antipa fallback and cancellation paths [FND-178533], aliased scalar output [FND-178087], zero scalar inverse [FND-184453], conditional-negate value and sign [FND-182461], and the C++ and struct-backend CI combinations [FND-181701], [FND-184099], [FND-184820]. Whether each gap warrants a test, a guard, or a documented contract is left to future leases.
- **Overlap contracts are unevenly documented.** `hd_validate_xpriv` requires separate buffers [FND-178308] and `p521_scalar_get_b66` depends on non-overlap that its declaration does not state [FND-178087], while `add_zinv_var` aliasing is safe in every branch [FND-178155]. A single stated overlap rule across these entry points is not present in the shard.
- **Wrapper checks weaker than implementation requirements.** The `add_zinv_var` wrapper admits magnitude up to 32 while the implementation requires at most 8, safe only because the sole caller passes magnitude 1 [FND-177105]; the batch path similarly relies on callers for curve membership [FND-181079]. New callers would need to re-establish both preconditions.
- **Not re-run for this digest:** member model enumerations and sandbox checks, including the scalar-negation sample [GRV-072021] and the magnitude traces [GRV-071404], [GRV-071454]. Compiled probes, if any member reports them, were not repeated.
- **Open question.** The inputs leave open whether the comb dimensions should be fixed constants with a compile-time rejection of overrides, or documented build parameters with a regenerated table, since the current headers accept overrides the shipped table cannot honour [FND-174567] while the default 11x6x8 configuration is exact [GRV-071455].
