* load iris
  * `data("iris")`
* rename dataset
  * `dataset <- iris`
* create training set
  * `validation_index <- createDataPartition(dataset$Species, p=0.80, list=FALSE)`
* create validation set
  * `validation <- dataset[-validation_index,]`
* set rest of data as dataset
  * `dataset <- dataset[validation_index,]`
* dimensions of dataset
  * `dim(dataset)`
* list types for each attribute
  * `sapply(dataset, class)`
* take a peek at the first 5 rows of the data
  * `head(dataset)`
* list the levels for the class
  * `levels(dataset$Species)`
* summarize the class distribution
  * `percentage <- prop.table(table(dataset$Species)) * 100`
  * `cbind(freq=table(dataset$Species), percentage=percentage)`
* summarize attribute distributions
  * `summary(dataset)`

# split input and output
x <- dataset[,1:4]
y <- dataset[,5]
* split input and output
  * x <- dataset[,1:4]
  * y <- dataset[,5]
* boxplot for each attribute on one image
  * par(mfrow=c(1,4))
  * for(i in 1:4) {
  * boxplot(x[,i], main=names(iris)[i])
  * }
* barplot for class breakdown
  * plot(y)
* scatterplot matrix
  * featurePlot(x=x, y=y, plot="ellipse")
* box and whisker plots for each attribute
  * featurePlot(x=x, y=y, plot="box")
* density plots for each attribute by class value
  * scales <- list(x=list(relation="free"), y=list(relation="free"))
  * featurePlot(x=x, y=y, plot="density", scales=scales)

# Run algorithms using 10-fold cross validation
control <- trainControl(method="cv", number=10)
metric <- "Accuracy"
* Run algorithms using 10-fold cross validation
  * control <- trainControl(method="cv", number=10)
  * metric <- "Accuracy"