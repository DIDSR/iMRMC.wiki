# Can iMRMC analyze single reader data?

Yes! The iMRMC can analyze single reader data. The key is how to format the data as the input file. First, create [[ROC data input file following the documentation|http://didsr.github.io/iMRMC/000_iMRMC/userManualHTML/4_1_1_study_raw_data.htm?ms=AA%3D%3D&st=MA%3D%3D&sct=MA%3D%3D&mw=MjQw]]. Then, edit the input file as following.

## 1. Do not need to edit truth data

## 2. Add score data
Duplicate the single reader's data with a new and different reader ID.

### 3. Example
Original input file:

|  readerID  |  caseID  |  modalityID  |   score   |
|:----------:|:--------:|:------------:|:---------:|
|    truth   | posCase1 |    truth     |     1     | 
|    truth   | negCase1 |    truth     |     0     |
|  Reader1   | posCase1 |  modalityA   |   1.45    |
|  Reader1   | posCase1 |  modalityB   |   1.98    |
|  Reader1   | negCase1 |  modalityA   |  -1.11    |
|  Reader1   | negCase1 |  modalityB   |  -0.87    |


New input file: Duplicate reader1's result with a new reader ID "reader2"

|  readerID  |  caseID  |  modalityID  |   score   |
|:----------:|:--------:|:------------:|:---------:|
|    truth   | posCase1 |    truth     |     1     | 
|    truth   | negCase1 |    truth     |     0     |
|  Reader1   | posCase1 |  modalityA   |   1.45    |
|  Reader1   | posCase1 |  modalityB   |   1.98    |
|  Reader1   | negCase1 |  modalityA   |  -1.11    |
|  Reader1   | negCase1 |  modalityB   |  -0.87    |
|  Reader2   | posCase1 |  modalityA   |   1.45    |
|  Reader2   | posCase1 |  modalityB   |   1.98    |
|  Reader2   | negCase1 |  modalityA   |  -1.11    |
|  Reader2   | negCase1 |  modalityB   |  -0.87    |

