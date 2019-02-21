LDA is a widespread IR probabilistic topic model technique for performing analysis of
text corpora. We have reviewed its roots, its basic functioning, its applications in the
SE arena, exemplified its usage, and derived a formula from SE-related text corpuses to
calibrate the model.
The problem that we have addressed in this thesis, was to find in an expedited manner
the number of topics (K), which the LDA model requires to be implemented.
To answer the research question “How can we quickly select the number of topics K
so that the top X topics include a certain fraction F of the N documents under study?”,
we created a simple, closed-form Power Law expression (5.11), estimating K with X, F,
and N as input. Although Power Law occurs frequently in SE, to the best of our
knowledge, this is the first appearance of the power law in LDA parameter calibration.
Moreover, we established that LDA models and (5.11) become unstable if K > 0.75N.
Practitioners can accelerate LDA analysis by using (5.11) with (5.13) to suggest
the number of topics required to answer a particular question (e.g., to identify customers’ pain-points and to prioritize maintainers tasks). They can forego the often
computationally-prohibitive current practice of iterating over all values of K to identify
the optimal value. Formula (5.11) is also of interest to theoreticians as it suggests that different SE-related text corpuses (in our case a technical Q&A forum and an issue-tracking
system) might have similar underlying properties.
The formula is validated on three datasets and, as discussed in Section 5.5, cannot be
generalized to other datasets. However the results do hint the existence of underlying
structural similarities in the datasets.
In the future, we plan to analyze additional SE-related text corpuses and extend our
work to non-SE-related text corpuses. Also, we would like to find ways for improving the
formula for K.

![image](https://user-images.githubusercontent.com/12820300/53186403-ed2a0580-35ce-11e9-873f-1312a3bd4e72.png)

![image](https://user-images.githubusercontent.com/12820300/53186971-0f705300-35d0-11e9-89de-20a937695e97.png)