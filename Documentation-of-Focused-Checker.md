With the chains, the syntax of the checker has become involved enough that I think noting my syntax as it evolves would be helpful. Especially the first parameter of check(cert(...),_,_), the cert() part can take on several different forms so I'll try to keep track of what form it should have in each part of the program. 

# List Version
* certRight(StoreDex,chains(ChainList)): right-branched cert consists of StoreDex which is a list of indexes (though after the initial storing phase it will contain only one index), the head of which will be the index of the next formula stored. 
* chains([chain(Index,DecideList,Cut),chain(...),...]): this part of the certRight is fairly obvious. index is an integer, decideList is a list, and Cut is a single formula. 
* certLeft(DL): DL should always be a list of indexes. 
* Cert: the one case where the cert could be left or right is the unfk OR rule; in this case Cert is the parameter and obviously encompasses both options. 
* store(SL,NL). Here SL is a list tuples: (index,formula) and NL is simply a list of negative atoms. In formulas where neither the SL or NL are consulted or updated, the parameter is simply called SL (this should change for better readability). In initial queries it is entered store([],[]). Note: atoms in NL cannot be decided on. This seems intuitively non problematic, but I might need to justify this at some point as it's not an element of the original focused calculus rules.



# Assert Version