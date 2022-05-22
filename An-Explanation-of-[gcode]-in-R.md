Generative Encoders... what are they?

***

### A simple description

Generative is the descriptive act of generating new phenomena. So, given any model it would be possible to generate new information as data points!

And Encoder? Datasets are a representation of the observed phenomena. Codes are a representation of the Dataset. Encoders extract the relevant information from a Dataset and represents it as a Code.

***

### Functional aspects

Together, this means that _Generative Encoders **[gcode]**_ learns an encoding model to represent observations as codes, from which it can generate new data points based on the distribution of codes.

Furthermore, it can join modalities together - using the code of one modality, the model can generate more data points of another related modality. It works on a wide number of modalities and can take in any number of datasets with a relational link.

***

### Ideas worth noting

The idea of _Generative Encoders **[gcode]**_ is founded from the concepts of signalling and information. 

Related work is identified in 
1. Canonical Correlation Analysis 
2. Autoencoders
3. Penalised matrix decomposition ([1] Witten DM, Tibshirani R, Hastie T. {2009})


***


> [1] Witten DM, Tibshirani R, Hastie T. A penalized matrix decomposition, with applications to sparse principal components and canonical correlation analysis. Biostatistics. 2009 Jul;10(3):515-34. doi: 10.1093/biostatistics/kxp008. Epub 2009 Apr 17. PMID: 19377034; PMCID: PMC2697346.

