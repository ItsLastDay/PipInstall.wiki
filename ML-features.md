## Machine learning features we could use:
 - meta-information about review: author name, number of reviews by the same author, described product, distribution of votes for the same thing, ...;
 - number of adjectives, pairs of adjective+noun, ... other POS-related ideas;
 - bag of words representation of review (maybe look at only top-100);
 - uni- and bigram representations of review;
 - number of first-person\second-person words (can we do it using pymorphy?);
 - number of synonym words inside the review;
 - number of subjective/objective terms;
 - mean length of word;
 - number of spelling mistakes;
 - number of contradistinction words ("а", "но", ",");
 - number of exclamation marks, smileys, ...
 - number of CAPS words;
 - do we have an answer from shop;
 - length of review (normalized? square of normalized?).

For some features we could use syntactic analysis. Search here:
 - https://github.com/OpenCorpora/opencorpora
 - https://github.com/irokez/Pyrus/