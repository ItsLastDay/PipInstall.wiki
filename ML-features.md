## Machine learning features we could use:
 - meta-information about review: author name, number of reviews by the same author, described product, distribution of votes for the same thing, ...;
 - number of adjectives, pairs of adjective+noun, ... other POS-related ideas;
 - bag of words representation of review;
 - uni- and bigram representations of review;
 - number of first-person\second-person words (can we do it using pymorphy?);
 - number of synonym words inside the review;
 - number of subjective/objective terms;
 - length of review (normalized? square of normalized?).

For some features we could use syntactic analysis. Search here:
 - https://github.com/OpenCorpora/opencorpora
 - https://github.com/irokez/Pyrus/