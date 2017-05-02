With the chains, the syntax of the checker has become involved enough that I think noting my syntax as it evolves would be helpful. Especially the first parameter of check(cert(...),_,_), the cert() part can take on several different forms so I'll try to keep track of what form it should have in each part of the program. 

# List Version
* Cert object: cert([],chains([[Index,DL,Cut],[],...],SL,unfk([]))  
chains([]...) is a list of lists. Each list is a single chain, with three elements: the Index it can be stored at eventually, the decidelist (itself a list), and the cut formula. This version of cert(...) matches with the cut rule. 
* on the left branch, cert looks like: cert([],DL). [] means that there is no index to store things at, so the store rule stores formulas as (-1,Formula). In this form, cert(...) will not match with the cut rule because DL is a list of integers without the "chains" label. 
* alternatively, it may look like cert([StoreDex],DL) which is the same as above except when it matches with the store rule, the formula should be stored as (StoreDex, Formula).
* in rules where nothing from chains, DL, or StoreDex is necessary, I refer to the variable as Cert. 
* Storelist: [(Index,Formula),(),()...]. There may be multiple formulas with Index=-1, but other indexes are unique.



# Assert Version