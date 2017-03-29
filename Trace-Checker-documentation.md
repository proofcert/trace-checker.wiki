## Terminology
* piecewise regular input resolution proof: regular means variables are resolved at most once. (regular input resolution proof is also called a "trivial proof")
* "input resolution" iff each resolution step resolves at most one non-input clause (need to figure this out)
* trace: compact representation of general resolution proof, consisting of chains and original clauses (original as opposed to derived -- also, the chains can include derived clauses) 
* chains: parts of the proof that are themselves regular input resolution proofs
* learned clauses: ?
* CNF: ?
* DPLL: ?
* chain input clauses are called antecedents 
* final resolvent is just referred to as resolvent (but understand "resolvent" a bit better)
* Kleene star operation: ?


## Syntax
* chains do not need to be sorted 

"Furthermore, trivial clauses and clauses with multiple occurrences of the
same literal can not be resolved.  The list of antecedents is not allowed
to contain the same idx twice. All antecedents have to be used in the proof
for the resolvent."


## Proof of soundness

## Example sat & unsat problems
Tried compiling as they [suggest](http://fmv.jku.at/booleforce/README), but when I follow their directions, I get "booleforce-1.2/configure: line 166: gcc: command not found
*** configure: can not compile 'sizeoflong.c'
logout" and am not able to restart things. I'll revisit this issue soon.

Anyway once I get it working, I should be able to use some of the "Basic Test Problems" from [here](http://www.cs.miami.edu/~tptp/TPTP/QuickGuide/)


Sources: 
[Readme file](http://fmv.jku.at/tracecheck/README.tracecheck)