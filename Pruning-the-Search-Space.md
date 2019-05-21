# Pruning the Search Space

## Learning through Conflicts - the [CDCL](https://en.wikipedia.org/wiki/Conflict-driven_clause_learning) aspect of Buckaroo's Resolver

Conflicts in the resolution process are a learning opportunity. By leveraging information from failed paths, we can prune the search space. 

There are many reasons why the resolution process may lead to a conflict.

![](https://i.imgur.com/rIozrg3.png)

In this example the resolver tries to find a suitable package version for
`B@all(2.x 3.0)`. This might succeed or fail for one of the following reasons:

1. Package identifier `B` does not exists
2. `2.x` yields no versions
3. `3.0` yields no versions
4. There are no common versions between `2.x` and `3.0`
5. A conflict occurs in a transitive dependency of `B` (recursion)

We will only look at case (4) here, since this covers the most significant aspects of the algorithm.

A failure of `all(2.x 3.0)` means that the intersection of packages described by `B@2.x` and `B@3.0` is empty (`B@2.x ∩ B@3.0 ⇔ Ø`).  

We can use this clause for pruning but also deduce more clauses that fail:

 * We know that `A@1.1` implies `B@3.0` 
 * Hence we know that the combination of clauses also fails: `B@2.x + A@1.1`.

The set of clauses are called [unsatisfiable cores](https://en.wikipedia.org/wiki/Unsatisfiable_core) and we can skip over every manifest that is contained by any of those cores.

## Breath First or Depth First?

We benchmarked both approaches and found that it depends on the dependency graph. In pathological cases, switching from one approach to the other can change increase the resolution time from seconds to hours. 

Buckaroo needs to work reasonably well for all cases, so it takes a different approach. Instead of always searching breadth or depth first, it tries to discover unresolvable cores as quickly as possible. This is done by prioritizing constraints that are more likely to fail, determined by the number of terms and some simple heuristics. For example, a version constraint is (usually) more specific than a branch constraint. 

This approach optimizes for the discovery of `unsatisfiable cores`, which enable earlier pruning of the search space.

## Skipping over structurally identical Manifests

From the resolver's perspective, all package versions that have the same manifest are interchangable. Thus to avoid repeated work, package versions are grouped by their manifest hash in order to share dependency graphs. 
