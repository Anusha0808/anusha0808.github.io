---
title: monad
draft: false
tags:
  - category-theory
  - glossary
  - explorerexclude
date: 30 November, 2026
---
A **monad** on $\mathcal{C}$ is an endofunctor $T: \mathcal{C} \to \mathcal{C}$ together with natural transformations $\eta: id \Rightarrow T$ (unit) and $\mu: T^2 \Rightarrow T$ (multiplication) satisfying associativity and unit laws. Every [[adjunction]] $F \dashv G$ induces a monad $T = G \circ F$, and the **Kleisli category** of a monad recovers a category of "effectful" morphisms $X \to T(Y)$.

**Related:** [[adjunction]], [[functor]], [[natural-transformation|natural transformation]], [[cartesian-closed|cartesian closed]].

**Seen in:** [[class 7]].
