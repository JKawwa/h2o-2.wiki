This page describes a standard use model for H2O.

###1 Install H2O
 [Install and Start the Product](https://github.com/0xdata/h2o/wiki/How-To-Start-H2O)
 see: https://github.com/0xdata/h2o/wiki/How-To-Start-H2O
 
###2 Data - Ingest and Explore
  [Ingest Data into H2O](https://github.com/0xdata/h2o/wiki/How-to-Ingest-Data)
  Ingest, Parse and Inspect training dataset

  Ingest, Parse and Inspect Test Data

###3  Explore data.
    (R-like REPL)[https://github.com/0xdata/h2o/wiki/R---Python--ExecQuery-Parser]
###4 Munge Data to shape columns appropriately
   - Take the last column of AllState Training dataset and create a 0/1 on claims.
   - Take the last column (ClaimSize) and log breakdown 0-10 /10-100/ 
    For replacing a column with boolean -
    colSwap(all.hex,34,(all.hex[34] == 0 ? 0 : 1)
    For allstate data
    b=colSwap(claim.hex,34,makeEnum(claim.hex[34] == 0 ? 0 : 1)) Log Transformation of Claims Column
    e=colSwap(claim.hex,34,makeEnum(claim.hex[34] <10 ? 0 : (claim.hex[34] <100 ? 1 : (claim.hex[34] <1000 ? 2 : 3))))

   - [full command list] (https://github.com/0xdata/h2o/wiki/R---Python--ExecQuery-Parser)

###5 Model and Score - Classification
  Build RandomForest Model
  Default RF on AllState morphed dataset 100M, 1G, 2G - 50,100 Trees,
  Score RandomForest on Test Data

###6 Model and Score - Logistic Regression
  [Run GLM on Train Data] (https://github.com/0xdata/h2o/wiki/GLM)
  - Use family=binomial on all columns
  - Use norm=L1
  - Do 10-fold cross validation
  Score on Test Data

###7 Compare predictions to other tools (R)

Also see: https://github.com/0xdata/h2o/blob/master/docs/wp_glm_rf_anony.pdf
   