# Resources 
Pfenning's [Lecture Notes on Focusing](http://www.cs.cmu.edu/~fp/courses/oregon-m10/04-focusing.pdf)  
This [paper](http://www.itu.dk/people/ngue/pub/csl11.pdf) is only relevant to what I'm doing in sections 2 and 3, but seeing the same concepts and rules restating with slightly different syntax and explanation helps me wrap my brain around it.  
Miller's [slides](http://www.lix.polytechnique.fr/~dale/pisa14/lecture4.pdf)


## Confusion
I'm beginning to understand backtracking so much more! 

Currently the checker works with the help of a trace, with theorems that aren't nested (that is, it can prove [-a&-b, a&-b, -a&b, a^b] by itself or with the help of the trace, but only when the formulas are already broken down like that. It could not prove  (-a&-b) || (a&-b) || (-a&b) || (a^b). 

 The problem is how something asserted/retracted isn't automatically undone as the query backtracks. My algorithm is currently at a point where it's backtracking too far for one set of sample problems (the nested ones), causing them to fail -- but changing where it backtracks to then causes the other set of problems to fail. I'm sure there's a way around this, and I'm currently working on it. 

To do: 
translate and test checker on some larger traces (this should work as it is now, if I can find a trace that doesn't derive more than 2 literals at once -- otherwise it would need to be expressed as nested, I think);  
fix this problem with the backtracking