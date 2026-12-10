---
title: adjunction
draft: false
tags:
  - category-theory
  - glossary
  - explorerexclude
date: 30 November, 2026
---
An **adjunction** $F \dashv G$ between functors $F: \mathcal{C} \to \mathcal{D}$ and $G: \mathcal{D} \to \mathcal{C}$ consists of a natural bijection $\mathcal{D}(F(X), Y) \cong \mathcal{C}(X, G(Y))$, equivalently described via a **universal arrow** from $X$ into $G$.

Adjunctions are the structural generalization behind many "free/forgetful" pairs (e.g. free vector space $\dashv$ forgetful functor), and every [[monad]] arises from an adjunction.

**Related:** [[universal-arrow|universal arrow]], [[functor]], [[natural-transformation|natural transformation]], [[monad]].

**Seen in:** [[class 5]].
