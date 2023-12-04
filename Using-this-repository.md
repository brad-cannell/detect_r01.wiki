This page describes how the files in this repository were used to import the raw data from FileMaker Pro, clean it, and create analysis datasets. It also describes a process for making edits to the datasets.

# Raw data

Data cannot be stored on GitHub because... go through the code files and then come back and finish describing this process.
- After clone, add a data folder called "data". As long as you name it "data," it will be ignored by git.
- OneDrive/Data Backup/DETECT/DETECT R01 2018/follow_up_interviews
- DETECT SharePoint document library/DETECT R01 2018/Data Backup

# Editing the data

- Start with the Quarto files in the `data_management` folder. 
- Each file between x and y cleans a separate data table exported from FileMaker Pro.
- The file named `data_09_merged_detect_fu_data.qmd` merges the separate data tables into a single R data frame for analysis.