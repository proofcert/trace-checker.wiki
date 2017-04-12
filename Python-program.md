# Transforming a trace format file into prolog code

This program treats clauses, literals, and traces as objects, but I have a version that just puts everything in a list of lists as well... Will consider later which is better.
At the moment the .toProlog() method only works for original clauses, I'm not yet sure how derived clauses should be interpreted in prolog. 
Note: oops, the code format isn't going very well... in the mean time this code can be seen in workspace/pyparts/convert.py on my c9.

`from string import whitespace`

`#assert something about inFile and outfile `

`class Trace(object):`
    `def __init__(self,inF,outF):`
        `self.inF = inF`
        `self.clauseList = self.setClauseList()  `
        `self.plFile = outF`
        `self.toPrologList = self.clauseList`
       
    `def setClauseList(self):`
        `file = open(self.inF)`
        `clauseList = []`
        `for line in file:`
            `if line != '\n':`
                `clause = Clause(line)`
                `clauseList.append(clause)`
        `file.close()        `
        `return clauseList`
    
    `def getClauseList(self):`
        `return self.clauseList`
        
    `def __str__(self):`
        `toPrint = "Parsed clause list: \n"`
        `for element in self.clauseList:`
            `toPrint += ("\t"+str(element)+"\n")`
        `return toPrint`
        
    `def toProlog(self):`
        
        `if len(self.toPrologList) == 1:`
            `return self.toPrologList[0].toProlog()`
        `elif len(self.toPrologList) == 2:`
            `return 'and('+self.toPrologList[0].toProlog()+','+self.toPrologList[1].toProlog()+')'`
        `else:`
            `val = self.toPrologList.pop()`
            `vall = val.toProlog()`
            `restString = self.toProlog()`
            `return 'and('+vall+','+restString+')' `
    
    `def negate(self):`
        `pass`
    
`class Clause(object):`
    `def __init__(self,line):`
        `self.clause = self.digest(line)`
        `self.literals = self.clause[0]`
        `self.antecedents = self.clause[1]`
        `self.toPrologList = self.literals`
        
    
    `def __str__(self):`
        `toPrint = ""`
        `for lit in self.literals: `
            `toPrint += str(lit)+"  "`
        `toPrint += "|  "`
        `for element in self.antecedents:`
            `toPrint += str(element)+"  "`
        `return toPrint`
    `def original(self):`
        `return (not self.antecedents)`
    `def getLiterals(self):`
        `return self.literals`
    `def getAntecedents(self):`
        `return self.antecedents`
    `def digest(self,line): `
        `rawLiterals=line.split()`
        `rawLiterals.pop(0) #removing the thing that used to be index. more efficient to do this when it's still a string??`
        `literals=[]`
    
        `for element in rawLiterals:  #shouldn't be reached. just to avoid infinite  in case of bad input.`
            `if element == '0':`
                `startAntecedents = rawLiterals.index(element) + 1`
                `restList = rawLiterals[startAntecedents:]`
                `antecedents = addAntecedents(restList)`
                `return [literals,antecedents]`
            `else: #the literal is just a number`
                `literal = Lit(element)`
                `literals.append(literal)`
        `print("in process of getting literals in line '"+line+"', reached length before finding a 0.")`
                
    `def toProlog(self): #currently no case for when there are no literals a.k.a nothing can be described?`
        `if self.original(): #not a derived clause`
            `if len(self.toPrologList) == 1:`
                `return self.toPrologList[0].toProlog()`
            `elif len(self.toPrologList) == 2:`
                `return 'or('+self.toPrologList[0].toProlog()+','+self.toPrologList[1].toProlog()+')'`
            `else:`
                `val = self.toPrologList.pop()`
                `vall = val.toProlog()`
                `restString = self.toProlog()`
                `return 'or('+vall+','+restString+')'`
        `else: `
            `pass`
            `#haz algo distinto`
        
`class Lit(object):`
    `def __init__(self,string):`
        `self.number = string.strip("-")`
        `self.value = self.sign(string)`
        
    `def sign(self,string):`
        `if string[0] == "-":`
            `return False`
        `else:`
            `return True`
            
    `def negate(self):`
        `x = self.value`
        `print("current sign : "+str(self.value))`
        `newval = not x`
        `print("new sign: "+str(newval))`
        `self.value = newval`
    
    `def getNumber(self):`
        `return self.number`
    `def getValue(self):`
        `return self.value`
    
    `def __str__(self):`
        `if self.value:`
            `return self.number`
        `else:`
            `return "not("+self.number+")"`
    
    `def toProlog(self):`
        `if self.value:`
            `return 'x('+self.number+')'`
        `else: `
            `return 'not(x('+self.number+'))'`

`def addAntecedents(restList):`
    `antecedents=[]`
    `for element in restList: #this is an inexact measure that shouldn't be reached anyway. mostly to stop from going into infinite loop if something wrong `
        `if element == '0':`
            `return antecedents`
        `antecedents.append(int(element)-1)`
    `print("In getting antecedents in chain '"+str(restList)+"', exceeded line length without finding a 0.")`
