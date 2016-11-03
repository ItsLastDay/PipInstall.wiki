## Machine learning features we could use:

Mike:
 - number of first-person/second-person words ([implementation](https://github.com/ItsLastDay/PipInstall/blob/master/test_model/feature_extractors/feature_firstperson.py));
 - number of subjective/objective terms (not implemented, because in the referred paper they used separate classifier to check subjectiveness);


Boris:
 - length of review (sum of lengths of Mystem-lemmatized words, [implementation](https://github.com/ItsLastDay/PipInstall/blob/master/test_model/feature_extractors/feature_length_of_review.py)) 
 - number of CAPS words ([implementation](https://github.com/ItsLastDay/PipInstall/blob/master/test_model/feature_extractors/feature_caps_words.py));
 - number of contradistinction words ("а", "но", ",") ([implementation](https://github.com/ItsLastDay/PipInstall/blob/master/test_model/feature_extractors/feature_contradistinctive_particles.py));
 - uni- and bigram representations of review ([implementation](https://github.com/ItsLastDay/PipInstall/blob/master/test_model/feature_extractors/feature_unigrams_bigrams.py));
 - number of adjectives, pairs of adjective+noun, ... other POS-related ideas (using MyStem,
[implementation](https://github.com/ItsLastDay/PipInstall/blob/master/test_model/feature_extractors/feature_parts_of_speech.py));

Lesya:
 - do we have an answer from shop (difficult to implement, because Y.Market API seem not to give answers from shops);
 - number of exclamation marks, smileys, ... ([implementation](https://github.com/ItsLastDay/PipInstall/blob/master/test_model/feature_extractors/feature_number_exclamation.py))
 - mean length of word (words are normalized using Mystem [implementation](https://github.com/ItsLastDay/PipInstall/blob/master/test_model/feature_extractors/feature_mean_len_word.py));
 - number of synonym words inside the review ([implementation](https://github.com/ItsLastDay/PipInstall/blob/master/test_model/feature_extractors/feature_synonim.py) uses synonym dictionary from Internet);
 - meta-information about review: author name, number of reviews by the same author, described product, distribution of votes for the same thing, ... ([implemented](https://github.com/ItsLastDay/PipInstall/blob/master/test_model/feature_extractors/feature_meta.py): author name, is anonymous, shop id, number of reviews by the same author);

Misha:
 - number of spelling mistakes ([implemented](https://github.com/ItsLastDay/PipInstall/blob/master/test_model/feature_extractors/feature_spelling.py) using [Enchant](http://pythonhosted.org/pyenchant/tutorial.html) library);
 - bag of words representation of review ([implemented](https://github.com/ItsLastDay/PipInstall/blob/master/test_model/feature_extractors/feature_words_vector.py) using sklearn and nltk);


For some features we could use syntactic analysis. Search here:
 - https://github.com/OpenCorpora/opencorpora
 - https://github.com/irokez/Pyrus/