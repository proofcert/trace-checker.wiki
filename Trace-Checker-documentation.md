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
[Benchmark problems](http://www.cs.ubc.ca/~hoos/SATLIB/benchm.html);    
[This](https://github.com/domoritz/SoSAT/tree/master/instances) repo on github 
I've been using this [SAT generator](http://toughsat.appspot.com/) to get problems of potentially debuggable size and forcing them to be unsat. I also had some fun with the heuristic they give for likelihood of being satisfiable.  
Benchmarks from this other [SAT competition](http://www.satcompetition.org/) 

## Traces of example problems
* Currently getting "libboolefoce: printing of resolution trace not supported" written in the file specified for trace output. Tried -t and -T options for ./booleforce command, as well as rerunning ./configure with the --trace flag. Will continue working on this. It's worth noting I may have messed something up while trying the fix the WError problem.
Thanks to the message I'm getting, I am trying to find where in the library the message comes from so I can see what is the problem. I found this command: "ar tv filename.a" from [this](http://stackoverflow.com/questions/5965171/what-is-a-file-with-extension-a) question. Then the libbooleforce.a file consists of the various o files (which would probably have been obvious if I was familiar with C, oh well). I also can't read the .o files currently... To see what's in them I tried "objdump -D filename.o" which worked, but I don't understand what I'm seeing.
* Oddly, when I run the same command but with a satisfiable problem, there is nothing written in the selected output file at all. I'm sure I'm missing something simple here...

Ah, nevermind, the message is being written from the booleforce.c file which I can read already. The code is in an else block that occurs when not #ifdef BOOLEFORCE_TRACE. So booleforce_trace is undefined, I guess, but I'm not sure why. 

In the mean time, I can still continue working on the prolog and python programs using this example from [this](http://www.satcompetition.org/2013/certunsat.shtml) page:   
p cnf 4 8  
 1  2 -3 0  
-1 -2  3 0  
 2  3 -4 0  
-2 -3  4 0  
 1  3  4 0  
-1 -3 -4 0  
-1  2  4 0  
 1 -2 -4 0  

1  1  2 -3 0 0  
 2 -1 -2  3 0 0  
 3  2  3 -4 0 0  
 4 -2 -3  4 0 0  
 5  1  3  4 0 0  
 6 -1 -3 -4 0 0  
 7 -1  2  4 0 0  
 8  1 -2 -4 0 0  
 9  1  2  0 1 3 5 0    
10  1  0  9 4 5 8 0  
11  2  0  9 3 6 7 0  
12  0 10 11 2 4 6 0  



## Using tracechecker/booleforce
* To write the trace into a file, given some input problem: ./booleforce -T out < in (thanks to Tomer!) 
* note to self: opening compressed files: tar -xzf downloaded_file.tar.gz 
* Checked booleforce on several randomly selected SAT problems from uf20-91. CHecked random unsat problems from uuf175-753. Booleforce requires removing a space in the first line, and the last two lines. Otherwise works as expected!
If I later want to test more efficiently, I should write a small program that makes those modifications automatically and also runs booleforce on the resulting file.
* Note: I've just noticed that the indexes of derived clauses are not always incremented by 1 (as I had understood would be the case). For this example, see any of the larger traces in booleforce-1.2/traces/. Scrolling down, one sees after some point that the line number doesn't match the clause's index. This bears further investigation to ascertain if it's user error or a problem with booleforce. There should be no effect on the outcome of my checker if the weird indexing is consistent with the antecedent lists, but if the antecedent list refers to the true index of a clause while that clause has a different index, this is obviously an issue.



Sources: 
[Readme file](http://fmv.jku.at/tracecheck/README.tracecheck)
This [paper](http://imada.sdu.dk/~petersk/grit/paper.pdf)'s format might not be identical, but they provide a good introduction to general considerations for SAT problems 