Welcome to the San-Francisco-Crime-Classification wiki!  I will be using this wiki to describe my research process for the related Kaggle competition.  My hope is that it evolves into an R tutorial and can stand on its own as reproducible research.  Unless otherwise specified, the following code snippets are from R.

The data I used for this project is from SF OpenData, which I downloaded from Kaggle.com.

    train <- read.csv("train.csv")

Now, get to work.

#Exploratory Data Analysis

##What is the most common crime in San Francisco?

    which.max(summary(train$Category))

    LARCENY/THEFT 
               17

##What does this data look like on a map?

Ooops, looks like there are some outliers in the Latitude variable that need to get taken care of first.

    > summary(train$Y)
       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      37.71   37.75   37.78   37.77   37.78   90.00 
    
    > trainClean <- train[which(train$Y!=90),]
    
    > summary(trainClean$Y)
       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
      37.71   37.75   37.78   37.77   37.78   37.82 

![](https://github.com/billzichos/San-Francisco-Crime-Classification/blob/master/BWLatLongScatter.png)

Great, so I can plot the X/Y coordinates and it sort of resembles San Fran.  However, this does not tell us much.  In keeping with the geographic-based analysis...

    g <- ggplot(trainClean, aes(X,Y))
    g + geom_point(alpha = 1/20) + facet_wrap( ~ Category, nrow = 8, ncol = 5)

![](https://github.com/billzichos/San-Francisco-Crime-Classification/blob/master/CrimeMapByCategory.png)

From this, I can tell which crimes are occurring most frequently and less frequently.  I can pick out pockets of the least amount of crime, but I still do not feel like I have learned anything that would allow me to predict/classify a crime with any kind of accuracy.  However, I have yet to explore the time component.