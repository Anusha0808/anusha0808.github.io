---
title: Category Theory
draft: false
tags:
  - category-theory
  - mpri
date: 7 September 2026
---
Course Webpage: https://ensps-categories.github.io
Timings 
Monday 1400 - 1600 Class
Wednesday 1045 - 1245 Tutorial

## Class notes
- [[class 1 category theory|Class 1]]
- [[class 2 category theory |Class 2]]
- [[class 3 category theory |Class 3]]
- [[class 4]]
- [[class 5]]
- [[class 7]]

## Glossary

Recurring terms across the class notes, cross-linked so the graph shows the conceptual web rather than just a list of classes.

### Category
A category $\mathcal{C}$ is a collection of objects together with, for every pair of objects $A,B$, a collection of morphisms $\mathcal{C}(A,B)$, equipped with an associative, unital composition — see [[class 1 category theory|class 1]].
**Related:** [[#Morphism]], [[#Functor]] (a morphism *between* categories), [[#Isomorphism]], [[#Product]], [[#Terminal object]], [[#Cartesian closed]].

### Morphism
A morphism (or arrow) $f: A \to B$ is the basic "structure-preserving map" datum of a [[#Category|category]], composable with other morphisms and satisfying associativity and identity laws. Special flavours: [[#Isomorphism|isomorphism]] (invertible), monomorphism (left-cancellable), epimorphism (right-cancellable), and the unique morphism $!_X : X \to 1$ into a [[#Terminal object|terminal object]].

### Functor
A functor $F: \mathcal{C} \to \mathcal{D}$ is a morphism between [[#Category|categories]]: it sends objects to objects and [[#Morphism|morphisms]] to morphisms, preserving composition and identities. The collection of functors $\mathcal{C} \to \mathcal{D}$ with [[#Natural transformation|natural transformations]] between them forms a **functor category**, where [[#Adjunction|adjunctions]] and [[#Monad|monads]] naturally live.

### Isomorphism
A [[#Morphism|morphism]] $f: A \to B$ is an isomorphism if there exists $g: B \to A$ with $g \circ f = id_A$ and $f \circ g = id_B$. This is the notion used to show that [[#Product|products]], [[#Terminal object|terminal objects]], and [[#Limit|limits]] are all unique up to isomorphism whenever they exist.

### Product
The categorical product of $A, B$ is an object $A \times B$ with projections $\pi_1, \pi_2$ such that every pair $f: X \to A$, $g: X \to B$ factors uniquely through $\langle f,g \rangle : X \to A \times B$. Products are unique up to [[#Isomorphism|isomorphism]], and a category with all finite products (a [[#Terminal object|terminal object]] plus binary products for every pair) is **cartesian**. The product is a special case of a [[#Limit|limit]] over a discrete two-object diagram.

### Terminal object
A terminal object $1$ of a [[#Category|category]] $\mathcal{C}$ is an object such that for every object $X$ there is a unique morphism $!_X : X \to 1$. Any two terminal objects are [[#Isomorphism|isomorphic]]. Together with binary [[#Product|products]], it makes a category cartesian, and it acts as an identity: $1 \times A \cong A$. It is also the [[#Limit|limit]] over the empty diagram.

### Limit
Given a diagram of shape $J$ in $\mathcal{C}$, a limit is a universal cone over the diagram: an object with a compatible family of morphisms into every node, such that every other cone factors uniquely through it. [[#Product|Products]] and [[#Terminal object|terminal objects]] are both special cases of limits, and are unique up to [[#Isomorphism|isomorphism]] like limits in general.

### Natural transformation
A natural transformation $\eta: F \Rightarrow G$ between two [[#Functor|functors]] $F, G: \mathcal{C} \to \mathcal{D}$ assigns to every object $X$ a morphism $\eta_X : F(X) \to G(X)$ such that for every $f: X \to Y$, $G(f) \circ \eta_X = \eta_Y \circ F(f)$ — the "morphisms between functors," and the setting in which [[#Adjunction|adjunctions]] and [[#Monad|monads]] are defined.

### Adjunction
An adjunction $F \dashv G$ between $F: \mathcal{C} \to \mathcal{D}$ and $G: \mathcal{D} \to \mathcal{C}$ consists of a natural bijection $\mathcal{D}(F(X), Y) \cong \mathcal{C}(X, G(Y))$, equivalently described via a [[#Universal arrow|universal arrow]] from $X$ into $G$. Every [[#Monad|monad]] arises from an adjunction.

### Universal arrow
A universal arrow from $X$ to a [[#Functor|functor]] $G: \mathcal{D} \to \mathcal{C}$ is a pair $(Y, \eta: X \to G(Y))$ such that every $f: X \to G(Z)$ factors uniquely as $G(f') \circ \eta$. This is the universal-property language used to define [[#Adjunction|adjunctions]] without quantifying over a bijection directly.

### Cartesian closed
A category is cartesian closed if it has a [[#Terminal object|terminal object]], all binary [[#Product|products]], and for every pair $A, B$ an exponential $B^A$ satisfying the currying bijection $\mathcal{C}(X \times A, B) \cong \mathcal{C}(X, B^A)$ — itself an [[#Adjunction|adjunction]] ($- \times A \dashv (-)^A$).

### Monad
A monad on $\mathcal{C}$ is an endofunctor $T: \mathcal{C} \to \mathcal{C}$ with natural transformations $\eta: id \Rightarrow T$ (unit) and $\mu: T^2 \Rightarrow T$ (multiplication) satisfying associativity and unit laws. Every [[#Adjunction|adjunction]] $F \dashv G$ induces a monad $T = G \circ F$.