# Extensions to the JSON/REST to support R and Python
R and Python use the JSON/REST api to interact with H2O. This interface is also available through the H2O browser at 

UPDATE: Exec.html exists but currently always gets NPE
Exec or Exec.json returns json.

You can go to the console and type in the expressions also.

http://192.168.1.173:54321/Exec.json?expression=<expression>

The Expression box can be filled with expressions to operate on keys. It will create urls like the following.

Note the default hex key name may need to have the "|" escapes surrounding it (because of the "-" chars?)

http://192.168.1.173:54321/Exec.json?expression=min(|28589c4dd0-1ca5-4588-83c6-0c7u.hex|,1)

Old versions of H2O created default key names with numbers at the beginning, they are not legal key names for the Exec. They can be escaped by surrounding the key name with | (vertical bar). Preferably, like most language variable names, the keys should be named starting with a letter. But current versions of H2O should not create key names that start with numbers.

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
* **slice**(srcFrame,start,count<to the end>) - slices the given value (multiple cols possible), from start row (inclusive), includes count rows. If count is omitted, includes all rows till the end of the value.  
* **randomBitVector**(size,selected,seed) - create a size long vector with "selected" 1's, and the remainder 0's.
* **randomFilter**(srcFrame,rows,seed) - randomly selects rows elements from the given value (multiple columns are possible). Seed is required.
* **log**(src) - returns the log2 of a given column
* **colSwap**(source,col,newCol) - returns a new dataset that looks exactly as source dataset, with the column col (column index, or string literal, !NOT! identifier) is replaced with the column specified in the newCol argument. Example: colSwap(covtype,2,cars$cylinders).

* **factor**(vector) - returns a new column that is the enumeration of the given column. Essentially reparses the column's double values to enumerize them. Please note that this takes awfully long time if the input column contains a lot of distinctive values!!

For replacing a column with boolean -

* colSwap(all.hex,34,(all.hex[34] == 0 ? 0 : 1)
* **randomFilter**(srcFrame,rows,seed) - randomly selects rows elements from the given value (multiple columns are possible). Seed is required.
For allstate data
* b=colSwap(claim.hex,34,factor(claim.hex[34] == 0 ? 0 : 1))
Log Transformation of Claims Column
* e=colSwap(claim.hex,34,factor(claim.hex[34] <10 ? 0 : (claim.hex[34] <100 ? 1 : (claim.hex[34] <1000 ? 2 : 3))))

# Python Interop

Even more work in progress, is more intregrated than R so that the values / keys are real python objects. All is in H2O python package under our py directory. This is even more so work in progress and the code is your best guide at the moment as it might and will change frequently. 

First you create a new connection using h2o.Cloud() constructor. 

This then has the well known methods put and get (same functionality for python lists and dicts) and the connection itself is callable which acts as exec expression. 
 



