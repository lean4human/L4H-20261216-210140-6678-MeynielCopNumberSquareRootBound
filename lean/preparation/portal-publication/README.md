# Lean4Human publication

**Status: preparing**

The portal freezes the statement below and registers the exact [Lean target](../../targets/proposition/Target.lean). The [Mathesis worksheet](../../PROPOSITION.md) describes source review and admission.

## Title

    Meyniel’s conjecture on the cop number

## Original statement

    For a finite connected graph $G$, let $c(G)$ be the least number of cops who can force capture. Does there exist an absolute constant $C>0$ such that every such graph with $n$ vertices satisfies the following inequality?
    
    $$c(G)\le C\sqrt{n}$$

## Source or original work

    William Baird and Anthony Bonato, Meyniel’s conjecture on the cop number: a survey, Journal of Combinatorics 3 (2012), section 1.1, p. 226, equation (1). The survey attributes the problem to Henri Meyniel’s 1985 communication to Peter Frankl.

## Definitions and assumptions

    The graph $G$ is finite, connected, simple and undirected, with $n\ge 1$. The cops choose their initial vertices, then the single robber chooses a vertex after seeing those placements. Both sides observe all positions. In each round the cops move simultaneously. If capture has not occurred, the robber then moves after seeing the new cop positions. On its turn each piece may stay put or traverse one edge. More than one cop may occupy the same vertex. The game ends in capture when a cop and the robber share a vertex after the initial placements, after the cops move, or after the robber replies. The cops win if they can force capture in finitely many rounds against every legal robber play.
