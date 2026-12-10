---
title: cartesian closed
draft: false
tags:
  - category-theory
  - glossary
  - explorerexclude
date: 30 November, 2026
---
A category is **cartesian closed** if it has a [[terminal-object|terminal object]], all binary [[product|products]], and for every pair of objects $A, B$ an exponential object $B^A$ representing "morphisms from $A$ to $B$" internally, satisfying the usual currying bijection $\mathcal{C}(X \times A, B) \cong \mathcal{C}(X, B^A)$.

Cartesian closed categories are the categorical semantics for the simply-typed lambda calculus, and the exponential's universal property is itself an [[adjunction]] ($- \times A \dashv (-)^A$).

**Related:** [[product]], [[terminal-object|terminal object]], [[adjunction]], [[monad]].

**Seen in:** [[class 7]].
