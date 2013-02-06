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
To run logistic/linear regression either go to http://CLOUD_IP:API_PORT/GLM or launch directly via REST API, and supply all the arguments.
### Arguments
* **Key** _(required)_ <br/> key of the .hex data to run regression on.
* **Y** _(required)_ <br/> - column id / name of the response variable, if you run logistic regression it's values either must be from <0,1> range or you have to supply case predicate (currently comparison to a number) turning the column into boolean (0,1).
* **X** _(optional)_ <br/>  Set of columns used as regressors. Regressor columns must not be constant. Constant columns will be ignored. Values from columns marked as enumeration are expanded into a boolean vector having a single 1 for the particular value and the rest 0s. (Assume column with values from {red,green,blue}: red will be encoded as 1,0,0 green will be 0,1,0 and blue will be 0,0,1.). **Default value:** all the non-constant columns except the one selected as response variable.
* **family** _(optional, **default:**gaussian.)_<br/> either "binomial" for logistic regression or "gaussian" for linear regression or "poisson". 
* **link**         - _(optional)_ <br/>link function to be used. **Default value**: family family default.
* **lambda**       - _(optional)_ <br/> penalty argument
* **alpha**        - _(optional, **default value:** 0.5)_ <br/> distribution of the penalty between L1 and L2 penalty. 
* **Beta epsilon** - _(optional)_ <br/> precision of the vector of coefficients. Computation stops when the maximal difference between two beta vectors is below than Beta epsilon. **Default value:** 1e-4
* **Max iter**     - _(optional)_ - Number of maximum iterations. <br/>**Default value:** 50
* **Weight**       - _(optional, only used with the case predicate.)_ - All rows for which the predicate is true will be weighted by weight. Weight=1 is neutral. Weight = 0.5 treats negative examples as twice more important than positive ones. Weight = 2.0 does the opposite. <br/>**Default value:** 1
* **Case mode**    - _(optional, only used with family=binomial.)_ - Predicate selection, available is none (not used), lt (<) lte (<=), eq (=), gte (>=) and gt(>). <br/>**Default value:** noen for boolean columns, gt (>) for non-booleans 
* **Case**        _(optional, only used with family=binomial.)_ - value to be used with the predicate. Must be within range of response variable column. **Default value:** mean of the response variable column.
* **Thresholds** - _(optional, only used with family=binomial)_ - Only used with famly=binomial. Specifies a vector if decision thresholds for binomial validation (used for computation of confusion matrices and AUC coefficient). **Default value:** 0.0,0.01,0.02,...,1.0
* **Num cross validation folds**                   _(optional)_ - Number of folds to be computed for cross-validation. 0 or 1 means no cross validation. <br/>**Default value:** 10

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

example URLs:

http://127.0.0.1:54321/GLM?Key=____prostate.hex&X=6,3&Y=1&family=binomial 
runs logistic regression using columns # 6 and #3 as X vector and column # 1 as response variable

http://127.0.0.1:54321/GLM?Key=____prostate.hex&Y=CAPSULE&family=binomial&xval=10&threshold=0.4
All the columns are used for regression, except for Y (CAPSULE). 10 fold crossvalidation will be produced using decision threhsold 0.4.