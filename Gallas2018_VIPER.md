Under construction. Need to add
* Supplementary materials document
* Description of DMIST reader study data
* Instructions for Reporting the Numeric (ROC) Score
* Instructions for Filling Out the Electronic Case Report Form (eCRF)
* Example Study Description for Participating Radiologists


# Impact of prevalence and case distribution in lab-based diagnostic imaging studies

**Citation**: Gallas, B. D.; Chen, W.; Cole, E.; Ochs, R.; Petrick, N. A.; Pisano, E. D.; Sahiner, B.; Samuelson, F. W. & Myers, K. J. (2018 accepted), 'Impact of Prevalence and Case Distribution in Lab-based Diagnostic Imaging Studies', J Med Img.

## R Data Package: viperData

We have created an R data package named "viperData" that contains the VIPER data 
([Documentation.html](http://htmlpreview.github.com/?https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/man/00Index.html), 
([Documentation.pdf](https://github.com/DIDSR/iMRMC/raw/master/Rpackage/viperData/man/000viperDataDocumentation.pdf)),
an R-markdown file of the original manuscript, and an R-markdown file of a "Supplementary Materials" document. The package can be found at
* [GitHub Repository](https://github.com/DIDSR/iMRMC/tree/master/Rpackage/viperData)
* [R package (binary)](https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData_1.0.0.zip?raw=true)
* [R package (source)](https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData_1.0.0.tar.gz?raw=true)

## Manuscript R-markdown File

The original manuscript was prepared using R-markdown ([LINK](https://github.com/DIDSR/iMRMC/raw/master/Rpackage/viperData/vignettes/viperPaper/VIPERpaper-JMI.Rmd)). An R Markdown document is written in markdown (an easy-to-write plain text format) and contains chunks of embedded R code.

## Data objects and files

There are four data objects that are available in the R package.
* `dmistData`
  * Performance data manually translated from Pisano2005_NEJM_v353p1773 and its supplement ([Details](http://htmlpreview.github.com/?https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/man/dmistData.html))
  * Also available as a .csv file ([LINK](https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/data-raw/dmistData.csv)).
* `viperObservations`
  * Individual observations of each reader reading each case ([Details](http://htmlpreview.github.com/?https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/man/viperObservations.html)).
  * Also available as a .csv file ([LINK](https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/data-raw/viperObs455.csv)).
* `viperReaderQualifications`
  * Information from the VIPER reader recruitment qualification forms ([Details](http://htmlpreview.github.com/?https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/man/viperReaderQualifications.html)).
  * Also available as a .csv file ([LINK](https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/data-raw/viperReaderQualifications.csv)).
* `viperSummary`
  * Summary performance statistics of the VIPER observations ([Details](http://htmlpreview.github.com/?https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/man/viperSummary.html)).

Documentation for these data objects is also available as a pdf ([LINK](https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/man/000viperDataDocumentation.pdf)).
