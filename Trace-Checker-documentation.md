## Terminology
* piecewise regular input resolution proof: regular means variables are resolved at most once. (regular input resolution proof is also called a "trivial proof")
* "input resolution" iff each resolution step resolves at most one non-input clause (need to figure this out)
* trace: compact representation of general resolution proof, consisting of chains and original clauses (original as opposed to derived -- also, the chains can include derived clauses) 
* chains: parts of the proof that are themselves regular input resolution proofs
* learned clauses: ?
* CNF: conjunctive normal form
* DPLL: backtracking based search algorithm
* chain input clauses are called antecedents 
* final resolvent is just referred to as resolvent (but understand "resolvent" a bit better)
* Kleene star operation: V* is the set of all strings over symbols in V, plus the empty string.


## Syntax
* chains do not need to be sorted 
Clause definition: index (unique positive number), literals, 0; antecedents, 0.

Example given:
3 1 -2 0 0 
This is an original clause: index 3, literals 1, -2, terminates in 0. The list of antecedents is empty. 

5 1 0 3 1 0
This is a derived clause with index 5, literal 1, and derived from resolution of clauses 1 and 3.

I'm sure there's a more elegant way to put it, but "resolving a literal" with another literal seems to be simply taking the literal that is common to both of them. By this measure, if we have 
1 7 77 0 0
2 -7 77 0 0
The resolution of those two would be: 3 77 0 1 2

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

## Using tracechecker/booleforce
* To write the trace into a file, given some input problem: ./booleforce -T out < in (thanks to Tomer!) 


Sources: 
[Readme file](http://fmv.jku.at/tracecheck/README.tracecheck)
This [paper](http://imada.sdu.dk/~petersk/grit/paper.pdf)'s format might not be identical, but they provide a good introduction to general considerations for SAT problems 

# Traces of example problems