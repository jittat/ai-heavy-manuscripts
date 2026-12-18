# AI-heavy manuscripts

This repository collects manuscripts prepared with substantial help from AI
tools, including for parts of the results, proofs, and text. Each manuscript
has an AI disclosure section describing what the AI did.

## Manuscripts

### Single-mover pair-visibility on a terrain

Chawin Aiemvaravutigul, Jittat Fakcharoenphol, Nattawut Phetmak

[PDF](terrain-mindistance/main.pdf) | [LaTeX source](terrain-mindistance/)

Given a polyhedral terrain with *n* vertices and two points *s* and *t* on it,
find a shortest path on the terrain from *t* to a point visible from *s*. The
paper reduces the problem, inside each face, to a one-dimensional minimization
on the boundary of the face, which gives an O(*n*² log *n*)-time algorithm.

**AI use:** Claude found an error in an earlier draft, proposed the reduction
and the resulting algorithm, and drafted the main technical section and the
related work. Gemini was used to review the paper. See the AI Disclosure
section of the paper for details.
