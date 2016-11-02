# Possible work on improving accuracy

 - find bugs in our feature extraction algorithms;
 - perform common ML tricks (boosting, bagging, ensembles, ...);
 - use visualization data to find what's wrong with our features. Example for `features_meta.py`, green dots are good reviews, red dots are paid reviews:
![](https://cloud.githubusercontent.com/assets/6823298/19944797/488ebe60-a14e-11e6-8aec-70b0a80dc8b7.png)
 - implement handmade ad-hoc classifiers;
 - refine our dataset using "co-training" (see [research papers](https://github.com/ItsLastDay/PipInstall/wiki/Research-papers));
 - look at what reviews are wrongly considered paid by our best classifier, try to generalize.