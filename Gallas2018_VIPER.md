Under construction.

# Supplementary materials: Impact of prevalence and case distribution in lab-based diagnostic imaging studies

**Citation**: Gallas, B. D.; Chen, W.; Cole, E.; Ochs, R.; Petrick, N. A.; Pisano, E. D.; Sahiner, B.; Samuelson, F. W. & Myers, K. J. (2018 accepted), 'Impact of Prevalence and Case Distribution in Lab-based Diagnostic Imaging Studies', J Med Img.

## R Data Package: viperData

We have created an R data package named "viperData" that contains the VIPER data (documented), an R-markdown file of the original manuscript, and an R-markdown file of a "Supplementary Materials" document. The package can be found at
* [GitHub Repository](https://github.com/DIDSR/iMRMC/tree/master/Rpackage/viperData)
* [R package (binary)](https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData_1.0.0.zip?raw=true)
* [R package (source)](https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData_1.0.0.tar.gz?raw=true)

## Manuscript R-markdown File

The original manuscript was prepared using R-markdown ([LINK](https://github.com/DIDSR/iMRMC/raw/master/Rpackage/viperData/viperPaper/VIPERpaper-JMI.Rmd)). An R Markdown document is written in markdown (an easy-to-write plain text format) and contains chunks of embedded R code.

## Data objects and files

There are four data objects that are available in the R package.
* [dmistData](http://htmlpreview.github.com/?https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/man/dmistData.html)
** Also available as a .csv file ([LINK](https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/data-raw/dmistData.csv))
* [viperObservations](http://htmlpreview.github.com/?https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/man/viperObservations.html)
* [viperReaderQualifications](http://htmlpreview.github.com/?https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/man/viperReaderQualifications.html)
* [viperSummary](http://htmlpreview.github.com/?https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/man/viperSummary.html)

Documentation for these data objects is also available as a pdf ([LINK.](https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/man/000viperDataDocumentation.pdf))

### Reader Data
The individual observations of each reader reading each case are the reader data. Each observation is a row of raw data. There are two reader data files. The files differ on the number of days of follow-up for non-cancer. Cancer is based on pathological verification.
* [VIPER reader data with 455 days of follow up.](https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/data-raw/viperObs455.csv?raw=true) This is the data used in the manuscript.
* [VIPER reader data with 365 days of follow up.](https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/data-raw/viperObs365.csv?raw=true)

### Reader Qualifications

This data contains the information from the VIPER reader recruitment qualification forms.
* [viperReaderQualifications.csv](https://github.com/DIDSR/iMRMC/raw/master/Rpackage/viperData/data-raw/viperReaderQualifications.csv)

### DMIST data

This data was manually translated from Pisano2005_NEJM_v353p1773 and its supplement.
* [dmistData.csv](https://github.com/DIDSR/iMRMC/blob/master/Rpackage/viperData/data-raw/dmistData.csv)