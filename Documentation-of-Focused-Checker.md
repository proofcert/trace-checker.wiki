With the chains, the syntax of the checker has become involved enough that I think noting my syntax as it evolves would be helpful. Especially the first parameter of check(cert(...),_,_), the cert() part can take on several different forms so I'll try to keep track of what form it should have in each part of the program. 

# List Version
* leftCert
* rightCert
* in rules where nothing from chains, DL, or StoreDex is necessary, I refer to the variable as Cert. 
* Storelist: [(Index,Formula),(),()...]. There may be multiple formulas with Index=-1, but other indexes are unique.



# Assert Version