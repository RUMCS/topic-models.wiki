All our datasets will undergo a common processing comprised by the following steps:

![image](https://user-images.githubusercontent.com/12820300/47690022-c6306980-dbc2-11e8-8f76-abf6c121acb5.png)

1. Data Extraction. The text corpus used was the dba forum of StackExchange (https:
//dba.stackexchange.com). The dataset was extracted from https://archive.
org/download/stackexchange

2. Data Conversion. The file from the repository was in Extensible Markup Language
(XML) format and for performing the LDA inference we needed the data in Comma
Separated Value file (CSV) format; therefore, a Perl script for doing the conversion
was created: “xml2csv.pl” (see Appendix B.1). This script keeps the text for all the
questions but eliminates those answers that have less than three votes and were not
officially accepted as an answer (by the person who asked the question).

3. Data Cleansing. This step involved the following actions:
(a) Converting to lowercase all words.
(b) Removal of punctuation signs.
(c) Removing stopwords (i.e., most common words in English, such as “and”, “the”,
or “a”).
(d) Stemming applicable words (i.e., reducing words to their word stem, such as
“computers” and “computing” to “comput”).
(e) White-space char elimination.
(f) Removing terms which have tf-idf smaller than the median of all the tf-idf values.
I.e., we eliminate the terms with low “importance”.

4. LDA inference. Here is where the LDA is applied to the data. This processing is
particular to what our objective is. In our case, we have two types of processing, the
first one is to illustrate the usage of LDA by generating a matrix of topic-keywords
(similar to Figure 3.2), and the second one is to generate term frequencies to perform
analysis and deduce the formula for calibrating the model.