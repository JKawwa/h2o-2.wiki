Assuming you have pulled the h2o directory, cd into the h2o/R folder and type in the command line

     R CMD build h2o-package

This will create a tar.gz file, e.g. h2o_1.2.3.4567.tar.gz, which is the H2O R package. Open up R and in the console, type

    install.packages("Path/To/H2O/Package/h2o_1.2.3.4567.tar.gz", repos = NULL, type = "source")

This should install the R package. You only need to do this once, unless there is an update to h2o-package. To load the library, type library(h2o) in R. This must be done every time you start a new instance of R.

The current package documentation is located at (click View Raw)

    https://github.com/0xdata/h2o/blob/master/R/h2o-package/h2o_package.pdf 

and also in h2o/R/h2o-package/h2o_package.pdf. To view and run the available demos, type 

    demo(package = "h2o")
    demo(h2o.glm)
    demo(h2o.kmeans)
    demo(h2o.randomForest)