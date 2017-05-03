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

Independently of the cut, the theorem works on the proover: 
or(and(not(x(1)),not(x(3))),or(and(x(1),not(x(2))),or(and(x(1),x(2)),or(and(x(3),x(7)),and(x(3),not(x(7)))))))

It also works with the addition of the chains and using the cut rule: [[6,[3,4],not(x(1))],[7,[6,5],x(3)],[8,[1,2],not(x(3))],[9,[8,9],false]]

However, I notice that if I change one of the literals in a derived clause to something that cannot be derived, the query still works. This makes sense, as of course the theorem is still true, is this the behavior we want? If there is a mistake made by the SAT solver but the end result is still correct, do we want to indicate there was a problem with the SAT solver?

## Bugs
* Setting empty list to an arbitrary variable (that makes the query succeed when it shouldn't)
check(cert([], []), [], unfk([x(a), not(x(b))|_7058])) ?   
   Call: (11) isPositive(x(a)) ?   
   Exit: (11) isPositive(x(a)) ?   
   Call: (11) check(cert([], []), [(-1, x(a))], **unfk([not(x(b))|_7058]))** ?  
   Call: (12) check(cert([], []), [(-1, not(x(b))),  (-1, x(a))],** unfk(_7058)**) ?    
             not(b) was the only thing in the list, so this should be unfk([])
   Exit: (12) check(cert([], []), [(-1, not(x(b))),  (-1, x(a))], **unfk([true|_7116])**) ?   
   Exit: (11) check(cert([], []), [(-1, x(a))], unfk([not(x(b)), true|_7116])) ?    

This is the method where this occurs:   
check(cert([I|Rest],DL), SL, unfk([Formula|Gamma])) :-  
    isPositive(Formula), check(cert(Rest,DL), [(I,Formula)|SL], unfk(Gamma)).

This is odd because I haven't had this behavior from prolog before. For reference, this is how the same call worked in a previous version:   

  Call: (10) check([], [], unfk([x(a), not(x(b))])) ?  
   Call: (11) isPositive(x(a)) ?  
   Exit: (11) isPositive(x(a)) ?  
   Call: (11) lists:append([x(a)], [], _7092) ?  
   Exit: (11) lists:append([x(a)], [], [x(a)]) ?  
   Call: (11) check([], [x(a)], unfk([not(x(b))])) ?  
   Call: (12) lists:append([not(x(b))], [x(a)], _7116) ?  
   Exit: (12) lists:append([not(x(b))], [x(a)], [not(x(b)), x(a)]) ?  
   Call: (12) check([], [not(x(b)), x(a)], **unfk([])**) ?   
And the method corresponding to this version:  check(DL,SL,unfk([not(x(P))|Gamma])) :-  
    append([not(x(P))],SL,SL1), check(DL,SL1,unfk(Gamma)).

Obviously there are some differences between the implementation of the two methods, but they seem to treat the list in the same way, so I don't see why one should get the appropriate empty list while the other sets it to a variable...

It's not some malfunction with the prolog interpreter either:   
?- assert(checking([a])).  
?- checking([X|Y]).  
X = a,  
Y = [].  
Therefore must be something weird about my code.

