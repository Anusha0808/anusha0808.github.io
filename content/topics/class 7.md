---
title: class 7
draft: false
tags:
  - explorerexclude
date: 19 October, 2026
excludeFromIndex: "true"
---
# Things defined
- cartesian closed

## Cartesian closed

> [!NOTE] Definition
> A Category C is cartesian closed if it has finite products and the functor $( - \times B) : C \to C$ is a left adjoint for every $B \in OB(C)$

**Remark.** This gives a *family* of adjunctions, indexed by objects $B\in\mathcal{C}$.

*Notation:* we write $[B\to-]:\mathcal{C}\to\mathcal{C}$ for the right adjoint of $(-\times B)$, and $\operatorname{ev}_{B,C} : [B\to C]\times B \to C$ for the evaluation map.

**Proposition.** In a cartesian closed category, for every morphism $g:A\times B\to C$ there is a unique morphism $\hat g : A \to [B\to C]$ such that *(diagram — see notes)*.

**Remark.** Given $B\in\operatorname{Ob}(\mathcal{C})$, consider the adjunction $(-\times B)\dashv[B\to-]$, with unit $\eta^B$ and counit $\varepsilon^B$.

*(Proof is on the iPad — transcribe.)*

## Questions from last year(s)' exams

### Monad
A Monad on a category C is given by the following data:
- an endofunctor $T: C \to C$
- a natural transformation $\eta : id \implies T$ called unit 
- a natural transformation $\mu : T \cdot T \implies T$ multiplication

> [!definition] Monad
>
> A **[[Category Theory#Monad|monad]]** on a category $\mathcal{C}$ is:
> - an endofunctor $T:\mathcal{C}\to\mathcal{C}$
> - a [[Category Theory#Natural transformation|natural transformation]] $\eta : \operatorname{Id}\Rightarrow T$, the **unit**
> - a natural transformation $\mu : T\circ T \Rightarrow T$, the **multiplication**
>
> satisfying the monad laws, for every object of $\mathcal{C}$:

![[class 7-1792414502217.webp|301]]
![[class 7-1792414631952.webp|327]]

Let $\mathcal{D}$ be the **Kleisli category** of $T$:
- objects: the same as $\mathcal{C}$
- a morphism $f : X\to Y$ in $\mathcal{D}$ is a morphism $f : X \to TY$ in $\mathcal{C}$, i.e. $\mathcal{D}(X,Y) = \mathcal{C}(X,TY)$
- identity on $X$: $\eta_X : X \to TX$ in $\mathcal{C}$
- composition of $f:X\to Y$, $g:Y\to Z$: $g \odot f := \mu_Z \circ Tg \circ f$

#### Question 1

**Claim.** $\mathcal{D}$ is a category.

**Proof.** *(to complete)*
