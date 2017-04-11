### Resources:
* This paper as a starting point: <https://web.cs.wpi.edu/~guttman/cs521_website/deduction.pdf>
* Slides from [these](https://ocw.mit.edu/courses/electrical-engineering-and-computer-science/6-825-techniques-in-artificial-intelligence-sma-5504-fall-2002/lecture-notes/) lecture slides from an AI course at MIT, which includes several lectures on the topic of logic and proof searching. 
--  this was helpful because it explained thoroughly the syntax that other sources assume you know already. 
* [Video Lectures] (https://www.cs.uoregon.edu/research/summerschool/summer12/curriculum.html) from an Oregon University summer course. I think the 4 on proof theory will be most relevant, but they're all pretty interesting. 
* This short online [tutorial](http://logitext.mit.edu/tutorial) helps think about the sequent calculus. I found it once I already understood the formulas mostly, but anyone just starting out I encourage to check it out. 
* Tips on prolog efficiency: http://ai.vub.ac.be/~ydehauwe/decl_prog/papers/EfficientProlog.pdf 

### Challenges/Steps:
* Still having some trouble conceptualizing recursion in prolog. I'll try implementing a list reversal algorithm to help me understand it better. 
``rev([],L) :- print('reached base case'), nl, print(L). %end case? ``
``rev([L|Rest],NL) :- append([NL],[L],New), rev(Rest,New), print(New).``

``testrev([First|[]],[First]). %end case is there's only one element in the list, returns that element.``
``testrev([First|Rest],[Algo]) :- testrev([Rest],[Algo|First]).``

``rev1([],[L], print([L]). %end case? ``
``rev1([L|Rest],[NL]) :- rev([Rest],[NL|L]).``

``one([L1|Rest],New) :- append(Rest,[L1],New).``

``reve([A|[]],B) :- append(B,[A],New), print('reversed: '), print(New).``
``reve([Head|Tail],B) :- ``
    ``append(B, [Head], New), ``
    ``reve(Tail,New).``

Here are some of my approaches so far; none work. testrev and rev1 I now know don't work because I hadn't fully understood that [Head|Tail] notation treats Head as an object and Tail as a list. The others I'm still working on to see why they don't work.
In the mean time this exercise helped me get the hang of lists much better than before!



### Questions for next time: 
* [here](https://www.youtube.com/watch?v=nw0JAF79gYI), will I need to understand the up and down arrows and what they imply? 
    + Yes, the up and down arrows are a way to reduce the proof space and are similar, as far as I can see, to the idea of [focusing](http://www.lix.polytechnique.fr/Labo/Dale.Miller/papers/tcs09fixed.pdf) 
* setting milestones for subsequent steps?
    + Yes, we should discuss it next time. In principal, once you have a working theorem prover, we need to start paying attention to the trace format.
* question about formula on page 8
    + Which formula is it?
* should I understand the [cut](http://www.cs.brandeis.edu/~cs112/2006-cs112/docs/Girard-SequentsChapter.pdf) rule?
    + Yes, the cut rule is essential to what we try to obtain.
* do we mind that the select\3 method is nondeterministic when there are multiple instances of elem? 
    + If you use select to ND choose a formula to work on, then yes, since we do not care which one to process and using select will duplicate the search space, in case of failure. It would be best to tackle the first, non-atomic, formula while taking care of covering all formulas once.
* don't fully understand what's going on with trace of a basic query for the theorem proover
    + We should look at it next time



* Finally works, but it's very inefficient. Now, I need to create a bunch more tests and also make it more efficient. 
Here's the code currently: 

`%axiom`
`difcheck(Gamma,Delta) :- `
    `member(atom(P),Gamma),`
    `member(atom(P),Delta).`
    
`difcheck(Gamma,Delta) :- member(false,Gamma).`

`%disjunction`
`difcheck(Gamma,Delta) :-`
    `select(or(A,B),Delta,Delta1),`
    `append(Delta1,[A,B],NewDelta), %this doesn't really need to be append, I could attach both at the beginning possibly`
    `difcheck(Gamma,NewDelta).`
    
`difcheck(Gamma,Delta) :-`
    `select(or(A,B),Gamma,Gamma1),`
    `difcheck([A|Gamma1],Delta),`
    `difcheck([B|Gamma1],Delta).`
    

`%conjunction    `
`difcheck(Gamma,Delta) :-`
    `select(and(A,B),Gamma,Gamma1),`
    `append(Gamma1,[A,B],NewGamma),`
    `difcheck(NewGamma,Delta).`
    
`difcheck(Gamma,Delta) :-`
    `select(and(A,B),Delta,Delta1),`
    `difcheck(Gamma,[A|Delta1]),`
    `difcheck(Gamma,[B|Delta1]).`
 
`%if   -- this isn't the rule they define `
`difcheck(Gamma,Delta) :-`
    `select(ifthen(A,B),Delta,Delta1),`
    `difcheck([A|Gamma],[B|Delta1]).`

`difcheck(Gamma,Delta) :-`
    `select(ifthen(A,B),Gamma,Gamma1),`
    `difcheck(Gamma1,[A|Delta]),`
    `difcheck([B|Gamma1],Delta).`
   
### Testing 
The following tests work: 

`test1 :- difcheck([and(x(a),x(b))],[x(c),or(x(a),x(b))]). %true`
`test2 :- difcheck([x(a),x(b),Delta],[and(x(a),x(b)),Delta]). %true`

`test3 :- difcheck([and(x(a),x(b))],[and(x(b),x(a))]). %true`
`test4 :- difcheck([or(x(a),x(b))],[or(x(b),x(a))]). %true`

`test5 :- difcheck([or(x(a),x(b))],[x(a),x(b)]). %should be true`
`test6 :- difcheck([or(x(a),x(b))],[and(x(a),x(b))]). %should be false `
`test7 :- difcheck([ifthen(x(a),x(b)),x(b)],[x(a)]). %should be false`
`test8 :- difcheck([x(a),ifthen(x(a),x(b))],[x(b)]). %true`
`test9 :- difcheck([ifthen(ifthen(x(a),x(b)),x(a))],[x(a)]). %true`
`test10 :- difcheck([],[ifthen(ifthen(ifthen(x(a),false),false),x(a))]). %true`
`test11 :- difcheck([],[ifthen(ifthen(ifthen(ifthen(x(a),x(b)),x(b)),x(b)),ifthen(x(a),x(b)))]). %true`
`test12 :- difcheck([],[x(something)]). %false`
`test13 :- difcheck([x(one)],[and(x(a),x(one))]). %false`
`test14 :- difcheck([ifthen(x(a),false)],[x(a)]). %false`

### Optimizing
Yesterday I realized I'd been misinterpreting 'atom' the whole time - I thought it was a function we defined arbitrarily, when in fact it is a prolog keyword. Based on this misunderstanding I had substituted x for atom to save myself the typing; once I realized my mistake I went through and fixed the code accordingly, however my tests initially worked and now don't... until I can figure out why, I guess I'll stick with my weird x function to identify atoms.
This is the problem: 

` Call: (11) difcheck([a, b], [b]) ? creep`
   `Call: (12) lists:member(atom(_906), [a, b]) ? creep`
   `Fail: (12) lists:member(atom(_906), [a, b]) ? creep`

Ah, figured it out - the base case needs to be called like so: 

`difcheck(Gamma,Delta) :- `
    `member(P,Gamma),`
    `member(P,Delta),`
    `atom(P).`

## Somewhat more efficient version, using a separate list for positive atoms (still passes all tests): 
(note: fixed some errors, added more tests and added the not rules from [this](http://logitext.mit.edu/tutorial) page)
Question to decide later (applies to assert version as well): more efficient to have multiple rules for moving atoms to Positives/asserting the atom, vs. moving a nonatomic formula to Delta? Or to move all atomic and nonatomic clauses to delta and rely solely on the one rule that then moves atoms from delta to positives? 
`%start`
`difcheck(Gamma,Delta) :- `
    `append(Gamma,[0],GammaWithStop), `
    `difcheck(GammaWithStop,Delta,[]).`

`%axiom`
`difcheck(Gamma,Delta,Positives) :- `
    `member(x(P),Gamma),`
    `member(x(P),Positives).`
    
`difcheck(Gamma,Delta,Positives) :- member(false,Gamma).`

`%moving formulas that are already atoms from Delta to positives  `
`difcheck(Gamma,[x(P)|Delta],Positives) :- `
    `append(Positives,[x(P)],NewPositives),`
    `difcheck(Gamma,Delta,NewPositives).`

`%moving negative formulas  %was this supposed to be just for atoms though?`
`difcheck(Gamma,[not(P)|Delta],Positives) :- difcheck([P|Gamma],Delta,Positives).  `

`difcheck([not(P)|Gamma],Delta,Positives) :- difcheck(Gamma,[P|Delta],Positives).`


`%disjunction`

`difcheck(Gamma,[or(x(A),x(B))|Delta],Positives) :-`
    `append(Positives,[x(A),x(B)],NewPositives), `
    `difcheck(Gamma,Delta,NewPositives).`
`difcheck(Gamma,[or(A,B)|Delta],Positives) :- %the case where one of A/B is atomic but not the other is covered by moving   `
    `append(Delta,[A,B],NewDelta),  %atoms to Positives above. but would be more efficient to have more rules?  `
    `difcheck(Gamma,NewDelta,Positives).`
    

`difcheck([or(A,B)|Gamma],Delta,Positives) :-`
    `append([A],Gamma,Gamma1),`
    `append([B],Gamma,Gamma2),`
    `difcheck(Gamma1,Delta,Positives),`
    `difcheck(Gamma2,Delta,Positives).`


`%conjunction    `
`difcheck([and(A,B)|Gamma],Delta,Positives) :-`
    `append([A,B],Gamma,NewGamma),`
    `difcheck(NewGamma,Delta,Positives).`

`difcheck(Gamma,[and(x(A),x(B))|Delta],Positives) :-`
    `append(Positives,[x(A)],Positives1),`
    `append(Positives,[x(B)],Positives2),`
    `difcheck(Gamma,Delta,Positives1),`
    `difcheck(Gamma,Delta,Positives2).  `
`difcheck(Gamma,[and(A,B)|Delta],Positives) :-`
    `append(Delta,[A],Delta1),`
    `append(Delta,[B],Delta2),`
    `difcheck(Gamma,Delta1,Positives),`
    `difcheck(Gamma,Delta2,Positives).`

 
`%if   `
`%also changed it so that nonAtomic formulas get added to beginning of Gamma to avoid premature termination cause of 0`
`%the rules that append atomic formulas to positives have to come before the equiv rules that append nonatomic formulas to delta`

`difcheck(Gamma,[ifthen(A,x(B))|Delta],Positives) :-`
    `append([A],Gamma,NewGamma), `
    `append(Positives,[x(B)],NewPositives),`
    `difcheck(NewGamma,Delta,NewPositives).`  
`difcheck(Gamma,[ifthen(A,B)|Delta],Positives) :-`
    `append([A],Gamma,NewGamma), `
    `append(Delta,[B],NewDelta),`
    `difcheck(NewGamma,NewDelta,Positives).`
    
`difcheck([ifthen(x(A),B)|Gamma],Delta,Positives) :-`
    `append(Positives,[x(A)],NewPositives), `
    `append([B],Gamma,NewGamma),`
    `difcheck(Gamma,Delta,NewPositives),`
    `difcheck(NewGamma,Delta,Positives).`  
`difcheck([ifthen(A,B)|Gamma],Delta,Positives) :-`
    `append(Delta,[A],NewDelta), `
    `append([B],Gamma,NewGamma),`
    `difcheck(Gamma,NewDelta,Positives),`
    `difcheck(NewGamma,Delta,Positives).`
    
`%moving atomic formulas from head of Gamma to end. NEEDS A STOP`

`difcheck([0|Gamma],Delta,Positives) :- `
    `!, fail.`
`%this stop now requires anything appended to Gamma to be added at the head.`

`difcheck([x(P)|Gamma],Delta,Positives) :-`
    `append(Gamma,[x(P)],NewGamma),`
    `difcheck(NewGamma,Delta,Positives).    `
    
`%se necesita un 'no'`

`moveIfAtom([x(Head)|Rest],Result) :- `
    `append(Rest,[x(Head)],Result). %misinterpreted the atom thing this whole time! `

`main :- test1, test2, test22, test3, test4, test44, test5, test8, test9, test10, test11.`

`test1 :- difcheck([and(x(a),x(b))],[x(c),or(x(a),x(b))]). %true`  
`test2 :- difcheck([x(a),x(b)],[and(x(a),x(b))]). %true`  
`test22 :- difcheck([x(p),x(a),x(b)],[x(q),and(x(a),x(b))]). %same as above but w irrelevant atoms`  
`test3 :- difcheck([and(x(a),x(b))],[and(x(b),x(a))]). %true`  
`test4 :- difcheck([or(x(a),x(b))],[or(x(b),x(a))]). %true`  
`test44 :- difcheck([or(and(x(a),x(b)),x(a))],[or(x(a),and((x(a),x(b))))]).`  

`test5 :- difcheck([or(x(a),x(b))],[x(a),x(b)]). %should be true`  
`test6 :- difcheck([or(x(a),x(b))],[and(x(a),x(b))]). %should be false `  
`test7 :- difcheck([ifthen(x(a),x(b)),x(b)],[x(a)]). %should be false`  
`test8 :- difcheck([x(a),ifthen(x(a),x(b))],[x(b)]). %true`  
`test9 :- difcheck([ifthen(ifthen(x(a),x(b)),x(a))],[x(a)]). %true`  
`test10 :- difcheck([],[ifthen(ifthen(ifthen(x(a),false),false),x(a))]). %true`  
`test11 :- difcheck([],[ifthen(ifthen(ifthen(ifthen(x(a),x(b)),x(b)),x(b)),ifthen(x(a),x(b)))]). %true`  
`test12 :- difcheck([],[x(something)]). %false`  
`test13 :- difcheck([x(one)],[and(x(a),x(one))]). %false`  
`test14 :- difcheck([ifthen(x(a),false)],[x(a)]). %false`  


`notRules :- difcheck([],[]).`  
`deMorgan1 :- difcheck([not(and(x(a),x(b)))],[or(not(x(a)),not(x(b)))]).`  
`deMorgan11 :- difcheck([or(not(x(a)),not(x(b)))],[not(and(x(a),x(b)))]).`  
`deMorgan2 :-  difcheck([not(or(x(a),x(b)))],[and(not(x(a)),not(x(b)))]).`  
`deMorgan3 :- difcheck([ifthen(x(a),x(b))],[or(not(x(a)),x(b))]).`  
`deMorgan4 :- difcheck([not(ifthen(x(a),x(b)))],[or(x(a),not(x(b)))]).`  





## Soon to come: the same concept, implemented using Prolog's dynamic database instead of a separate list. 
    