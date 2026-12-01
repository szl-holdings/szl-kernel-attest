# LEADERS-STUDY: szl-kernel-attest (tranche 7c, 2026-12-01)

Status: PROPOSE-ONLY research card. Study proposal only: not an approved plan, not an implementation; nothing here authorizes any change to this repository. Merge or close is an owner decision. Scope: public-surface study (GitHub + published standards). Detection rule: every technique carries a source + an applicability test; unverifiable claims are marked unverified and not adopted.

## Repository under study (measured 2026-12-01)

szl-kernel-attest: fail-closed ring-0 workload attestation for the SZL estate: observes a workload from beneath it (kernel scheduler events via bpftrace tracepoint:sched:sched_switch) so a workload cannot lie about what ran. Doctrine: kernel claims appear in a receipt ONLY when bpftrace actually observes them. Fresh docs listing 2026-12-01: no study of any name; zero open PRs at qualification.

## Domain leaders (attestation-under / benchmark honesty / provenance)

L1. FlashAttention-4 benchmark-receipt discipline. Source: https://arxiv.org/abs/2603.05451 . Absorb candidate: signed benchmark receipts (device/clocks/dtype/shape/tolerances) for any measured kernel lane. Test: never receipt-attest speed as correctness; observation receipts only on actual observation.
L2. ThunderKittens 2.0 portability reference. Source: https://hazyresearch.stanford.edu/blog/2026-02-19-tk-2 . Absorb candidate: one kernel, two backends, identical tolerances, one signed receipt per backend. Test: tolerance mismatch fails the receipt.
L3. SLSA build levels (vocabulary, not certification). Source: https://slsa.dev/ . Absorb candidate: workload provenance labeled with SLSA vocabulary where MEASURED controls exist. Test: level claims without control receipts are UNAVAILABLE.
L4. DeepGEMM baseline. Source: https://github.com/deepseek-ai/DeepGEMM . Absorb candidate: clean BLAS baseline for estate kernel comparisons. Test: baseline MEASURED-only.

## UNAPPROVED absorb candidates (none approved by this card)

A1. Negative vectors for observation classes: absent bpftrace, partial schedule window, spoofed workload identity. A2. Observation-window completeness note (receipt must disclose unobserved windows). A3. Receipt-when-observed doctrine crosswalk with SLSA vocabulary. A4. Kernel-lane benchmark receipt checklist.

## Honest gaps

No adversarial audit exists. Admin resistance UNVERIFIED. bpftrace availability across estate machines UNMEASURED at study time. Benchmarks: none. Energy/carbon: UNAVAILABLE (not measured). This study is UNSIGNED, not an authorization artifact, not Khipu, not a merge approval. Same-day observations can drift; re-verify before any use.

## Doctrine preserves

Fail-closed stays the default: no observation, no receipt claim. A workload cannot self-attest. MEASURED-only claims. Research pilot only; no obligation, no deadline.
