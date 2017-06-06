On a simple example, it is easy to follow the trace of prolog execution (not to be confused with the Trace proof format) or replicate the steps by hand. Doing this, when there are multiple clauses in the StoreList, choosing one that's not useful in the branch we're on can force the proof search to fail, backtrack back to the Decide call, and try one of the other options. The worse case scenario is trying all the elements in StoreList, following each resulting branch til failure, before getting to the clause that does forward the proof. Obviously this is very costly. 

Incorporating the cut rule lets us choose on each branch from the DecideList, which contains only indexes of clauses that Booleforce was able to use to obtain the derived clause we want to check. This is better than going through all the clauses to find one that helps. However, even in the DecideList, some of the clause indexes need to be decided on in a certain order, and some not at all, in order for the proof to succeed. With larger SAT problems whose Traces include some very long chains, we begin to have the same problem as initially described with StoreList. 

Therefore we want to see if any specific order of indexes in these long chains will consistently lead to shorter proof searches. 

## Permutation generation

I've implemented two permutation generators. One sorts the chain in ascending order, then generates all unique permutations in lexicographic order. The other generates random permutations based on the [Fisher-Yates Shuffle](https://en.wikipedia.org/wiki/Fisher%E2%80%93Yates_shuffle)