Also see: [Using GLM REST-API](https://github.com/0xdata/h2o/blob/master/docs/using_glm_h2o_REST-API.pdf?raw=true)

GLM is generalized linear model implementation on h2o. Our implementation includes L1,L2 and elastic net (combination of L1 and L2) penalties and support for cross-validation.

## Logistic Regression
Logistic regression is invoked via GLM by supplying family=binomial. For family=binomial, response variable has to be within range <0,1> or user has to supply a predicate (currently comparison to a number) turning the column into boolean (0,1).  

### Validation
In addition to standard validation variables (residual deviance, AIC coefficient), binomial family validation contains evaluation of expected classification performance of the obtained model. For this purpose, we compute confusion matrices for different decision thresholds (typically 100 values from 0..1) and compute AUC (are under curve) coefficient. Each confusion matrix gives a point on ROC curve, which we use to compute AUC (area under curve) by summing areas of trapezoids defined by each neighboring pair of points.

The confusion matrix for the "best" decision threshold is also displayed. Currently, the metric for picking the best threshold is set to the  "false positive rate" + "false negative rate".

#### Cross Validation
For cross validation, we report validation of each of nfold individual models and also aggregated information based on all the models. 

In order to compute aggregated values, we add together confusion matrices from cross validation models for each threshold. Thus the resulting matrix includes all the rows from
the training set, however, each row is classified only by the model
which did not have it in its training set.

For example, assume we do a 3 fold cross validation,then for each
threshold _t_ we get 3 confusion matrices.

Let's assume you have these 3 matrices for some _t_:
<BR/>cm1:<BR/>
`[5,3]`<BR/>
`[2,4]`<BR/>
cm2: <BR/>
`[4,2]`<BR/>
`[2,6]`<BR/>
cm3:<BR/>
`[7,0]`<BR/>
`[1,6]`<BR/>

Then you add them up together to get aggregated cm which gives you a
point in the ROC for threshold=_t_:<BR/>
`[16,5]`<BR/>
`[5,16]`<BR/>

There are 42 rows in this hypothetical dataset and all are included in
the aggregated matrix, however each row in the final CM is decided by
the cross validation model which did not include this row in its
training set.

##Usage

To run logistic/linear regression via REST API, and supply following arguments:
         http://localhost:54321/GLM? 

         Key - (required) - key of the .hex data to run regression on
         Y - (required) - column id / name of the response variable, if you run logistic regression it's values currently MUST be from {0,1}

         X - (optional) - list of columns used as an input vector, either names or column indexes (or mixture of both), separated by ','. 
           Ranges can be provided by supplying two values separated by ':', 
           e.g. X=1:3,5:10 is equivalent to X=1,2,3,5,6,7,8,9,10. Default is all columns except for Y.

        -X - (optional) - negative X, these columns will be subtracted from the set of selected columns.
              Thus, selected columns = X \ -X. Default is empty set.

       family - (optional) - either "binomial" for logistic regression or "gaussian" for linear regression. 
                 Default is gaussian.

       xval - (optional) - cross validation factor. suply 10 for 10fold cross validation. 
                Default is 0 (no crossvalidation). Currently supported only for logistic regression.

      threshold - (optional) - decision threshold used for prediction error rate computation. 
                Only used by logistic regression. Default is 0.5.

      norm - (optional) - norm for regularized regression. Possible values "L1", "L2", "NONE". 
               Default is "NONE". If regularization is used, data will be REGULARIZED 
               (so that it has zero mean and unit variance.)

      lambda - (optional) - argument affecting the regularization, Default is 0.1.

      rho - (optional) - used only with L1. Enhanced Lagrangian parameter. Default is 1.0.

      alpha - (optional) - used only with L1. Over-relaxation parameter 
             (typical values for alpha are between 1.0 and 1.8). Default is 1.0.
### Examples
Here are a few simple examples:
#### family=binomial, LASSO
         http://localhost:54321/GLM?Key=140k_train_anonymised.hex&Y=Converted&norm=L1&family=binomial

#### family=gaussian, linear regression
         http://localhost:54321/GLM?Key=140k_train_anonymised.hex&Y=Converted&family=gaussian

#### L2 regularization, Linear Regression, lambda=1e-5
         http://localhost:54321/GLM?Key=140k_train_anonymised.hex&Y=Converted&family=gaussian&norm=L2&lambda=1e-5

#### 10-fold cross validation
         http://localhost:54321/GLM.json?Key=140k_train_anonymised.hex&Y=Converted&norm=L1&family=binomial&xval=10

#### JSON
    The same commands can be used with GLM.json?Key=data.key&Y=Converted to get the JSON output of the model.
      http://localhost:54321/GLM.json?Key=140k_train_anonymised.hex&Y=Converted&norm=L1&family=binomial&xval=10
Here's the full set of reference for the REST-API.

To run logistic/linear regression via REST API, and supply following arguments:
         http://localhost:54321/GLM? 

         Key - (required) - key of the .hex data to run regression on
         Y - (required) - column id / name of the response variable, if you run logistic regression it's values currently MUST be from {0,1}

         X - (optional) - list of columns used as an input vector, either names or column indexes (or mixture of both), separated by ','. 
           Ranges can be provided by supplying two values separated by ':', 
           e.g. X=1:3,5:10 is equivalent to X=1,2,3,5,6,7,8,9,10. Default is all columns except for Y.

        -X - (optional) - negative X, these columns will be subtracted from the set of selected columns.
              Thus, selected columns = X \ -X. Default is empty set.

       family - (optional) - either "binomial" for logistic regression or "gaussian" for linear regression. 
                 Default is gaussian.

       xval - (optional) - cross validation factor. suply 10 for 10fold cross validation. 
                Default is 0 (no crossvalidation). Currently supported only for logistic regression.

      threshold - (optional) - decision threshold used for prediction error rate computation. 
                Only used by logistic regression. Default is 0.5.

      norm - (optional) - norm for regularized regression. Possible values "L1", "L2", "NONE". 
               Default is "NONE". If regularization is used, data will be REGULARIZED 
               (so that it has zero mean and unit variance.)

      lambda - (optional) - argument affecting the regularization, Default is 0.1.

      rho - (optional) - used only with L1. Enhanced Lagrangian parameter. Default is 1.0.

      alpha - (optional) - used only with L1. Over-relaxation parameter 
             (typical values for alpha are between 1.0 and 1.8). Default is 1.0.

example URLs:

http://127.0.0.1:54321/GLM?Key=____prostate.hex&X=6,3&Y=1&family=binomial 
runs logistic regression using columns # 6 and #3 as X vector and column # 1 as response variable

http://127.0.0.1:54321/GLM?Key=____prostate.hex&Y=CAPSULE&family=binomial&xval=10&threshold=0.4
All the columns are used for regression, except for Y (CAPSULE). 10 fold crossvalidation will be produced using decision threhsold 0.4.