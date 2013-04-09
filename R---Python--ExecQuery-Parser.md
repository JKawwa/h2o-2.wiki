# Extensions to the JSON/REST to support R and Python
R and Python use the JSON/REST api to interact with H2O. This interface is also available through the H2O browser at 

http://192.168.1.173:55313/Exec?Expr=()

The Expression box can be filled with expressions to operate on keys. It will create urls like:

http://192.168.1.173:55313/Exec?Expr=min(|28589c4dd0-1ca5-4588-83c6-0c7d8669e23b.hex|,1)

Although H2O creates default key names with numbers at the beginning, they are not legal key names, but can be escaped by surrounding the key name with | (vertical bar). Preferably, like most language variable names, the keys should be named starting with a letter.

# Expressions available from web interface

First the expressions supported: Basic operators +, -, * and / are supported on single columns. Parentheses are supported. Single column selection via number [] and via name (frame$colName) is supported in R-like fashion. Relational operators ==, != , <, >, <=, >= are supported on vectors. Booleans are encoded as 0 == false, 1 == true, but anything other than 0 is understood as true.

Inline if (ternary operator) is also supported in the form cond ? ifTrue : ifFalse. If cond is scalar then either ifTrue or ifFalse is returned. If cond is vector, then a new vector is returned with as many rows as cond and elements from ifTrue, or ifFalse based on the cond's value. 

Assignment operators to keys are also supported, = and both <- and -> assignments from R are available. 

Functions, too, are supported. You can call them in R/Python way with named arguments. They may have optional arguments too. The following functions are supported:

* **min**(src) - returns min value from the given column
* **max**(src) - returns max value from the given column
* **sum**(src) - returns sum of the given column
* **mean**(src) - returns the mean of the given column
* **filter**(srcFrame,bitVect) - filters the given value (multiple cols possible) by given bit vector (single column)
* **slice**(srcFrame,start,count=<to the end>) - slices the given value (multiple cols possible), from start row (inclusive), includes count rows. If count is omitted, includes all rows till the end of the value.  
* **randomBitVector**(size,selected) - create a size long vector with "selected" 1's, and the remainder 0's.
* **randomFilter**(srcFrame,rows,seed) - randomly selects rows elements from the given value (multiple columns are possible). Seed is required.
* **log**(src) - returns the log2 of a given column
* **colSwap**(source,col,newCol) - returns a new dataset that looks exactly as source dataset, with the column col (column index, or string literal, !NOT! identifier) is replaced with the column specified in the newCol argument. Example: colSwap(covtype,2,cars$cylinders).

* **makeEnum**(vector) - returns a new column that is the enumeration of the given column. Essentially reparses the column's double values to enumerize them. Please note that this takes awfully long time if the input column contains a lot of distinctive values!!

For replacing a column with boolean -

* colSwap(all.hex,34,(all.hex[34] == 0 ? 0 : 1)
* **randomFilter**(srcFrame,rows,seed) - randomly selects rows elements from the given value (multiple columns are possible). Seed is required.
For allstate data
* b=colSwap(claim.hex,34,makeEnum(claim.hex[34] == 0 ? 0 : 1))
Log Transformation of Claims Column
* e=colSwap(claim.hex,34,makeEnum(claim.hex[34] <10 ? 0 : (claim.hex[34] <100 ? 1 : (claim.hex[34] <1000 ? 2 : 3))))

* # R interop

The R interop has been changed recently. Strings and R expressions are accepted in most situations, but I would strongly suggest to use strings (quoted) for anything more complicated than a keyname as certain operators (notably the assignment operator) will be always evaluated by R so they will cause an error. 

**h2o**(expr) executes the given expression on the server and returns the result. 

**h2o.put**(keyName, vector) stores the given R vector (ONLY vectors at this point) to the cloud under the given keyname.

**h2o.get**(keyName) returns the given H2O value formatted to a R data frame, or a simple vector if there is only one column in the response.

**h2o.importFile**(keyname, absPath) imports the file local to the server - THIS IS NOT A PUTFILE, but IMPORT! Also parses the file. The keyname is the name of the parsed key.

**h2o.inspect**(keyname) inspects the given element

**h2o.remove**(keyname) deletes the given key from store. 

**h2o.slice**(key, start, length) is a shorthand for h2o("slice(key,start,length") as slice is also a function. 

**h2o.filter**(key, bitvect) is a shorthand for h2o("filter,key, bitvect)") 

**h2o.glm**(...) calls GLM - untested as I do not know that much about GLM proper. 

Add functions have comments in them which should make it obvious how to use the other arguments. In default they connect to server localhost:54321. Can be changed by the h2o.SERVER variable.
 

Work in progress. All functions (not that many) are in H2O.R. At the moment, you can exec expressions on h2o cloud using function h2o(expr) where expr is string. 

You can import R vectors to h2o using h2o.put(key,vect), get H2O datasets to R (be warned large values take HUGE amounts of time) using h2o.put.

There are few other functions as well. 

# Python Interop

Even more work in progress, is more intregrated than R so that the values / keys are real python objects. All is in H2O python package under our py directory. This is even more so work in progress and the code is your best guide at the moment as it might and will change frequently. 

First you create a new connection using h2o.Cloud() constructor. 

This then has the well known methods put and get (same functionality for python lists and dicts) and the connection itself is callable which acts as exec expression. 
 



