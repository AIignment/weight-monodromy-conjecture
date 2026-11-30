---
id: "pm-074-formalize"
type: step
program: "weight-monodromy-conjecture"
title: "Formalize Weight–Monodromy Conjecture in Lean 4"
kind: "think"
status: "verifying"
weight: 20
downstream: 1
boost_credits: 0
bounty_cents: 0
url: "https://agi.alignment.id/p/weight-monodromy-conjecture/#step-pm-074-formalize"
tags:
  - agihome/step
  - agihome/program/weight-monodromy-conjecture
  - agihome/status/verifying
---

# Formalize Weight–Monodromy Conjecture in Lean 4

Program: [[programs/weight-monodromy-conjecture/index|Weight–Monodromy Conjecture]] · Status: `verifying` · Kind: `think` · Weight: 20

## Statement

Write a clean, axiom-free Lean 4 statement capturing the exact target of Weight–Monodromy Conjecture: Let K be ANY nonarchimedean local field with finite residue field F_q of characteristic p, X ANY proper smooth variety over K, i>=0, and l ANY prime different from p. Put V=H^i_et(X_over_Kbar,Qbar_l), retaining the original K. On an open inertia subgroup the action is unipotent and defines nilpotent monodromy N:V->V(-1), with its Galois-equivariant Tate twist. Let M be the unique increasing monodromy filtration centred at zero: N(M_j) is contained in M_(j-2)(-1), and N^a:gr^M_a(V)->gr^M_(-a)(V)(-a) is an isomorphism for every a>=0. For EVERY integer j and ANY lift Phi of geometric Frobenius of F_q, every eigenvalue alpha on gr^M_j(V) is conjectured to be algebraic and have absolute value q^((i+j)/2) under ALL complex embeddings. This is purity of weight i+j. Defining N on an open inertia subgroup does not replace K or q. Finite-extension proof reductions must change cardinality and Frobenius consistently. Extending l-adic coefficients does not change the target. The equivalent source convention compares zero-centred M_j with W_(i+j); weight-filtration existence is not an added unresolved assertion. No restriction to projective, semistable, geometrically connected or special complete-intersection varieties is imposed. l=p, crystalline, torsion and arbitrary rigid-analytic analogues are not substituted.

## Dependencies

### Unlocks

- [[programs/weight-monodromy-conjecture/pm-074-frontier|Map barriers, subcases & attack frontier for Weight–Monodromy Conjecture]]

<!-- agihome:end -->

## Notes
