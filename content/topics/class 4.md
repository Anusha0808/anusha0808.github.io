---
title: class 4
draft: false
tags:
  - category-theory
  - mpri
  - class
  - explorerexclude
date: 28 September, 2026
---
I tried inserting sketches from my iPad directly here.

## § Exercises

### Exercise 22 (correction)

Wrong exercise from the last TD — correction:

**Claim.** Assume a category $\mathcal{C}$ has pullbacks and a terminal object. Then it has:
- binary products (and therefore finite products)
- equalizers

![[Sketch.png|228]]
![[Sketch 1.png]]

**a) Binary products.**

Let $A, B \in \operatorname{Ob}(\mathcal{C})$. Consider the pullback of $(!_A, !_B)$ (the unique morphisms into the terminal object $1$), and denote it $(P, \pi_1, \pi_2)$ — see the diagram.

**Claim.** $(P,\pi_1,\pi_2)$ is the product of $A$ and $B$.

**Proof.** Let $X \in \operatorname{Ob}(\mathcal{C})$ with $f : X \to A$, $g : X \to B$. Since $1$ is terminal, $!_A \circ f = !_B \circ g$ ($= {!}_X$). By the universal property of the pullback, there is a unique morphism $\langle f,g\rangle : X \to P$ — which is exactly the universal property of a product.

**b) Equalizers.**

Let $f,g : A \to B$. By (a), $\mathcal{C}$ has binary products. Consider the pullback of $\langle \operatorname{id}_A, f\rangle$ and $\langle \operatorname{id}_A, g\rangle : A \to A \times B$, and denote it $(E, e_1, e_2)$.

![[Sketch 2.png|432]]
![[41c91290-49a8-4dca-a6a6-55d12b8b528c.png]]

**Proof.** Let $X$ be an object and $e' : X \to A$ with $f \circ e' = g \circ e'$. We check
$$\langle \operatorname{id}, f\rangle \circ e' = \langle e', f \circ e'\rangle = \langle e', g\circ e'\rangle = \langle \operatorname{id}, g\rangle \circ e'$$
which gives the equalizing morphism via the pullback's universal property.

### Exercise 21

*(Covered by the instructor in class — no notes taken.)*

## Functors and natural transformations

- $P : \mathbf{Set} \to \mathbf{Set}$, the power-set functor.
- $U : \mathbf{Vec} \to \mathbf{Set}$, the forgetful functor, $U(V) = V$ (underlying set).

> [!NOTE] proposition
> Let C be a category with binary products $(- \times -)$
Show that the assignment $(- \times -)$ is a functor
$(- \times -): C \times C \rightarrow C$ 

**Proof.** Define $F : \mathcal{C}\times\mathcal{C} \to \mathcal{C}$ by $F(A,B) = A\times B$ and $F(f,g) = f\times g$, where for $f: A_1\to A_2$, $g:B_1\to B_2$,
$$f\times g := \langle f\circ\pi_{A_1},\ g\circ\pi_{B_1}\rangle$$

*Identities:* $F(\operatorname{id}_A,\operatorname{id}_B) = \operatorname{id}_A\times\operatorname{id}_B = \langle \pi_A,\pi_B\rangle = \operatorname{id}_{A\times B}$.

*Composition:* for $f:A_1\to A_2, f':A_2\to A_3$ and $g:B_1\to B_2, g':B_2\to B_3$,
$$F(f'\circ f,\ g'\circ g) = (f'\circ f)\times(g'\circ g) = (f'\times g')\circ(f\times g) = F(f',g')\circ F(f,g)$$

## Natural transformations

> [!definition] Natural transformation
>
> Let $F,G : \mathcal{C}\to\mathcal{D}$ be functors. A **[[Category Theory#Natural transformation|natural transformation]]** $\alpha : F \Rightarrow G$ is a family of morphisms $\{\alpha_A : FA \to GA\}_{A\in\operatorname{Ob}(\mathcal{C})}$ such that for every $f : A \to B$ in $\mathcal{C}$:
> $$Gf \circ \alpha_A = \alpha_B \circ Ff$$

## Natural Transformations
Let $F,G : C \to D$ be two functors.
A natural transformation $\alpha: F \implies G$ is a family of morphisms $\{\alpha_A : FA \to GA\}_{A \in Ob(C)}$ indexed by the objects of C such that for every obejcts A, B of C and every morphism f: A to B we have that Gf circ alpha_A = alpha_B circ Ff
![[Pasted image 20260928152945.png|480]]

### Examples

*Example (identity natural transformation).* $\iota : F \Rightarrow F : \mathcal{C}\to\mathcal{C}$, $\iota_A := \operatorname{id}_{FA}$.

*Example (power-set functor: the singleton map).* $\eta : \operatorname{Id} \Rightarrow P : \mathbf{Set}\to\mathbf{Set}$, $\eta_X(y) := \{y\} \in PX$. Naturality is straightforward.

*Example (power-set functor: union).* $\mu : P\circ P \Rightarrow P : \mathbf{Set}\to\mathbf{Set}$, $\mu_X(S) := \bigcup_{A\in S} A$, where $S$ is a set of subsets of $X$.

E.g. for $X = \mathbb{N}$, $S = \{\{1,2,3\},\{7,8\},\{10\}\}$, $\mu_X(S) = \{1,2,3,7,8,10\}$.

![[Pasted image 20260928154201.png|411x253]]

*(Complete the naturality proof for $\mu$.)*

*Example (coproduct natural transformation).* Let $\mathcal{C}$ have binary coproducts $(-+-)$. Define $\beta : {+}\circ\langle\operatorname{Id},\operatorname{Id}\rangle \Rightarrow \operatorname{Id} : \mathcal{C}\to\mathcal{C}$ by $\beta_A := [\operatorname{id}_A,\operatorname{id}_A] : A + A \to A$.

*(Prove naturality of $\beta$.)*

### Properties

**Claim.** Natural transformations compose.

**Proof.** *(left as an exercise)*

## Category of functors
If C and D are categories, we define the functor category [C,D] to be the category with the 
- objects are functors $F : C \to D$
- morphisms are natural Transformations $\alpha : F \implies G$
- identity is the identity natural transformation
- composition 

**Definition ([[Category Theory#Functor|functor]] category $[\mathcal{C},\mathcal{D}]$).**
- objects: functors $F : \mathcal{C}\to\mathcal{D}$
- morphisms: natural transformations $\alpha : F \Rightarrow G$
- identity: the identity natural transformation
- composition: componentwise composition of the natural transformations' components

**Remark.** If $\mathcal{C}$ and $\mathcal{D}$ are small, then $[\mathcal{C},\mathcal{D}]$ is locally small. If $\mathcal{C}$ and $\mathcal{D}$ are only locally small, $[\mathcal{C},\mathcal{D}]$ need not be.
