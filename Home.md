<img width="600" alt="image" src="https://github.com/bind-group-kul/net/assets/138701702/28612089-1ef0-4cc0-bdd0-bfef87812d82">

\----------------  
:: USER GUIDE ::

NET is an open-source MATLAB software for large-scale analysis of high-density electroencephalographic (hdEEG) data, from raw signals to activity and/or connectivity values.


## Software requirements
NET requires MATLAB 2016b (MathWorks, [download here](https://www.mathworks.com/products/matlab.html)) or later versions.


## Installation
You can download the latest version of NET from Github ([here](https://github.com/bind-group-kul/net)).

** !! **NOTE:** download the folders stored [here](https://osf.io/jngwd/?view_only=0b776bad1bbb473ba839d8b5e7656be9) and save them in the net repository. A test dataset can be found at the same link **

## Initialization
There are two option to run NET:
* through the graphical-user interface (GUI) > open MATLAB and run `net_start_gui.m`
* through the main script > open MATLAB and run `net_start_no_gui.m`

You don't need to add NET to the path, the software will do it automatically.

***

### Use NET with the GUI
<img width="600" alt="gui" src="https://github.com/bind-group-kul/net/assets/138701702/fcdfd5d1-0fcf-4fc3-8667-79e226818f38">

1. choose the processing directory, where NET will save the output of the analyses
2. add the raw EEG, MRI and electrode positions files with the **Load Datasets** button
3. set the preprocessing parameters (conversion, head model, signal processing and source localization) with the **View/Edit Prepro Parameters** button
4. choose how to run the pipeline:
    *  **Sample Dataset** > one step at a time on the chosen dataset
    * **All Datasets** > one step on all datasets together
    * **All Datasets & Steps** > each dataset is fully processed before automatically proceeding to the next one 

The outputs at individual and/or group level can be visualized through the visualization pane at the bottom.

**NOTES:**
* NET automatically copies two excel files in the processing folder: \*_dataset.xlsx (list of input filenames) and \*_parameters_prepro.xls (preprocessing parameters)
* to perform activity, connectivity and statistical analysis, select **Load Analysis Parameters** and choose the _template_parameters_analysis.xlsx_ file from the _net/template_files_ folder. NET will copy it in the processing directory (\*_parameters_analysis.xls)
* for every dataset, NET creates a subdirectory containing three folders:
    * _eeg_signal_ > processed channel data, ERP and ERS/ERD results at channel level
    * _eeg_source_ > source reconstructed EEG data, ERP and ERS/ERD results at cortical level and connectivity results
    * _mr_data_ > all the files related to the head model

***

### Use NET with the main script
1. copy the _template_no_gui.xlsx_ file from _net/template_files_ folder to your processing directory.  
    !! **NOTE:** Renaming it is possible only before running NET.
2. fill in all the pre-prepared sheets of the file and set to "on" or "off" the steps that you want to execute
3. run `net_start_no_gui.m` > select the excel file you have just prepared

**NOTES:**
* for every dataset, NET creates a subdirectory containing three folders:
    * _eeg_signal_ > processed channel data, ERP and ERS/ERD results at channel level
    * _eeg_source_ > source reconstructed EEG data, ERP and ERS/ERD results at cortical level and connectivity results
    * _mr_data_ > all the files related to the head model
* it is possible to visualize the results of the process with the GUI: **TO BE UPDATED BEFORE PUBBLICATION**
    1. select the parent folder of your datasets as processing directory > you will be asked to add the dataset 
    2. copy-paste the datasets file paths from the data sheet to the new \*_dataset.xlsx
    3. set again the processing directory and accept to keep the current data/processing files present in the directory
    4. from the Visualizations pane, choose which dataset/group results to visualize
