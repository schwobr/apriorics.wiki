## Context

With the development of Machine Learning (ML) and Deep Learning (DL) techniques, digital pathology has been growing exponentially in recent years. In particular, automated analysis of digitized tissue slides shows promise for diagnostic assistance. There are at the moment two main categories of research when it comes to histological image analysis:
* automated diagnosis/prognosis, which given an input image aims at directly outputting an answer to a specific clinical question;
* automated segmentation, which aims at detecting meaningful biological structures on the input image.

Both present significant challenges that currently limit the perspectives of seeing actual clinical use of these techniques. For automated diagnosis/prognosis, the statistical nature of ML coupled with the black box construction of DL make it very hard to trust such tools. It is very hard to prove that a deep learning model doesn't make its predictions based on biased information. As for segmentation, it is more visual and therefore causes less problems when it comes to identifying bias. However, most segmentation tasks suffer from a significant lack of annotations, as it requires a lot of expert work to annotate biological structures.

## Goals of the project

