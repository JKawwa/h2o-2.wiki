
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