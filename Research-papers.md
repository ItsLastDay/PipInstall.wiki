1. [Subjectivity Classification using Machine Learning Techniques
for Mining Feature-Opinion Pairs from Web Opinion Sources](https://arxiv.org/ftp/arxiv/papers/1312/1312.6962.pdf)

Subjectivity is used as a feature in one spam review research paper. 

2. [Survey of review spam detection using machine learning techniques](https://journalofbigdata.springeropen.com/articles/10.1186/s40537-015-0029-9)

Interesting ideas:
 - we can use "co-training" (semi-supervised learning): make a dataset of labeled data + big chunk of unlabeled data. Train two classifiers
with distinct features (e.g. review-oriented and user-oriented) on labeled data. Make them predict unlabeled data.
Look at samples that are most certainly (judging by probability of both classifiers) paid/unpaid. Add such
samples to labeled dataset. Rinse and repeat;
 - there were only three classifiers that proved to be performing: SVM, Naive Bayes, Logistic Regression. Other
classifiers, ensembles and ideas (like Bagging and Boosting) were not researched (or maybe they proved to be weak?);
 - synthetic review spam is different from "real-world" review spam;
 - there are two main feature types: review-centric and reviewer-centric.

Has a comparison of previous work related to review spam classification:
![](https://cloud.githubusercontent.com/assets/6823298/19943682/8154393c-a149-11e6-9e84-38ac73658e33.png)
3. [Learning to Identify Review Spam](https://vk.com/doc47856872_438655184?hash=0c271df4fd9627c8d7&dl=c8d2bcd8b6bee07f84)