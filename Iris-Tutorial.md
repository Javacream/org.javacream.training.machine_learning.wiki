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

* split input and output
  * `x <- dataset[,1:4]`
  * `y <- dataset[,5]`

* boxplot for each attribute on one image
  * `par(mfrow=c(1,4))`
  * `for(i in 1:4) {`
  *   `boxplot(x[,i], main=names(iris)[i])`
  * `}`

* barplot for class breakdown
  * `plot(y)`
  * `scatterplot matrix`
  * `featurePlot(x=x, y=y, plot="ellipse")`
* box and whisker plots for each attribute
  * `featurePlot(x=x, y=y, plot="box")`
* density plots for each attribute by class value
  * `scales <- list(x=list(relation="free"), y=list(relation="free"))`
  * `featurePlot(x=x, y=y, plot="density", scales=scales)`

* Run algorithms using 10-fold cross validation
  * `control <- trainControl(method="cv", number=10)`
  * `metric <- "Accuracy"`

* Algorithms
 * a) linear algorithms
    * `set.seed(7)`
    * `fit.lda <- train(Species~., data=dataset, method="lda", metric=metric, trControl=control)`
  * b) nonlinear algorithms
    * CART (Classification And Regression Trees)
      * `set.seed(7)`
      * `fit.cart <- train(Species~., data=dataset, method="rpart", metric=metric, trControl=control)`
    *  kNN (k-nearest neighbors)
      * `set.seed(7)`
      * `fit.knn <- train(Species~., data=dataset, method="knn", metric=metric, trControl=control)`
*  c) advanced algorithms
    *  SVM (Support vector machine)
      * `set.seed(7)`
      * `fit.svm <- train(Species~., data=dataset, method="svmRadial", metric=metric, trControl=control)`
    * Random Forest ()
      * `set.seed(7)`
      * `fit.rf <- train(Species~., data=dataset, method="rf", metric=metric, trControl=control)`
* summarize accuracy of models
  * `results <- resamples(list(lda=fit.lda, cart=fit.cart, knn=fit.knn, svm=fit.svm, rf=fit.rf))`
  * `summary(results)`
* compare accuracy of models
  * `dotplot(results)`
* summarize Best Model
  * `print(fit.lda)`
* estimate skill of LDA on the validation dataset
  * `predictions <- predict(fit.lda, validation)`
  * `confusionMatrix(predictions, validation$Species)`
