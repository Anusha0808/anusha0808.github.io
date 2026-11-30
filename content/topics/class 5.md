---
title: class 5
draft: false
tags:
  - explorerexclude
date: 8 October, 2026
---
I missed this class, so the notes were borrowed from a friend and converted to markdown using AI, and then I added remarks and thoughts.

## 1. Universal arrows

> [!definition] Universal arrow
>
> Let $\mathcal{C},\mathcal{D}$ be categories, $G:\mathcal{D}\to\mathcal{C}$ a [[glossary/functor]], $C\in\operatorname{Ob}(\mathcal{C})$. A **[[glossary/universal-arrow|universal arrow]]** from $C$ to $G$ is a pair $(r,\eta_C)$ with $r\in\operatorname{Ob}(\mathcal{D})$, $\eta_C : C\to G(r)$, such that for every $D'\in\operatorname{Ob}(\mathcal{D})$ and $f : C\to G(D')$, there is a unique $f' : r\to D'$ with
> $$f = G(f')\circ\eta_C$$
> i.e. $f$ **factors through** $G(r)$.

*Open question.* Why does $G$ need to be a *functor* from $\mathcal{D}$ to $\mathcal{C}$, rather than just some assignment? Whenever we have a map from $C$ into a "good" object (one in the image of $G$), we can factor it through $G(r)$ — but what does functoriality specifically buy us here, beyond letting $G$ act on morphisms too?

## 2. Construction of adjoint functors via universal arrows

**Proposition.** Let $G:\mathcal{D}\to\mathcal{C}$ be a functor. If every $C\in\operatorname{Ob}(\mathcal{C})$ has a universal arrow $(F(C),\eta_C)$ to $G$, then:
1. $F(-)$ extends uniquely to a functor $F:\mathcal{C}\to\mathcal{D}$.
2. $\eta : \operatorname{Id}_{\mathcal{C}} \Rightarrow G\circ F$ is a [[glossary/natural-transformation|natural transformation]].

*Open question.* Does this mean that self-loops in $\mathcal{C}$ stay self-loops after applying $\eta$ — i.e. $\eta$ might send an object to a different one, but does a morphism from an object to itself still come back as a loop?

**Proof (outline).**

*Action on morphisms.* For $f:C_1\to C_2$, consider $\eta_{C_2}\circ f : C_1 \to G(F(C_2))$. By the universal property of $(F(C_1),\eta_{C_1})$, there's a unique $F(f):F(C_1)\to F(C_2)$ with
$$G(F(f))\circ\eta_{C_1} = \eta_{C_2}\circ f$$

*Functoriality.*
- Identity: $F(\operatorname{id}_C)=\operatorname{id}_{F(C)}$, by uniqueness applied to $\eta_C\circ\operatorname{id}_C=\eta_C$.
- Composition: $F(g\circ f)=F(g)\circ F(f)$, again by uniqueness of the induced factorization.

*Naturality of $\eta$.* The defining equation above *is* the naturality square for $\eta$.

*Uniqueness.* If $F'$ agrees with $F$ on objects and shares the same $\eta$, then $F'(f)=F(f)$ by uniqueness of the universal factorization.

## 3. Concrete example: free vector space functor

Take $G = U : \mathbf{Vec}\to\mathbf{Set}$, the forgetful functor.

*Example (free vector space).* $F : \mathbf{Set}\to\mathbf{Vec}$ is the **free vector space** functor: for a set $X$,
$$FX := \{f:X\to\mathbb{R} \mid |\operatorname{supp}(f)| < \infty\}$$
with pointwise operations $(f+g)(x)=f(x)+g(x)$, $(\lambda f)(x)=\lambda f(x)$.

The canonical basis vector $|x\rangle \in FX$ for $x\in X$ is
$$|x\rangle(y) = \begin{cases}1 & y=x\\ 0 & y\ne x\end{cases}$$
and $x \mapsto |x\rangle$ is the universal arrow $\eta_X : X \to U(FX)$.

## 4. Formal definition of adjunctions

> [!definition] Adjunction
>
> An **[[glossary/adjunction]]** from $\mathcal{C}$ to $\mathcal{D}$ is a triple $(F,G,\theta)$ with $F:\mathcal{C}\to\mathcal{D}$, $G:\mathcal{D}\to\mathcal{C}$ functors and a family of bijections
> $$\theta_{C,D} : \mathcal{C}(C,GD) \xrightarrow{\cong} \mathcal{D}(FC,D)$$
> natural in both $C$ and $D$: for $g:C'\to C$, $h:D\to D'$,
> $$\theta_{C',D'}(G(h)\circ f\circ g) = h\circ\theta_{C,D}(f)\circ F(g)$$

*Notation:* $F$ is **left adjoint** to $G$, written $F \dashv G$; $G$ is **right adjoint** to $F$.

## 5. Equivalence of universal arrows and hom-set adjunctions

**Proposition.** For functors $F:\mathcal{C}\to\mathcal{D}$, $G:\mathcal{D}\to\mathcal{C}$: the existence of a universal arrow $(FC,\eta_C)$ for every $C\in\operatorname{Ob(\mathcal{C})}$ is equivalent to specifying an adjunction $F\dashv G$.

**Proof (key steps).**

*Hom-bijection.* Given $f\in\mathcal{C}(C,GD)$, let $\theta_{C,D}(f)=\hat f$ be the unique $\hat f:FC\to D$ with $G(\hat f)\circ\eta_C=f$.

*Bijectivity.* The inverse $\theta_{C,D}^{-1}:\mathcal{D}(FC,D)\to\mathcal{C}(C,GD)$ is $h\mapsto G(h)\circ\eta_C$.

*Naturality.* To show $\theta_{C',D'}(G(h)\circ f\circ g)=h\circ\hat f\circ F(g)$: apply $G(-)$ and precompose with $\eta_{C'}$,
$$G(h\circ\hat f\circ F(g))\circ\eta_{C'} = G(h)\circ G(\hat f)\circ G(F(g))\circ\eta_{C'}$$
and using $G(F(g))\circ\eta_{C'}=\eta_C\circ g$ (the definition of $F(g)$),
$$= G(h)\circ G(\hat f)\circ\eta_C\circ g = G(h)\circ f\circ g$$
Naturality then follows by uniqueness of the universal arrow.
