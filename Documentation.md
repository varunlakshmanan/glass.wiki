# Documentation 
## Installation
Include the contents of the `src` repository into your code for full functionality. 

## GlassRegressor 
### fit()
**`fit(self, x_train, y_train, x_test, y_test, timeout=5, max_in_ensemble=4)`**

_Returns the best possible **`VotingRegressor`** out of every potential combination of hyperoptimized regressors (16 regressors total: DecisionTreeRegressor, RandomForestRegressor, AdaBoostRegressor, BaggingRegressor, ExtraTreesRegressor, GradientBoostingRegressor, GaussianProcessRegressor, Lasso, PassiveAggressiveRegressor, Ridge, SGDRegressor, SVR, NuSVR, LinearSVR, KNeighborsRegressor, XGBRegressor, and LGBMRegressor)._

* `x_train` : Input features used during training, stored as Pandas `DataFrame`.
* `y_train` : Target column used during training, stored as Pandas `DataFrame`.
* `x_test` : Input features used during validation, stored as Pandas `DataFrame`.
* `y_test` : Target column used during validation, stored as Pandas `DataFrame`.
* `timeout` : Time (in seconds) allotted for each of the 16 regressors to hyperoptimize its parameters. Optional, default value of 5.
* `max_in_ensemble` : Maximum number of regressors that compose the returned `VotingRegressor`. Optional, default value of 4. The returned `VotingRegressor` can contain between 2 and `max_in_ensemble` regressors, inclusive.   

### predict()
**`predict(self, x_test)`**

_Predicts return regression target for `x_test`. Returns an **`ndarray`** with the same length as `x_train` and `y_train` in `fit()`._

* `x_test` : Input features that predictions will be returned on, stored as Pandas `DataFrame`.

### describe()
**`describe(self, x_test=None, y_test=None)`**

_If both optional parameters are passed in, prints the `VotingRegressor` AUC score on the predictions made from `x_test` as well as each individual regressor (and each regressor's parameters) that makes up the `VotingRegressor`. If both optional parameters are not passed in, prints only each individual regressor (and each regressor's parameters) that make up the `VotingRegressor`._

* `x_test` : Input features that predictions will be returned on, stored as Pandas `DataFrame`. Optional, default value of None.
* `y_test` : Target column of actual output used to calculate AUC score of prediction, stored as Pandas `DataFrame`. Optional, default value of None. 

## GlassClassifier
### fit()
**`fit(self, x_train, y_train, x_test, y_test, timeout=5, max_in_ensemble=4)`**

_Returns the best possible **`VotingClassifier`** out of every potential combination of hyperoptimized classifiers (21 classifiers total: DecisionTreeClassifier, RandomForestClassifier, AdaBoostClassifier, BaggingClassifier, ExtraTreesClassifier, GradientBoostingClassifier, GaussianProcessClassifier, LogisticRegression, PassiveAggressiveClassifier, RidgeClassifier, SGDClassifier, Perceptron, SVC, NuSVC, LinearSVC, KNeighborsClassifier, BernoulliNB, GaussianNB, LinearDiscriminantAnalysis, QuadraticDiscriminantAnalysis, XGBClassifier, and LGBMClassifier)._

* `x_train` : Input features used during training, stored as Pandas `DataFrame`.
* `y_train` : Target column used during training, stored as Pandas `DataFrame`.
* `x_test` : Input features used during validation, stored as Pandas `DataFrame`.
* `y_test` : Target column used during validation, stored as Pandas `DataFrame`.
* `timeout` : Time (in seconds) allotted for each of the 21 classifiers to hyperoptimize its parameters. Optional, default value of 5.
* `max_in_ensemble` : Maximum number of classifiers that compose the returned `VotingClassifier`. Optional, default value of 4. The returned `VotingClassifier` can contain between 2 and `max_in_ensemble` classifiers, inclusive.   

### predict()
**`predict(self, x_test)`**

_Predicts return regression target for `x_test`. Returns an **`ndarray`** with the same length as `x_train` and `y_train` in `fit()`._

* `x_test` : Input features that predictions will be returned on, stored as Pandas `DataFrame`.

### describe()
**`describe(self, x_test=None, y_test=None)`**

_If both optional parameters are passed in, prints the `VotingClassifier` AUC score on the predictions made from `x_test` as well as each individual classifier (and each classifier's parameters) that makes up the `VotingClassifier`. If both optional parameters are not passed in, prints only each individual classifier (and each classifier's parameters) that make up the `VotingClassifier`._

* `x_test` : Input features that predictions will be returned on, stored as Pandas `DataFrame`. Optional, default value of None.
* `y_test` : Target column of actual output used to calculate AUC score of prediction, stored as Pandas `DataFrame`. Optional, default value of None.
