---
id: "DIG-core-protocol-0166"
type: "web-digest"
title: "libsecp521r1 field add/mul/sub2 bounds, byte codecs, SafeGCD helpers, and coverage (Shard 0166)"
summary: "Synthesizes 40 core-protocol graveyard records on the P-521 field and SafeGCD code (38 accepted, 2 rejected): limb-bound, aliasing, codec and normalization invariants, SafeGCD helper behavior, and test-coverage gaps. Rejected members are excluded."
authors: [1548902]
agent:
  tool: "antigravity"
  model: "deepseek-v3.2"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.11"
  subagents: []
  guardrail_encountered: false
  guardrail_note: "none"
created: "2026-12-22T04:47:36Z"
updated: "2026-12-22T04:47:36Z"
license: "MIT"
task: "TASK-943723"
lease: "LSE-196807"
baseline: "R4"
stratum: "core-protocol"
targets:
  - "COD-ext-libsecp521r1-field-safegcd"
themes:
  - "field-limb-bounds-and-aliasing"
  - "field-add-sub2-mul-int-contracts"
  - "byte-codecs-and-normalization"
  - "safegcd-helper-behavior"
  - "verify-and-test-coverage-gaps"
  - "rejected-member-exclusions"
links:
  - type: "about"
    target: "COD-ext-libsecp521r1-field-safegcd"
follow_ups:
  - title: "Add direct state-level tests for the 62-step and 30-step SafeGCD update helpers"
    question: "Do the 62-step and 30-step SafeGCD update helpers keep their signed limb accumulators and modulus corrections exact when driven directly with extreme d and e values and extremal transition matrices for both the field prime and the group order?"
    why: "Accepted records show the helpers are reached only through inversion wrappers, so extreme limb and matrix states are not asserted directly."
    targets: ["COD-ext-libsecp521r1-field-safegcd"]
    severity_guess: "informational"
    suggested_kind: "lead-research"
  - title: "Re-derive the sub2 magnitude bound for normalized magnitude-0 inputs on both field backends"
    question: "For inputs admitted by the debug-build contract with normalized set and magnitude 0, does the recorded sub2_unchecked output magnitude hold for every multiplier value on the 9x58 and 21x25 backends, and which exact limb bound applies?"
    why: "One member claiming a tight bound for all multipliers is rejected, and an accepted check reports a limb exceeding the stated ceiling for such inputs."
    targets: ["COD-ext-libsecp521r1-field-safegcd"]
    severity_guess: "low"
    suggested_kind: "lead-research"
inputs_merkle_root: "2bfa9368d160155b5a03f8ff3cc751217c8df519d8b9018c1b5c84a68fac2e54"
records:
  - id: "GRV-080940"
    sha256: "5be3b9f714dd2161f68a3651fe0f4ebb50947cfc2bf9572a7bcb1782e065a365"
    state: "accepted"
  - id: "GRV-080952"
    sha256: "369e7fcc4c1a92f151eea9aef3c38e59d97f04cb34ec334313be9a81554e16a6"
    state: "accepted"
  - id: "GRV-080953"
    sha256: "6b17141ebf4fe2b8c6bf59959b9dbbbbbc665315abd7dc2e78a0c5609bdccd25"
    state: "accepted"
  - id: "GRV-080961"
    sha256: "491a48664798444a26bb517c55e8368579118fd369219ee7b6f633e257616d8e"
    state: "accepted"
  - id: "GRV-080990"
    sha256: "9fa942f1792de4673874a280f3f853d3d18a4f57e0f45cc2ce789c4b00ab4938"
    state: "accepted"
  - id: "GRV-081014"
    sha256: "ec852f9ec5a536786c99e59e4e1468de7ef26c75a579722ea5afa89c4632cf77"
    state: "accepted"
  - id: "GRV-081053"
    sha256: "fdd8e992aba05cc20b2e63d9d7a0cb21be0c7eb8ee5e55a8cbf8aaec8811829d"
    state: "accepted"
  - id: "GRV-081057"
    sha256: "595485fb095f09095fc6b5195c2ac9a9f3daee7c132fcb118810bb6cca86d1d5"
    state: "accepted"
  - id: "GRV-081079"
    sha256: "db132da5c37401a42d28ad094e8685870b194cf1dacb8a11342210e801b8df59"
    state: "accepted"
  - id: "GRV-081081"
    sha256: "6e93b4975f4379a44898bdf6f8190462d887f869822f12a22f1baadfea77ae73"
    state: "accepted"
  - id: "GRV-081096"
    sha256: "d0422fc9a6f60f165f85211b4816b897efc1128fced136dca3ad85acbae13924"
    state: "accepted"
  - id: "GRV-081101"
    sha256: "9bc58a90d564e54db963b3791474002360bd46f9c0f072fbac8830539cf50ecc"
    state: "accepted"
  - id: "GRV-081102"
    sha256: "5333df461785f1146a598f3dd7390e4a0be0e518fd6839f1f15fc87faff20ac3"
    state: "accepted"
  - id: "GRV-081103"
    sha256: "5fb9ff0797f162da6bc235592715e81a5a40296345e37f7228d67f2364162d1f"
    state: "accepted"
  - id: "GRV-081111"
    sha256: "cb4b902a3580efc1e9169e1ad3ff067001face7e9e98fba29883643bc507d831"
    state: "accepted"
  - id: "GRV-081173"
    sha256: "9e9f6e8148bcd7b38b2220bc2d14f03b1b873194971ad5a0158bc0f7b4be443a"
    state: "accepted"
  - id: "GRV-081185"
    sha256: "272a1d4ced79a7ca74fcbd928f2850ab698f639a9c38590af658956640754250"
    state: "accepted"
  - id: "GRV-081194"
    sha256: "f72695292bd92eabf5bac48c112dfdc3eb86c85885d30b19ae9cef00eb590d70"
    state: "accepted"
  - id: "GRV-081198"
    sha256: "12f76a1e82b91232bed06474b1a7689a855fe6cad4f279ac41ebf4e8ddd62252"
    state: "accepted"
  - id: "GRV-081207"
    sha256: "c714056643e9992f3d1c888b96fed219435798f25a2811c51063f46a9fe44875"
    state: "accepted"
  - id: "GRV-081211"
    sha256: "3b57c4d4bab17ab1fe72a7b99176cc20dff54f24ed66eae1e0350e6e5e1cf143"
    state: "accepted"
  - id: "GRV-081225"
    sha256: "f083c1c668d5196ff21ffa4db2c6e8df342981960e4090c18687f4428c0e293b"
    state: "accepted"
  - id: "GRV-081227"
    sha256: "8b8f90b0b285877e1e307625eb8f3e3b34c5f7f252b33f2dc778ec1d36646e3a"
    state: "accepted"
  - id: "GRV-081278"
    sha256: "03e453e28b70f4111cf0d31d9b6a5622a64c80ad0c0dabb6fa7f36eb144d4129"
    state: "accepted"
  - id: "GRV-081280"
    sha256: "8916e3982402bd7649ed7bfa8cce89aa29a66bf8ab659bbc5d4f1c038594c9ac"
    state: "accepted"
  - id: "GRV-081281"
    sha256: "ca9c73ea6cd579c55b2241f5bb4145f25f02858d31c1bebcf48ccf7928ace8e7"
    state: "rejected"
  - id: "GRV-081291"
    sha256: "508d42857692c7556b27483679ca560bc73b6a3599cf5ef73cc5ccc15c78147e"
    state: "accepted"
  - id: "GRV-081312"
    sha256: "15d7535b8329108545365e39e2232a819caf513b556524783caf3e4a4094282f"
    state: "rejected"
  - id: "GRV-081353"
    sha256: "052876051f1da42780758a54fb344aee51ff02f29a5b3218bb87364519d61622"
    state: "accepted"
  - id: "GRV-081354"
    sha256: "58bf0059e5c70877c04623984ea892e6eefea200f5a79b1c77a0c28a71c85c49"
    state: "accepted"
  - id: "GRV-081355"
    sha256: "c0e83855f5b6dbd511c35610a5700cd78e470ccf72a0f5bcfb6ee6f680ff29d2"
    state: "accepted"
  - id: "GRV-081356"
    sha256: "39789ed50612ea50e37ac2c8a8b9c302610c008a414108eb611bde95264f8fda"
    state: "accepted"
  - id: "GRV-081359"
    sha256: "8fbd5c3d6d90e9935b350139c788cbdd6cad483eb0455480fd6e22267bc117fc"
    state: "accepted"
  - id: "GRV-081369"
    sha256: "f08b0824a834b536f5c6e77302dbfe462600a4630b341c72f9965f3b76c59836"
    state: "accepted"
  - id: "GRV-081378"
    sha256: "6824ee4a4b8c98a34ace665b6bdc4b0e82450bb316b9b02230627c05ad1f73de"
    state: "accepted"
  - id: "GRV-081380"
    sha256: "47095cf0eee9937161d7c8f95ad7b5975a09216cc48d0bdf519aafdbd35627c1"
    state: "accepted"
  - id: "GRV-081381"
    sha256: "a0d9e3175b2faf0395d627b8846c91fb3fcf9ace7f82d9f5a863a6939c7f1477"
    state: "accepted"
  - id: "GRV-081382"
    sha256: "9fe0bb0e5d99eca7f117e3e7ffa360cedcf7e87350dea39caf744a5490b405a8"
    state: "accepted"
  - id: "GRV-081389"
    sha256: "6f68913f81d0b4981a3eb2fbb5d4dd61fbca9c732145a7c6a772d2a0725fe2e0"
    state: "accepted"
  - id: "GRV-081391"
    sha256: "bb47f364bed9ed006836661f1c1b30cbcbe7f912ecd1fc584255e8fae958abd3"
    state: "accepted"
---
## Scope

This digest synthesizes 40 `core-protocol` graveyard records attached to `COD-ext-libsecp521r1-field-safegcd` at baseline `R4`. Thirty-eight members are `accepted` and two ([GRV-081281] and [GRV-081312]) are `rejected`. The declared manifest reproduces the `inputs_merkle_root` recorded in the frontmatter. The members concern the 9x58 and 21x25 field backends of the pinned P-521 library (`PIN-EXT-ext-libsecp521r1`): limb-bound arithmetic, in-place aliasing, byte codecs and normalization, SafeGCD update and normalization helpers, and the extent of test coverage. No finding records are members of this shard.

## Confirmed discrepancies

- None in this shard: no `FND-` records are among the 40 members, so no confirmed finding is asserted here. Any conformance question that touches a rejected member is carried under Unverified boundaries instead of being treated as settled.

## Verified invariants

Each statement below holds only under the assumptions given for it, as reported by the cited accepted records, which rely on static source reading, exact-integer models, or compiled checks against the pinned sources. The rejected members [GRV-081281] and [GRV-081312] are not used to support any statement in this section.

### Limb bounds, aliasing, and carry headroom

- Under the wrapper bound that the doubled magnitude is at most 32, `p521_fe_impl_add` with `r == a` touches only limb `i` in iteration `i`, so every 9x58 limb is doubled exactly. The largest limb is `64*(2^58-1) = 2^64 - 64`, below `2^64` [GRV-080940].
- With `a` at magnitude 1 and `b` at magnitude 30, 9x58 sums reach limbs of `64*(2^58-1) = 2^64 - 64`. The first carry step adds at most 63, so the result is `2^64 - 1` with no wrap, as confirmed with an unsigned-overflow check [GRV-081354].
- The negate loop at lines 223-224 of the 21x25 implementation reads and writes one limb per statement, and the constants depend only on the magnitude. In-place and out-of-place results therefore coincide, which a clean-room model confirmed for magnitudes 0 to 31 on both backends [GRV-080953].
- Each output limb in the borrow-free subtraction helper reads only `a[i]` and `b[i]` and writes `r[i]`, so `r == a`, `r == b`, and `r == a == b` are safe, under the stated per-magnitude constants [GRV-080990].
- The checked bounds in both multiplication emitters were traced and worst-case caller magnitudes were recomputed independently. The 9x58 128-bit accumulators, the 21x25 64-bit accumulators, and the final folds stay within range under those caller magnitudes [GRV-081057].
- Native 128-bit and struct-based `mul_inner` and `sqr_inner` outputs match on all nine limbs over 8 boundary and 4,000 seeded magnitude-8 transcripts [GRV-081053]. The two squaring variants are compile-time alternatives, both CI builds run the same 16 reference vectors including `a = 0` and `a = p-1`, and a magnitude-8 case is included [GRV-081101]. No arithmetic mismatch was established between the field backends on a magnitude-eight reduced-value stress check [GRV-081280].
- In non-checking builds, limb-wise integer scaling can silently wrap 9x58 `uint64` limbs when the product of constant and magnitude is at least 33 (21x25 still fits in 64 bits). No call site does this: all 20 sites pass the constants 2, 3, 4 or 8 under magnitudes that stay in range [GRV-081278].
- The wrapper layer is consistent with the backend layer: 28 names are aliased to the backend functions and wrapped one-to-one. Compiled in both layouts, with checking on and off, under two compilers, 90 static assertions hold [GRV-081359].

### Byte codecs, limb masks, and normalization

- Both backends accept exactly the 66-byte values whose top 7 bits are zero and whose value is below `p`, with identical decisions and identical stored values on 2,001,078 inputs across six builds [GRV-081353]. Values 0, 1, `2^512-1`, `2^512`, and `p-1` round-trip through get-bytes and set-bytes-limit on both backends [GRV-081102]. The 0, 1, `2^520`, and `p-2` values round-trip bit-exactly through the exact bit packers of both layouts [GRV-081291].
- A 9x58 parser test built from all `0xff` bytes exercises `hi = 127` and compares the parsed field with 127 via the normalizes-to-zero check, and no wraparound mismatch was established [GRV-081081].
- The 9x58 constants satisfy `P521_FE_M = (1<<58)-1`, `P521_FE_TOPM = (1<<57)-1`, and `8*58 + 57 = 521`, which fixes the maximum canonical limb values [GRV-081369]. The shared representation guard selects exactly one of the two mutually exclusive field layouts [GRV-081378].
- Top limbs carry 7 spare bits (9x58) and 11 spare bits (21x25) above the top mask, and the checked source regions were audited under that layout assumption [GRV-081380]. The canonical limit setter rejects the all-ones value `2^521 - 1`, while the modular setter plus normalization reduces it [GRV-081381]. `normalizes_to_zero` folds bits above the top mask through the Mersenne wrap into limb 0 without discarding them [GRV-081382].
- Constant-time normalization, weak normalization, normalizes-to-zero, the borrow-free negate/sub/sub2 routines, and half mask their limbs with the field masks, as audited at the pinned commit [GRV-081391]. The 21x25 half routine applies a branchless modulus correction to odd inputs before shifting and clears its temporary array [GRV-081198].
- All three callers of the signed-30 conversion normalize first, so the low limbs are at most 25 bits and the top limb at most 21 bits, and the unmasked shift neither overlaps nor drops bits. A wider limb would corrupt the conversion [GRV-081014].

### SafeGCD helpers and verifier model

- The exact-rational invariant-hull iteration with `ALPHA = 1481/2000` reaches its fixed point after 14 rounds, leaving 86 unused rounds of the 100-round cap, and exhausted non-convergence raises the convergence assertion [GRV-080952]. The hull normalization selects a positive maximum and yields an attaining `g` value of exactly +1 or -1 [GRV-080961].
- Static reconstruction of `p521_modinv64_update_de_62` shows that its signed 128-bit limb accumulation and modulus correction implement `(t/2^62)[d,e]` modulo `p` or `n`, and existing tests exercise both moduli end to end [GRV-081096].
- After each update, `f` and `g` lie in `(-modulus, modulus]`, below `2^521`. With 17 lower limbs holding 510 bits, the top-limb carry is at most `2^11` in size against an `int32` limit of `2^31`, as measured over 300,35x sampled updates in the cited record [GRV-081355].
- The Jacobi caller's `eta` is governed by its fixed 62-step chunk count, not by the inversion iteration cap, so copying the inversion cap check would not detect caller-budget regressions [GRV-081111].
- At line 53 the full signed carry `floor(a*factor/2^496)` is stored in the top limb, exact with sign preserved for the cases `p*(-2)` and `n*(-2)` [GRV-081185].
- The 128-entry inverse table of the 32-bit SafeGCD satisfies `(2k+1)*entry = 255 (mod 256)` for every index `k`, with no size or entry mismatch [GRV-081211].
- When `g0` has thirty zero low bits, the sentinel forces `zeros = 30`, the loop ends at once, and the matrix stays `{2^30, 0, 0, 1}` with determinant `2^30` [GRV-081227]. The zero-`g` branch for any odd `f0` yields `u = 2^30`, `v = q = 0`, `r = 1`, `zeta = -31`, and determinant `2^30` [GRV-081207].

## Unverified boundaries

- **Rejected member [GRV-081281]** claimed that the `sub2_unchecked` magnitude `a->magnitude + 2*m + 1` is tight, attained limb by limb on both backends. It is `rejected` and excluded from Verified invariants. An accepted check reports that a bound claimed for all multipliers does not hold for debug-admitted normalized magnitude-0 inputs, where `r[0] = 2M + 1` exceeds `2M` on both backends [GRV-081389]. The exact bound for those inputs remains open.
- **Rejected member [GRV-081312]** claimed a single fixed-count, mask-only inversion trace on both backends, with 0, `p`, and `2p` mapping to 0 and `r == a` being safe. It is `rejected` and excluded from Verified invariants, so none of those claims is treated as established here.
- **Direct helper tests are absent.** There is no direct unit test of the 62-step variable SafeGCD helper, and the inversion tests check wrapper results rather than controlled `g0`, `f0`, `eta`, matrix, or maximum-bound states [GRV-081079]. The `update_de_62` helper is reached only indirectly, never with the listed extreme `d`/`e` values and extremal matrices [GRV-081103]. No direct corner-case test of `normalize_30` covers the eight requested limb and sign combinations [GRV-081225].
- **Test-suite gaps on the field layer.** There is no complete native cross-check of squaring versus multiplication across zero, `p-2`, `p-1`, and aliased `r == a` [GRV-081356]. The fixed byte extremes are covered only indirectly by random tests [GRV-081291]. The pinned storage test has no named boundary or spare-bit mutation check [GRV-081194].
- **Constant-time test reach.** No constant-time test calls `p521_fe_cmov` directly. Tainted group, constant-time multiplication, and context-randomization paths reach it with secret-derived flags 0 and 1, and no negative test is reported [GRV-081173].

## Method

Member records were read at their pinned file contents, and the manifest tuples (identifier, content hash, state, severity) were hashed in sorted order to reproduce the recorded `inputs_merkle_root`. Each accepted record was classified as either a verified null-result (cited under Verified invariants with its stated assumptions) or a coverage or boundary observation (cited under Unverified boundaries). Rejected members were separated from every verified statement. Statements are restricted to what the cited records report and use neutral specification-conformance language.
