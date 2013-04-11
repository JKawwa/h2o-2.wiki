Here is your data:
[Airline Dataset](http://stat-computing.org/dataexpo/2009/the-data.html)
The data comes originally from RITA where it is described in detail. You can download the data there, or from the bzipped csv files listed below. These files have derivable variables removed, are packaged in yearly chunks and have been more heavily compressed than the originals.

Here's what the data looks like:
```
Year,Month,DayofMonth,DayOfWeek,DepTime,CRSDepTime,ArrTime,CRSArrTime,UniqueCarrier,FlightNum,TailNum,ActualElapsedTime,CRSElapsedTime,AirTime,ArrDelay,DepDelay,Origin,Dest,Distance,TaxiIn,TaxiOut,Cancelled,CancellationCode,Diverted,CarrierDelay,WeatherDelay,NASDelay,SecurityDelay,LateAircraftDelay
2008,1,3,4,2003,1955,2211,2225,WN,335,N712SW,128,150,116,-14,8,IAD,TPA,810,4,8,0,,0,NA,NA,NA,NA,NA
2008,1,3,4,754,735,1002,1000,WN,3231,N772SW,128,145,113,2,19,IAD,TPA,810,5,10,0,,0,NA,NA,NA,NA,NA
2008,1,3,4,628,620,804,750,WN,448,N428WN,96,90,76,14,8,IND,BWI,515,3,17,0,,0,NA,NA,NA,NA,NA
2008,1,3,4,926,930,1054,1100,WN,1746,N612SW,88,90,78,-6,-4,IND,BWI,515,3,7,0,,0,NA,NA,NA,NA,NA
2008,1,3,4,1829,1755,1959,1925,WN,3920,N464WN,90,90,77,34,34,IND,BWI,515,3,10,0,,0,2,0,0,0,32
2008,1,3,4,1940,1915,2121,2110,WN,378,N726SW,101,115,87,11,25,IND,JAX,688,4,10,0,,0,NA,NA,NA,NA,NA
2008,1,3,4,1937,1830,2037,1940,WN,509,N763SW,240,250,230,57,67,IND,LAS,1591,3,7,0,,0,10,0,0,0,47
2008,1,3,4,1039,1040,1132,1150,WN,535,N428WN,233,250,219,-18,-1,IND,LAS,1591,7,7,0,,0,NA,NA,NA,NA,NA
2008,1,3,4,617,615,652,650,WN,11,N689SW,95,95,70,2,2,IND,MCI,451,6,19,0,,0,NA,NA,NA,NA,NA
2008,1,3,4,1620,1620,1639,1655,WN,810,N648SW,79,95,70,-16,0,IND,MCI,451,3,6,0,,0,NA,NA,NA,NA,NA
2008,1,3,4,706,700,916,915,WN,100,N690SW,130,135,106,1,6,IND,MCO,828,5,19,0,,0,NA,NA,NA,NA,NA
2008,1,3,4,1644,1510,1845,1725,WN,1333,N334SW,121,135,107,80,94,IND,MCO,828,6,8,0,,0,8,0,0,0,72
2008,1,3,4,1426,1430,1426,1425,WN,829,N476WN,60,55,39,1,-4,IND,MDW,162,9,12,0,,0,NA,NA,NA,NA,NA
2008,1,3,4,715,715,720,710,WN,1016,N765SW,65,55,37,10,0,IND,MDW,162,7,21,0,,0,NA,NA,NA,NA,NA
2008,1,3,4,1702,1700,1651,1655,WN,1827,N420WN,49,55,35,-4,2,IND,MDW,162,4,10,0,,0,NA,NA,NA,NA,NA
2008,1,3,4,1029,1020,1021,1010,WN,2272,N263WN,52,50,37,11,9,IND,MDW,162,6,9,0,,0,NA,NA,NA,NA,NA
2008,1,3,4,1452,1425,1640,1625,WN,675,N286WN,228,240,213,15,27,IND,PHX,1489,7,8,0,,0,3,0,0,0,12
2008,1,3,4,754,745,940,955,WN,1144,N778SW,226,250,205,-15,9,IND,PHX,1489,5,16,0,,0,NA,NA,NA,NA,NA
2008,1,3,4,1323,1255,1526,1510,WN,4,N674AA,123,135,110,16,28,IND,TPA,838,4,9,0,,0,0,0,0,0,16
2008,1,3,4,1416,1325,1512,1435,WN,54,N643SW,56,70,49,37,51,ISP,BWI,220,2,5,0,,0,12,0,0,0,25
2008,1,3,4,706,705,807,810,WN,68,N497WN,61,65,51,-3,1,ISP,BWI,220,3,7,0,,0,NA,NA,NA,NA,NA
2008,1,3,4,1657,1625,1754,1735,WN,623,N724SW,57,70,47,19,32,ISP,BWI,220,5,5,0,,0,7,0,0,0,12
2008,1,3,4,1900,1840,1956,1950,WN,717,N786SW,56,70,49,6,20,ISP,BWI,220,2,5,0,,0,NA,NA,NA,NA,NA
2008,1,3,4,1039,1030,1133,1140,WN,1244,N714CB,54,70,47,-7,9,ISP,BWI,220,2,5,0,,0,NA,NA,NA,NA,NA
2008,1,3,4,801,800,902,910,WN,2101,N222WN,61,70,53,-8,1,ISP,BWI,220,3,5,0,,0,NA,NA,NA,NA,NA
2008,1,3,4,1520,1455,1619,1605,WN,2553,N394SW,59,70,50,14,25,ISP,BWI,220,2,7,0,,0,NA,NA,NA,NA,NA
2008,1,3,4,1422,1255,1657,1610,WN,188,N215WN,155,195,143,47,87,ISP,FLL,1093,6,6,0,,0,40,0,0,0,7
2008,1,3,4,1954,1925,2239,2235,WN,1754,N243WN,165,190,155,4,29,ISP,FLL,1093,3,7,0,,0,NA,NA,NA,NA,NA
2008,1,3,4,636,635,921,945,WN,2275,N454WN,165,190,147,-24,1,ISP,FLL,1093,5,13,0,,0,NA,NA,NA,NA,NA
2008,1,3,4,734,730,958,1020,WN,550,N712SW,324,350,314,-22,4,ISP,LAS,2283,2,8,0,,0,NA,NA,NA,NA,NA
2008,1,3,4,2107,1945,2334,2230,WN,362,N798SW,147,165,134,64,82,ISP,MCO,972,6,7,0,,0,5,0,0,0,59
```

You can also play with the following data sets. You can download your data to your local machine, VM, HDFS, S3, ...
 
Airlines all years 1987-2008:      
https://s3.amazonaws.com/h2o-airlines-unpacked/allyears.csv (12 GB)

Or if you want something bigger here is the 10x version:   
https://s3.amazonaws.com/h2o-airlines-unpacked/allyears_10.csv    (120 GB)

Or if you want to play with something smaller collection of 2000 rows from all years airline data set. For this example we will be using this this data set:  
https://s3.amazonaws.com/h2o-airlines-unpacked/allyears2k.csv      (4.5 MB)

##GLM Model
Now that you have your data, lets use H2O to run GLM on your data and make some predictions! In this example we will use H2O to put together a model to predict if a flight will arrive on time. Look at the "IsArrDelayed" column/category, we will use the data we have to predict this column using GLM (Generalized Linear Model). First off, what is GLM? Some call it logistic regression, others call it logit regression. GLM functions work better if you know something about the distribution of the variables. By definition, "In statistics, the generalized linear model (GLM) is a flexible generalization of ordinary linear regression that allows for response variables that have other than a normal distribution. The GLM generalizes linear regression by allowing the linear model to be related to the response variable via a link function and by allowing the magnitude of the variance of each measurement to be a function of its predicted value." ([Wikipedia > GLM] (http://en.wikipedia.org/wiki/Generalized_linear_model)) In short, its a good algorithm for predicting stuff. You can also get more info on [The H2O GLM and its arguments here](https://github.com/0xdata/h2o/wiki/GLM).

Lets start H2O by following the simplified instructions below to get a model on our data in less than 5 minutes to predict if your flight arrival will be delayed or not. If you want more detail on multiple options like starting an H2O cluster, launching with HDFS or S3 check out this wiki link: [Start H2O from the command line](https://github.com/0xdata/h2o/wiki/How-To-Start-H2O)

1. Open your command line and run the H2O Jar: ```Java -jar h2o-*.jar```
2. Paste the H2O URL in your browser and your on the H2O home page. It should look something like:  ```http://192.168.1.76:54321```
3. _Upload your data_: Once H2O is running on your browser, click on the ```Data -> Upload``` to upload your data set
4. _Parse_: Once your data is uploaded you will get a look at a sample of your data. Verify that your data has headers then submit to be parsed.
5. Once your data is parsed you will see the .hex file in a spread sheet which will point out the size along with number of rows and columns. Review the your data to decide what category/column you would like to predict and which to not include in model.
6. _Choose your algorithm and build models_: at the top ofthe page you will have 4 choices for modeling. For this case pick ```GLM``` and begin at the H2O request GLM page
7. ```Y``` - _What you want to predict_: First pick your ```Y``` which is the category/column that you want to predict. In this case we are using "IsArrDelayed" as our ```Y``` to predict if the arrival of a flight would be delayed.
8. ```X```- _What you want to ignore_:  Next pick the categories/columns you want H2O to ignore in its analysis, ```X```. In this case we want to look for the things that are not available to a traveler for more than 24 hours in advance of buying a ticket so they can predict "is my flight going to be delayed?". 
We want to ignore "ActualElapsedTime", "ArrDelay", "DepDelay", "Canceled", "Diverted", "IsDepDelayed". Why? Well, "ActualElapsedTime", "Canceled", and "Diverted" we would not know. And with "ArrDelay", "DepDelay", and "IsDepDelayed", H2O can use the data in these categories to make an exact prediction (AUC =.99999). Math is smart! "CancelationCode" is defaulted to be ignored by H2O since it has a lot of NAs.
9. _Pick your_ ```Family```: In this case we are picking Binomial since our answer is 0 or 1, delayed or on time. 
10. ```Link```: In this example we pick logit (logit regression) since its a boolean logical 0 or 1 which is due to us picking binomial.
11. _Alpha and Lamda_: H2O defaults to a small Alpha (.5) and a large Lambda. This is so that the coefficients that are bad predictors go to zero so you can find a subset of columns that are your best predictors. Basically, it makes your model generalize better.
12. _Folds_: how many folds of cross validation? Run 10 since its not a big data set and the performance is reasonable. For a small data set you can essentially set the number of folds to the number or rows to get more cross validation which typically isn't useful beyond 10 or so for large data sets. 
12. Run GLM by clicking ```Submit```.

Once your on H2O and run GLM on your data set, here is what it should look like (you can delete the .html in the URL to see the JSON script):

http://166.78.60.210:54321/GLM.html?key=allyears2k.hex&y=IsDepDelayed&x=0%2C1%2C2%2C3%2C5%2C6%2C7%2C8%2C9%2C12%2C14%2C16%2C17%2C18%2C23%2C29&family=binomial&link=logit&lambda=1.0E-5&alpha=0.5&weight=1.0&case_mode=%3D&case=1.0&n_folds=1&expert_settings=0


###Review Your Model 
You can see how long it took for H2O to run your model, your coefficients, and your AUC. Once you study the coefficients you can see which affect your accuracy. When looking at the coefficients for which ones matter, look at the "normalized coefficients" - which are scaled to the same level.  Otherwise columns with large values (such as e.g. 5000 miles traveled) look "more important" than columns with small values (such as 0 or 1 for SFO or not-SFO). In this case for example, Dest.SFO has a coefficient of ~0.37708 which is quite high and means that when your destination is SFO your chances of a delayed arrival flight are higher. If you live in the SF Bay Area, you are aware of this as I am sure you have experienced multiple weather delays due to fog while landing into SFO. Same with Dest.SEA (~0.50905)and Origin.ATL (~0.74377). I personally was delayed multiple times flying out of Atlanta (ATL).