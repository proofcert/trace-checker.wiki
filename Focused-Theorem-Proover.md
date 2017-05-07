# Resources 
Pfenning's [Lecture Notes on Focusing](http://www.cs.cmu.edu/~fp/courses/oregon-m10/04-focusing.pdf)  
This [paper](http://www.itu.dk/people/ngue/pub/csl11.pdf) is only relevant to what I'm doing in sections 2 and 3, but seeing the same concepts and rules restating with slightly different syntax and explanation helps me wrap my brain around it.  
Miller's [slides](http://www.lix.polytechnique.fr/~dale/pisa14/lecture4.pdf)


## Confusion
I'm beginning to understand backtracking so much more! 

Currently the checker works with the help of a trace, with theorems that aren't nested (that is, it can prove [-a&-b, a&-b, -a&b, a^b] by itself or with the help of the trace, but only when the formulas are already broken down like that. It could not prove  (-a&-b) || (a&-b) || (-a&b) || (a^b). 

 The problem is how something asserted/retracted isn't automatically undone as the query backtracks. My algorithm is currently at a point where it's backtracking too far for one set of sample problems (the nested ones), causing them to fail -- but changing where it backtracks to then causes the other set of problems to fail. I'm sure there's a way around this, and I'm currently working on it. 


* I may try implementing the same algorithm with lists, which I think are somewhat easier to follow when debugging, fix the problem, and then translate it back into using prolog's database...

* Writing the program with lists definitely helped me to see what was going on! Turns out what was going on was that several of the test cases I was using for checking nested clauses were actually invalid or had a typo, I just had to look at them again. I think the program's been fine for days now. Ah well. 

* question about negating P from the cut or not?  and then when asserting the derived clause; negative/positive?
* figure out why template.pl and testExample.pl give different output?

### Doing a new version where the cut rule is implemented differently
* Using the cut rule from Pfenning's lecture; introduction of (arbitrary) lemma A into the search:  
Gamma |- A      Gamma, A |- C  
Gamma |- C  

Where Al and Ar represent A left and A right. I'm hoping by left and right he just means that one is the negation of the other. If this is case, negating Al would yield Ar and vice versa. 

I negate the left side to make into single-sided:   
|- -Gamma, A       |- -Gamma, -A, C  
|- -Gamma, C


## List-based focused proover
The latest code is at: https://ide.c9.io/xavxav/prolog in focList1.pl
It works independently for the example from tracecheck's readme, but doesn't terminate on the slightly larger example from the SAT competition's [website](http://www.satcompetition.org/2013/certunsat.shtml). However, if I take the first derived clause and add it to the theorem, it works (essentially it works on a smaller part of the problem). 
I assume this is because it's not efficient enough, but to confirm this I should invent a greater variety of problems of the size of the first example, and make sure they all work. 

For the version using the cut rule, it doesn't terminate on either of the two examples. However, if I manually change the order of the DecideList to the order that I know works (from the proof we did by hand), it does work. This could mean either that the proover isn't efficient enough using cut rule, or that something gets stuck in an infinite loop if it doesn't immediately find the right order. 


   Fail: (20) check([1], [x(a), and(not(x(a)), x(b)), and(not(x(a)), not(x(b))), and(x(a), not(x(b))), and(x(a), x(b))], foc(x(b))) ? creep
   Redo: (28) lists:member(not(x(a)), [not(x(b)), not(x(a)), and(not(x(a)), x(b)), and(not(x(a)), not(x(b))), and(x(a), not(x(...))), and(x(...), x(...))]) ? creep
   Fail: (28) lists:member(not(x(a)), [not(x(b)), not(x(a)), and(not(x(a)), x(b)), and(not(x(a)), not(x(b))), and(x(a), not(x(...))), and(x(...), x(...))]) ? creep
   Redo: (27) check([], [not(x(b)), not(x(a)), and(not(x(a)), x(b)), and(not(x(a)), not(x(b))), and(x(a), not(x(b))), and(x(a), x(b))], foc(x(a))) ? creep

This is part of the trace right after the choosing clause 3 (not(a)^b) from decideList fails (or should) because foc(b) fails. I don't see why in the next line, however, it winds up with foc(a) and seems to be jumping to an entirely different branch in the code...

One problem seems to be that the proover is not getting back to the initial decide after a cut (where it decides on a clause from the decidelist to focus on), to decide on one of the other options (what is necessary). However I'm not sure if this is because it is in some infinite loop or because there are just many wrong branches it must exhaust before backtracking to that level. 

* Made-up example:
1 -3 -7 0 0  
2 -3 7 0 0   
3 -1 -2 0 0  
4 -1 2 0 0  
5 1 3 0 0  
6 -1 0 3 4 0  
7 3 0 6 5 0  
8 -3 0 1 2 0  
9 0 8 7 0  

I confirmed it by making a corresponding DIMACs file and testing it. This is indeed unsatisfiable.

Independently of the cut, the theorem works on the proover: 
or(and(not(x(1)),not(x(3))),or(and(x(1),not(x(2))),or(and(x(1),x(2)),or(and(x(3),x(7)),and(x(3),not(x(7)))))))

It also works with the addition of the chains and using the cut rule.

I think I'll look on one of the random generators because it is very inefficient to create unsat problems by hand.

* The updated version of the cut now works with our example from trace's Readme, and from the SAT competition example. However, not with one of the benchmark problems, pigeonhole.

## Bugs and improvements 
It might be a good idea to start timing and comparing execution: https://coderwall.com/p/laduzw/how-to-measure-execution-time-in-swi-prolog 

* I can optimize for efficiency and hopefully solve problems that are currently not terminating in a reasonable amount of time later; however, I really need to find what's going on in the cases where the checker terminates and gives the wrong answer.   
 * A couple of ways I'll go about this: implement more helpful debugging messages (turns out this is actually only useful in very small problems, otherwise printing out the whole 'formula' is often more confusing) 
*  Create more relatively small examples in the hopes of replicating the issue (so far it's only occurred in problems too large to really go through and check the logic)   
*  Could the assumption that we only need to decide on -1 once each branch be wrong? Even if it is, that's not what's causing the current problem. I made another program where -1 can be decided on more than once and it still failed on the same examples, so I can eliminate that issue. 
* I should also create some examples to test for false positives, currently I have only one test case for this. (Note: I've had some luck just changing one variable, or index, in one chain, and assuming this has a high probability of making the logic invalid. But it would be better to use more robust examples that I am certain are invalid.)
* Fortunately I found the bug that caused incorrect "false" response when expecting true! It was a small problem in the python code, in fact, that mostly only applied to larger inputs. Now the checker either returns True when it should, or doesn't terminate. 
