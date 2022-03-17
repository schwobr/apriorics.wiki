## Context

With the development of Machine Learning (ML) and Deep Learning (DL) techniques, digital pathology has been growing exponentially in recent years. In particular, automated analysis of digitized tissue slides shows promise for diagnostic assistance. There are at the moment two main categories of research when it comes to histological image analysis:
* automated diagnosis/prognosis, which given an input image aims at directly outputting an answer to a specific clinical question;
* automated segmentation, which aims at detecting meaningful biological structures on the input image.

Both present significant challenges that currently limit the perspectives of seeing actual clinical use of these techniques. For automated diagnosis/prognosis, the statistical nature of ML coupled with the black box construction of DL make it very hard to trust such tools. It is very hard to prove that a deep learning model doesn't make its predictions based on biased information. At the core of this lack of understanding is the semantic gap: DL models and pathologists don't "speak the same language". This means that whatever the prediction they do, they cannot explain it to one another. As for segmentation, it is more visual and therefore causes less problems when it comes to identifying bias. However, most segmentation tasks suffer from a significant lack of annotations, as it requires a lot of expert work to annotate biological structures.

## Goals of the project

This project aims at covering the main weaknesses of both automated diagnosis and segmentation, by creating a large annotated dataset for the segmentation of multiple biological structures, which can then serve as a basis to perform explainable diagnosis using features extracted from these structures. To that end, we make use of immunohistochemistry (IHC), a technique used in day-to-day diagnosis that highlights specific proteins on tissue slides. This can be used to detect certain mutations to obtain a finer diagnosis, but also to isolate specific biological structures. We selected 9 markers that highlight biological elements that pathologists use to make their diagnosis:
* AE1AE3: epithelial cells' cytoplasms
* CD163: tumor associated macrophages
* CD3/CD20: T and B lymphocytes
* EMD: nuclear membranes
* ERG/Caldesmone: blood vessels
* ERG/Podoplanine: lymphatic vessels
* INI1: cell nuclei
* P40/ColIV: basal membranes
* PHH3: cell mitosis

With these markers, we produced paired images, one using standard Hematoxyilin and Eosin (H&E) staining, one being restained using an IHC technique. On the IHC slide, marked tissue appears in brown (with red added for double markers).