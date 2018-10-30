The volume of Q&A in stackexchange.com forums varies from forum to forum. In the case
of database-administrators-site (extracted from https://dba.stackexchange.com) [76],
there were approximately 50,000 entries at the time we downloaded the data. The file
that we extracted included several periods by year and month. This repository contains
unstructured data for both questions and answers. One of the managers in charge of the
product might be wondering what the users are talking about it. Then, LDA can be
applied and its output provide the necessary analytics to help responding this question.
All LDA-related computations are performed using R-package ‘topicmodels’ [R1] (which
in turn uses the C code implementation of LDA by Blei et al. [R2]).
For performing the analysis to illustrate the usage of LDA, we follow the processing
of the dataset as depicted in Figure 5.1. In this case the “LDA Inference” step was
accomplished by the developed program “analysis db2 idf.R” which
involves these specific tasks:
1. Extraction of data will be by year (2015) and by their respective months.
2. The number of topics to be extracted will be 5, and the number of keywords per
topic will be 20 (specifically for this example).

3. The probability per topic/keyword will be outputted.
4. The idf will be calculated.
The output of this LDA inference for each of the five topics would produce a list of
keywords, their probability of belonging to a given topic, number of documents, and idf.
Example of an output for topic 1 is given in Table 5.1.

![image](https://user-images.githubusercontent.com/12820300/47690274-d72daa80-dbc3-11e8-8c3a-6fd6a0297991.png)

For better appreciation of the data, let us render the data in this table in the graphical
format. Figure 5.2 shows the probability of occurrence in descending order for each of
the keywords in topic 1. Figure 5.3 shows the number of documents1, where each of the
keywords appears. The last plot in this sequence is Figure 5.4; it shows that the closer
the value of idf to 0 is for a term, the more widespread the term is, and vice versa.
Now, let us plot the keywords of topic 1 to show its idf and probability as Figure 5.5

![image](https://user-images.githubusercontent.com/12820300/47690323-05ab8580-dbc4-11e8-984c-ccd9fba04ff7.png)

indicates. The figure shows that the most important and widespread words are ‘server‘
and ‘databas‘ and the the least widespread ones are ‘master‘, ‘oracl‘, ‘slave‘. Eyeballing
the overall set of keywords, we may conjecture that this topic aggregates Q&A related
to master/slave – replication connect/error – how to connect to db? etc.
We would like to mention that a manual validation of the subsets of documents has
taken place.

![image](https://user-images.githubusercontent.com/12820300/47690459-7e124680-dbc4-11e8-92ae-ffe44f68713b.png)

![image](https://user-images.githubusercontent.com/12820300/47690496-a26e2300-dbc4-11e8-9ab5-995068603034.png)

![image](https://user-images.githubusercontent.com/12820300/47690553-dfd2b080-dbc4-11e8-8c4d-2cf7508c9bfc.png)


