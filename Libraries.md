## Used libraries

### Text libraries

 - [Enchant](http://pythonhosted.org/pyenchant/tutorial.html) for spellchecking.
 Use this [trick](http://xn--80afqpaigicolm.xn--p1ai/python/python-proverka-orfografii-windows-linux-pyenchant/) to add russian language. MacOS works fine, Ubuntu has troubles;
 - [NLTK](http://www.nltk.org/) for minor utility features (like stopwords). Unfortunately, NLTK
 does not provide clever word- and sentence-tokenization for russian language (at least, we did not find it
 or it required 2Gb+ hard drive);
 - [pymystem3](https://github.com/Digsolab/pymystem3), which is a wrapper around [Mystem](https://tech.yandex.ru/mystem/). Useful for POS tagging and lemmatization;
 - some [synonym dictionary](https://github.com/ItsLastDay/PipInstall/blob/master/test_model/syn_dict.txt).

### Machine learning libraries
 - [sklearn](http://scikit-learn.org/stable/index.html) - a swiss army knife of machine learning. Has dozens
of classifiers, metrics and helper functions;
 - [matplotlib](http://matplotlib.org/index.html) - useful for visualizing ML-related data.

## Tried to, but unused libraries
 - [Freeling](http://nlp.lsi.upc.edu/freeling/): supposed to solve many NLP problems, particularly for russian 
language. Has 3Gb+ requirements for hard drive + scary installation routine;
 - [pymorphy2](http://pymorphy2.readthedocs.io/en/latest/) - superseded by Mystem;
 - [pyrus](https://github.com/irokez/Pyrus/) and [opencorpora](https://github.com/OpenCorpora/opencorpora). We thought about employing syntactic analysis as a machine learning feature. And then we forgot why and how we could use it.
