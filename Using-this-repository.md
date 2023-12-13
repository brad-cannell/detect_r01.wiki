This page describes how the files in this repository were used to import the raw data from FileMaker Pro, clean it, and create analysis datasets. It also describes a process for making edits to the datasets.

# Accessing the data

Data cannot be stored on GitHub because information uploaded to GitHub is available to the public. The DETECT data is not de-identified and should be stored securely to ensure the participants' privacy.

The DETECT FU data is stored on SharePoint. This is the path to access it:
**DETECT SharePoint > Project Administration > Documents > DETECT R01 2018 > 02 Shared Folders > DETECT Follow-up Interview Data Shared > detect_public > data**

There are two sub-folders within the **data** folder: 
* **cleaned_rds_files**: It contains the cleaned DETECT FU data files stored in RDS format.
* **raw**: It contains the raw DETECT FU data files downloaded from FileMaker Pro in CSV format.

- After cloning the repository, add a data folder called "data". As long as you name it "data," it will be ignored by git.
- Download the data from SharePoint into the data folder created on your local repository clone.

# Editing the data

- Start with the Quarto files in the `data_management` folder. 
- Each file between x and y cleans a separate data table exported from FileMaker Pro.
- The file named `data_09_merged_detect_fu_data.qmd` merges the separate data tables into a single R data frame for analysis.