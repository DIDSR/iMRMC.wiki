Under construction. Need to add
* Supplementary materials document
* Description of DMIST reader study data
* Instructions for Reporting the Numeric (ROC) Score
* Instructions for Filling Out the Electronic Case Report Form (eCRF)
* Example Study Description for Participating Radiologists


# Impact of prevalence and case distribution in lab-based diagnostic imaging studies

**Citation**: Gallas, B. D.; Chen, W.; Cole, E.; Ochs, R.; Petrick, N. A.; Pisano, E. D.; Sahiner, B.; Samuelson, F. W. & Myers, K. J. (2018 accepted), 'Impact of Prevalence and Case Distribution in Lab-based Diagnostic Imaging Studies', J Med Img.

## R Data Package: viperData

We have created an R data package named "viperData". This package contains
* [An R-markdown file of the original manuscript](https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/vignettes/viperPaper/VIPERpaper-JMI.Rmd) ([pdf version](https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/vignettes/viperPaper/VIPERpaper-JMI.pdf)),
* [An R-markdown file of a "Supplementary Materials" document](https://github.com/DIDSR/iMRMC/raw/master/Rpackage/viperData/vignettes/viperSupplementaryMaterials/viperSupplementaryMaterials.Rmd) ([pdf version](https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/vignettes/viperSupplementaryMaterials/viperSupplementaryMaterials.pdf)),
* The VIPER data ([Documentation.html](http://htmlpreview.github.com/?https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/man/00Index.html), [Documentation.pdf](https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/man/000viperDataDocumentation.pdf)),
* [The VIPER electronic case report form,](https://github.com/DIDSR/iMRMC/blob/gh-pages/000_resources/VIPER/eCRF-v4.pdf) and
* [The VIPER instructions for ROC scores](https://github.com/DIDSR/iMRMC/blob/gh-pages/000_resources/VIPER/VIPER%20instructions-scoring-v2.pdf)

The viperData R package can be found at
* [GitHub Repository](https://github.com/DIDSR/iMRMC/tree/master/Rpackage/viperData)
* [R package (binary)](https://github.com/DIDSR/iMRMC/raw/master/Rpackage/viperData_1.0.0.zip?raw=true)
* [R package (source)](https://github.com/DIDSR/iMRMC/raw/master/Rpackage/viperData_1.0.0.tar.gz?raw=true)

An R-markdown file is an easy-to-write plain-text file that contains chunks of embedded R code. This file can be compiled to produce pdf, html, and docx documents.

## Data objects and files

There are five data objects that are available in the R package.
* `viperObservations`
  * Individual observations of each reader reading each case ([Details](http://htmlpreview.github.com/?https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/man/viperObservations.html)).
  * Also available as a .csv file ([LINK](https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/data-raw/viperObs455.csv)).
* `viperSummary`
  * Summary performance statistics of the VIPER observations ([Details](http://htmlpreview.github.com/?https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/man/viperSummary.html)).
* `viperReaderQualifications`
  * Information from the VIPER reader recruitment qualification forms ([Details](http://htmlpreview.github.com/?https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/man/viperReaderQualifications.html)).
  * Also available as a .csv file ([LINK](https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/data-raw/viperReaderQualifications.csv)).
* `dmistData`
  * Performance data manually translated from Pisano2005_NEJM_v353p1773 and its supplement ([Details](http://htmlpreview.github.com/?https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/man/dmistData.html))
  * Also available as a .csv file ([LINK](https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/data-raw/dmistData.csv)).
* `dmistRSsummary`
  * Performance summaries from DMIST reader studies ([Details](http://htmlpreview.github.com/?https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/man/dmistRSsummary.html))