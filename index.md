---
title: FP Dag 2027
description: January 8th, 2027
---

## Welcome

The Dutch Functional Programming Day (also known as the *FP Dag*) is
an annual gathering of researchers, students, and practitioners
sharing a common interest in functional programming. The day features
talks that cover the latest advances in research, teaching, and
applications in functional programming in the broadest sense. Coffee
and lunch breaks provide ample opportunity for networking with your
colleagues and meeting new people. Experts and newcomers to the field
are equally welcome.

## When and where

The FP Dag took place on January 8th 2027, in the
[Boothzaal](https://www.uu.nl/universiteitsbibliotheek/praktisch/zalen-usp)
of the Utrecht University's Library on the Utrecht Science Park. There
is a tram nearby with regular trams to and from Utrecht CS.

## Talks and (preliminary) schedule

|:-----------:|:-------------------------------------|:----------------------------------------------------------------------------------------------|
| 09:30-10:00 | **Registration**                     |                                                                                               |
| 10:00-10:30 | [Alejandro Serrano Mena](#alejandro) | How Kotlin has embraced immutability                                                          |
| 10:30-11:00 | [Tim Steenvoorden](#tim)             | Borrowing is second class                                                                     |
| 11:00-11:30 | **Break**                            |                                                                                               |
| 11:30-12:00 | [Jaro Reinders](#jaro)               | Linear time monadic parser combinators                                                        |
| 12:00-12:30 | [Ruben Backx](#ruben)                | Programs and Proofs in Practice: A Grounded Theory on How People Program with Dependent Types |
| 12:30-14:00 | **Lunch**                            |                                                                                               |
| 14:00-14:30 | [Samuel Klumpers](#samuel)           | Calculating HyloSub: Linear Time Iso-Recursive Subtyping                                      |
| 14:30-15:00 | [Victor Miraldo](#victor)            | Coalgebraic Multi-Clock Simulation                                                            |
| 15:00-15:30 | **Break**                            |                                                                                               |
| 15:30-16:00 | [Edsko de Vries](#edsko)             | Not Slop: Getting better code out of LLMs                                                     |
|             |                                      |                                                                                               |
| 16:00-16:30 | [Anne Baanen](#anne)                 | Mathlib, the Lean Mathematical Library                                                        |
| 18:00-ish   | Dinner                               |                                                                                               |


### Alejandro Serrano Mena - How Kotlin has embraced immutability<a id="alejandro"></a>

Immutable data is becoming central in the way we develop. However, the
mental model is slightly different than the usual mutability-centric
paradigms. How to bring immutability to the masses without alienating
them? In this talk we look at Kotlin’s approach to this matter — "copy
properties” and “copy lambdas” — and compare them to other approaches.

### Tim Steenvoorden - Borrowing is second class<a id="tim"></a>


Safe memory management is crucial in programming languages, balancing
runtime overhead, flexibility, and programmer effort. Existing
approaches either impose runtime overhead (e.g., garbage collection) or
restrict flexibility (e.g., strict ownership systems) which often leads
to code duplication. This work addresses the challenge of designing a
system that supports performant and polymorphic memory management in a
functional language with higher-order functions.

We present Boreas, a calculus distinguishing borrowed, owned, and
(reusable) shared bindings, enabling multiple optimized implementations
from a single function definition. Bindings that are only borrowed,
coincide with second class values and can be allocated on the
stack. While providing a functional interface, uniquely owned memory at
runtime is safely reusable. We demonstrate Boreas' feasibility by
positioning it along efficiency and polymorphism axes relative to
existing languages.

Our (ongoing) formalisation of Boreas in the Agda proof assistent
ensures soundness and completeness of our type system and safety with
respect to a resource aware operational semantics. We believe Boreas
hits a sweet spot in safe, maintainable, and efficient code, without
compromising on functional language features.

### Ruben Backx - Programs and Proofs in Practice: A Grounded Theory on How People Program with Dependent Types<a id="ruben"></a>

Dependently typed programming languages (DTPLs) are powerful tools that
help improve software correctness. How- ever, they currently serve niche
communities, and have not yet been adopted in mainstream software
development pro- cesses. Through this work, we aim to understand how
people program in dependently typed languages to provide a solid,
layered understanding of the starting point for any future advancements
in DTPL design. We apply the small-scale, emergent-mode Socio-Technical
Grounded Theory method- ology to develop a theory grounded in data from
interviews conducted with DTPL users with varying levels of experi-
ence, using Agda, Rocq, and Lean. Our results show how DTPL programmers
use types to plan and constrain their programs; make trade-offs in how
they represent data; and continuously interact with the compiler to
construct a pro- gram iteratively. Based on our findings, we have
formulated five recommendations for the developers and maintainers of
DTPLs who wish to make their work more accessible to a broader audience
of software developers.


### Jaro Reinders - Linear time monadic parser combinators<a id="jaro"></a>

Parsing context free grammars is hard. Even some of the best algorithms
take cubic time in the worst case. Monadic parser combinators are a more
expressive staple of functional programming, but usually also even less
performant: exponential time backtracking is still a common sight. In
1996, Doaitse Swierstra and Luc Duponcheel published a paper on
combinator parsing, which uses a small analysis to ensure linear running
time. They do note, however, that more expressive monadic combinators
are incompatible with the required analysis. While this inspired John
Hughes to introduce arrows, Doaitse Swierstra later writes that they
discovered a way to make the analysis work for linear time monadic
parser combinators.

This talk is a modern introduction to monadic combinator parsing with a
discussion on how monads impact program analysis, culminating in the
monadic completion of Doaitse Swierstra and Luc Duponcheel's linear time
parser combinators.


### Samuel Klumpers - Calculating HyloSub: Linear Time Iso-Recursive Subtyping<a id="samuel"></a>

Structural subtyping allows one to write a program for a less specific
type, and later decide to run it on a more specific type, while leaving
the task of deciding if a type substitution is safe to the compiler (as
opposed to e.g., Java or C#, in which the programmer explicitly declares
subtypes).  In the presence of (iso-)recursive types, this requires a
(fast) (iso-)recursive subtyping checker. For a long time, the fastest
algorithms for iso-recursive subtyping ran in worst-case O(nm) time for
types of size n with m recursive binders.

We present HyloSub, the first worst-case O(n) time algorithm for
iso-recursive subtyping, and prove its correctness w.r.t. the weakly
positive subtyping rules.  Rather than proving correctness after the
fact, we use program calculation to obtain HyloSub as the
correct-by-construction result of a sequence of calculation/optimization
steps.

### Victor Miraldo - Coalgebraic Multi-Clock Simulation<a id="victor"></a>

### Edsko de Vries - Not Slop: Getting better code out of LLMs <a id="edsko"></a>

One of the most important reasons why functional programming
matters is that it makes it easier to reason about code. In this
presentation I will report on a series of experiments in which we try to
get better code out of LLMs by focusing on properties, property-based
testing, and design by contract (pre- and post-conditions and
invariants). Early results are promising: when done well, agents produce
more readable code with fewer bugs. It can easily backfire, however:
without proper guidance, agents tend to write terrible properties, which
may even result in worse code; I will show examples of this happening,
as well as some ways in which we can try to avoid it. I believe this is
important work: the hard-won lessons of the last few decades of computer
science on how to write good code will only become more important as
more code is written by agents rather than humans.

### Anne Baanen - Mathlib, the Lean Mathematical Library <a id="anne"></a>

Mathlib is the leading library of formalized mathematics in the Lean
proof asisstant and programming language, and serves as the foundation
for essentially all formalization projects in Lean. Maintaining high
standards across the library with millions of lines of code and nearly a
thousand contributors requires constant effort from the team of
reviewers and maintainers. In this talk I cover a brief history of
Mathlib, how it operates today and speculate on some possible futures
for the project.

## Dinner

We will end the day with a joint dinner (at your own expense). The
dinner will be at [restaurant Luc](https://lucutrecht.nl/); we will be
in touch to confirm your participation.

## Registration

Registration is free of charge, but please [register before December
18th](https://forms.cloud.microsoft/Pages/ResponsePage.aspx?id=oFgn10akD06gqkv5WkoQ5_VdOXLzHglMjIFQp5UoBmdUQkpMQlVIV0NGTUtNSklKMEQyVkVQUExOWS4u).
Lunch and coffee will be provided.


