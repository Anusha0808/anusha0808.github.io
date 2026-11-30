---
title: natural transformation
draft: false
tags:
  - category-theory
  - glossary
  - explorerexclude
date: 30 November, 2026
---
A **natural transformation** $\eta: F \Rightarrow G$ between two [[functor|functors]] $F, G: \mathcal{C} \to \mathcal{D}$ assigns to every object $X$ a morphism $\eta_X : F(X) \to G(X)$, such that for every $f: X \to Y$ the naturality square commutes: $G(f) \circ \eta_X = \eta_Y \circ F(f)$.

Natural transformations are the "morphisms between functors," making functor categories into categories in their own right — the setting in which [[adjunction|adjunctions]] and [[monad|monads]] are defined.

**Related:** [[functor]], [[adjunction]], [[monad]], [[morphism]].

**Seen in:** [[class 4]].
