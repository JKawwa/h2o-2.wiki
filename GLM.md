# THIS PAGE IS OBSOLETE

##Description
Compute generalized linear model with penalized maximum likelihood. Penalties include the lasso (L1 penalty), ridge regression (L2 penalty) or elastic net penalty (combination of L1 and L2) penalties. The penalty function is defined as follows: 

P(&beta;) = 0.5*(1 - &alpha;)*||&beta;||<sub>2</sub><sup>2</sup> + &alpha;*||&beta;||<sub>1</sub>

By setting &alpha; to 0, we get ridge regression, setting it to 1 gets us lasso. 

### Logistic regression
Logistic regression is invoked via GLM by supplying family=binomial. For family=binomial, response variable has to be within range <0,1> or user has to supply a predicate (currently comparison to a number) turning the column into boolean (0,1).  

##Usage
To run logistic/linear regression either go to http://CLOUD_IP:API_PORT/GLM or launch directly via REST API, and supply all the arguments.
### Arguments
* **Key** _(required)_ <br/> 
Key of the .hex data to run regression on.
* **Y** _(required)_ <br/> 
Column id / name of the response variable, if you run logistic regression it's values either must be from <0,1> range or you have to supply case predicate (currently comparison to a number) turning the column into boolean (0,1).
* **X** _(optional,**default:**all the non-constant columns except the one selected as response variable.)_ <br/>  Set of columns used as regressors. Regressor columns must not be constant. Constant columns will be ignored. Values from columns marked as enumeration are expanded into a boolean vector having a single 1 for the particular value and the rest 0s. (Assume column with values from {red,green,blue}: red will be encoded as 1,0,0 green will be 0,1,0 and blue will be 0,0,1.).
* **family** _(optional, **default:**gaussian.)_<br/> GLM family. Currently one of "gaussian","binomial",poisson"
* **link** _(optional, **default:**family default.)_ <br/>Link function to be used.
* **lambda** _(optional, **default:** 1e-5)_ <br/> Penalty argument
* **alpha** _(optional, **default:** 0.5)_ <br/> Distribution of the penalty between L1 and L2 penalty. 
* **Beta epsilon** _(optional, **default:** 1e-4)_ <br/> Precision of the vector of coefficients. Computation stops when the maximal difference between two beta vectors is below than Beta epsilon.
* **Max iter** _(optional, **default:**50)_<br/>Number of maximum iterations. 
* **Weight** _(optional, only used with the case predicate, **default:** 1)_ <br/>All rows for which the predicate is true will be weighted by weight. Weight=1 is neutral. Weight = 0.5 treats negative examples as twice more important than positive ones. Weight = 2.0 does the opposite.
* **Case mode** _(optional, only used with family=binomial, **default:**none for boolean columns, gt (>) for non-booleans)_ - Predicate selection, available is none (not used), lt (<) lte (<=), eq (=), gte (>=) and gt(>). <br/>
* **Case** _(optional, only used with family=binomial, **default:** mean of the response variable column.)_ <br/>
Value to be used with the predicate. Must be within range of response variable column. 
* **Thresholds** _(optional, only used with family=binomial, **default:** 0.0,0.01,0.02,...,1.0)_ <br/>
Only used with famly=binomial. Specifies a vector if decision thresholds for binomial validation (used for computation of confusion matrices and AUC coefficient). 
* **Num cross validation folds** _(optional, **default:**10)_ <br/> Number of folds to be computed for cross-validation. 0 or 1 means no cross validation. 

### Return value
Following variables are returned:
* **&beta;** - vector of model coefficients
* **Null Deviance** - deviance of the null model
* **Residual Deviance** - remaining deviance when using the model
* **AIC** - AIC coefficient

For binomial family, additional variables are returned:

* **AUC** _(Only for family=binomial)_- Area under ROC curve
* **Best threshold** - The threshold from the given range which gave the best results
* **Confusion Matrix** - Confusion matrix calculated for the best threshold. 
Each model can be validated on several datasets (and/or crossvalidated). All validations are attached to the model and returned as a result.

### JSON Result format
Return JSON object with following structure:
* **key** - key of the training dataset
* **h2o** - cloud identifier
* **GLModel** - object containing the resulting model (described below)

GLMModel json format:
* **column_names**: Array of column names of the regressors(&beta;).
* **coefficients**: Dictionary containing model coefficients indexed by column name ( + Intercept)
* **time**: computation time
* **LSMParams**: Object containing parameters related to Least square solver.
* **GLMPArams**: Object containing glm parameters.

#### Example json output
`{"key":"prostate.hex","h2o":"/192.168.1.11:54321","GLMModel":{"time":2,"isDone":true,"dataset":"prostate.hex","column_names":["AGE","RACE","DPROS","DCAPS","PSA","VOL","GLEASON","CAPSULE"],"model_key":"__GLMModel_653a0df4-65f7-47f4-a82e-2aaaa2941d7e","coefficients":{"AGE":-0.001868637366809671,"RACE":-0.0827355953084243,"DPROS":0.09249568475744215,"DCAPS":0.0975537236187248,"PSA":0.0037003790618739007,"VOL":-0.002006248653544448,"GLEASON":0.14639170477169133,"Intercept":-0.6620744781564479},"LSMParams":{"lambda":1.0E-5,"alpha":1.0},"GLMParams":{"family":"gaussian","link":"identity","betaEps":1.0E-4,"maxIter":50},"iterations":1,"validations":[{"dataset":"prostate.hex","nrows":380,"dof":371.0,"resDev":65.36472280349977,"nullDev":91.39736842105282,"auc":0.0,"err":65.36472280349977}]},"response":{"status":"done","h2o":"tomasnykodym","node":"/192.168.1.11:54321","time":8}`

### Examples
Here are a few simple examples:
#### family=gaussian, LASSO       
`http://localhost:54323/GLM.html?key=prostate.hex&y=CAPSULE&family=gaussian&lambda=1.0E-5&alpha=1.0&beta_epsilon=1.0E-4&max_iter=50&num_cross_validation_folds=1`

#### family=binomial, ridge regression
`http://localhost:54323/GLM.html?key=prostate.hex&y=CAPSULE&family=binomial&lambda=1.0E-5&alpha=0&beta_epsilon=1.0E-4&max_iter=50&num_cross_validation_folds=1`

#### JSON
The same commands can be used with GLM.json?Key=data.key&Y=Converted to get the JSON output of the model.
`http://localhost:54323/GLM.json?key=prostate.hex&y=CAPSULE&family=binomial&lambda=1.0E-5&alpha=0&beta_epsilon=1.0E-4&max_iter=50&num_cross_validation_folds=1`

<h2 id="Details">Details</h2>
### Maximum Likelihood Solver
Maximum likelihood problem is solved by iteratively generating penalized least square problems using previous solution to generate next LSM problem. Each LSM instance is solved either by ADMM or generalized gradient solver. For further details see [glmnet](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=6&cad=rja&ved=0CF0QFjAF&url=http%3A%2F%2Fwww.jstatsoft.org%2Fv33%2Fi01%2Fpaper&ei=LfISUeyzNoHoiQLvgIGICA&usg=AFQjCNEHiTrirITAlESPVPCAh83ht4xLzg&sig2=6LdFj4W_EdqLt-XzlQS6fQ&bvm=bv.42080656,d.cGE) and [ADMM](https://www.google.com/url?sa=t&rct=j&q=&esrc=s&source=web&cd=3&cad=rja&ved=0CEsQFjAC&url=http%3A%2F%2Fwww.stanford.edu%2F~boyd%2Fpapers%2Fpdf%2Fadmm_slides.pdf&ei=XPISUcLJG4_oiALyv4DYCQ&usg=AFQjCNFnpVi9cmHBRP7GZNfghaBC-CU93g&sig2=8mMkJh6jk9SVEfLRUkHaew&bvm=bv.42080656,d.cGE)

### Logistic Regression Validation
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
point in the ROC for threshold= _t_ :<BR/>
`[16,5]`<BR/>
`[5,16]`<BR/>

There are 42 rows in this hypothetical dataset and all are included in
the aggregated matrix, however each row in the final CM is decided by
the cross validation model which did not include this row in its
training set.