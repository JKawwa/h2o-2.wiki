So you start by running clean instance of H2O. Make sure it is on localhost:54321. If it will be somewhere else, you might change the server you connect to using:

     h2o.SERVER = "newServer:port"

in R console.

You then must source the H2O.R file, on my machine, I do the following:

     source('~/devel/0xdata/hexbase/R/H2O.R')

Now you can run the commands. First import the dataset covtype. You can either load it using the webpage, or you can use the h2o.importFile, which is R function for convenience - it is IMPORT, not a put file so the file you are importing must be on the server computer - if that is different from the pc you are running R from. Do use absolute paths - again, they are decoded by the server, not the client:

       h2o.importFile("covtype","/home/peta/covtype")

Returns the sum of 12th column:

       h2o(sum(covtype[12]))

Inspects covtype, returns numrows, and columns information

       h2o.inspect(covtype)

returns 100 lines from line 100 of covtype

       h2o(slice(covtype,100,100))

filters only those rows where 12th column is 1

      h2o.filter(covtype, covtype[12] == 1)

calculates the binomial glm and returns the result in a list (we will format it better in the future)

      h2o.glm(covtype, Y = 12, family=binomial)

This filters all rows where 6th covtype column is smaller than the mean of that column.

      h2o.filter(covtype, covtype[6] < mean(covtype[6]))

To show we can do also basic arithmetics:

      h2o(covtype[1] + covtype[2] * 4 + max(covtype[6]) * covtype[1] + 7 - covtype[3])

And you wanted to see the log function and force the result to be not a vector, but a single column dataframe:

     h2o(log(covtype[1]))