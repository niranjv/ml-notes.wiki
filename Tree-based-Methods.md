# Overview
* Used for both classification & regression
* Segment covariate space into numerous simple regions; Predict response/class for a new data point by taking average value of training data points for the region to which the new data point belongs.
* Basic tree-based methods are simple but don't perform as well as other supervised learning methods, so need to do `bagging`, `boosting`, `random forests`, etc., which use an ensemble of trees to create a consensus prediction. This usually results in much higher accuracy but less interpretability.

