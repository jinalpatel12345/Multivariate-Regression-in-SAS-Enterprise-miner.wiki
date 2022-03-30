Welcome to the Multivariate-Regression-in-SAS-Enterprise-miner wiki!

**File used:** Boston.csv

![image](https://user-images.githubusercontent.com/50104405/160931992-c1098e94-9241-42de-8e2f-3928fac74aab.png)


**File import node**

![image](https://user-images.githubusercontent.com/50104405/160932469-af20fd49-00ba-411b-8bbb-2c891d841adb.png)

Input Variables:

![image](https://user-images.githubusercontent.com/50104405/160932645-9c6d99d3-31ab-44a5-8f9f-fc2238b578d3.png)

Target variable is Medv

**Data Partition node**

![image](https://user-images.githubusercontent.com/50104405/160932851-6208b4e5-f1a3-4ee7-aec2-45649d9758d2.png)

Training set = 50%
Validation set = 40%
Test set = 10%

**Regression node**

![image](https://user-images.githubusercontent.com/50104405/160933069-6f038862-258b-4395-bff2-e361ab785e38.png)

Applied selection models:
* Forward Selection
* Backward Selection
* Stepwise Selection

