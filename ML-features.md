## Machine learning features we could use:

Mike:
 - number of first-person\second-person words (can we do it using pymorphy?);
 - number of subjective/objective terms;
 - meta-information about review: author name, number of reviews by the same author, described product, distribution of votes for the same thing, ...;



Boris:
 - length of review (normalized? square of normalized?)
 - number of CAPS words;
 - number of contradistinction words ("а", "но", ",");
 - uni- and bigram representations of review;
 - number of adjectives, pairs of adjective+noun, ... other POS-related ideas;

Lesya:
 - do we have an answer from shop;
 - number of exclamation marks, smileys, ...
 - mean length of word;
 - number of synonym words inside the review;
 - bag of words representation of review (maybe look at only top-100);

Misha:
 - number of spelling mistakes;


For some features we could use syntactic analysis. Search here:
 - https://github.com/OpenCorpora/opencorpora
 - https://github.com/irokez/Pyrus/