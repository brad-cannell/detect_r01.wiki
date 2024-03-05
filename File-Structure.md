This page describes the organization of the files in the Link2Care Public repository. This information can be used to navigate and appropriately modify folders and files.

## Page contents

-   [Folder structure](#folder-structure)
-   [What do all the files in this repository do?](#files)
-   [File naming conventions](#file-naming-conventions)

## Folder structure

* **codebooks**. This folder contains the codebooks for `combined_participant_data.rds` and `combined_participant_data.sav`. You can read more about the codebooks [[here|Codebooks]].

* **data**. This folder contains Link2Care data files, including raw and cleaned data (e.g., csv, Rds). Data cannot be stored on GitHub because files uploaded to GitHub are generally not considered secure or private. More information about accessing and using data is given on the [[Link2Care Data]] page.

* **img**. This folder contains image files.

* **one_offs**. This folder contains code for minor one-off and exploratory analyses.

* **quarterly_reports**. This folder contains the quarterly reports that were used while the project was still actively collecting data. It also contains the R code that was used to create them.

* **r**. This folder contains R scripts. R scripts are generally only used for writing custom functions.

* **spss_syntax**. This folder contains SPSS syntax files that were created in the very early stages of the project. They are no longer used in any meaningful way, but they are stored here for archiving.

## What do all the code files in this repository do? {#files}

In general, you won't be able to do much with the files in this repository without the Link2Care data. So, if you haven't already, you will To create/update the combined Link2Care survey data analysis data set, you may need to edit one or more of the following code files.

### guide_01_variable_map_functions.qmd

Most people will have no use for this file. This file is intended to provide a high-level overview of the **variable map** structure utilized in the processing of the Link2Care data sets and creation of the combined data set. It includes a rationale for why the variable map structure was created, an example of how to read and interpret the variable map, and example uses of the related functions/scripts written for this structure.

### retrieve_data_stats.R

This function is used for performing data checks while building the combined participant data set. It contains the expected file path, number of rows, number of columns, and columns names for all data sets. This information is stored in this function (as opposed to each Quarto data cleaning file) to avoid repetitive and/or bulky code. It also facilitates a single point of comparison for the data files, and thus one location that would require modification and recording at any given time. 

**Important:** If you change the expected file path, number of rows, number of columns, or columns names for any of the Imported data sets below (i.e., listed under the "Imports" bullets), those changes will need to be reflected in `retrieve_data_stats.R`. If not, it will cause errors to be thrown in `data_survey_01_preprocess.qmd` through `data_survey_06_codebookr.qmd`.

### data_survey_01_preprocess.qmd 

This file is step 1 in processing the source data from Link2Care (L2C) into a single data set for analysis. This file is used to perform pre-processing on the Delayed Discount Task (DDT), Arrest Data, and Bridge Session Minutes Data so that they can be used to create the variable map. These data sources required pre-processing as they were not in a Subject-Visit format.

- Imports: `master_log.xlsx`, `L2C_DDT_Database_1.sav`, `arrest.xlsx`, `bridge_session_minutes.xlsx`, `bridge_point_fixes.xlsx`

- Exports: `ml_protocol_dates.rds`, `ml_protocol_dates.sav`, `l2c_ddt_database_2_long.rds`, `l2c_ddt_database_2_long.sav`, `arrest_1.rds`, `arrest_1.sav`, `bridge_1.rds`, `bridge_1.sav`

- Uses: This file should need modification rarely, if ever. It should really only need to be modified if one of the import data sets is modified.

- If modified: Rerun `data_survey_02_map_variables.qmd` through `data_survey_06_codebookr.qmd`.
  
### data_survey_02_map_variables.qmd 

This file is step 2 in processing the source data from Link2Care (L2C) into a single data set for analysis. This file is used to generate the organizational map linking Link2Care follow-up visit source data variables to the final combined data set. Identification of desired variables, linkage of source data variables that capture identical data, and organization of variables into a logical order are achieved.

- Setup: Before running this file, you will need to create a subfolder to the `data/` folder of your local repository called `combined_participant_data`.
  
- Imports: `Visit_1_Data.SAV`, `Visit_2_Data.SAV`, `Visit_3_Data.SAV`, `Visit_4_Data.SAV`, `Visit_5_Data.SAV`, `All_Visits_Redcap.sav`, `master_log.xlsx`, `TLFB_Database.sav`, `l2c_ddt_database_2_long.rds`, `arrest_1.rds`, `bridge_1.rds`
  
- Exports: `variable_map_01.rds` (R readable), `variable_map_01.xlsx` (human readable)

- Uses: This file should need modification rarely, if ever. It should really only need to be modified if `data_survey_01_preprocess.qmd` is modified.

- If modified: 

  - Rerun `data_survey_03_combining.qmd` through `data_survey_06_codebookr.qmd`.
  - If the files exported from this file are modified, they must be manually saved to the `Combined Participant Data` folder in the [SharePoint Document Library](https://uthtmc.sharepoint.com/sites/Link2Careproject/Shared%20Documents/Forms/AllItems.aspx?FolderCTID=0x0120006E0BACD8A16088448D2612FA6139360C&id=%2Fsites%2FLink2Careproject%2FShared%20Documents%2FGeneral%2FParticipant%20Data%2FCombined%20Participant%20Data&viewid=2ea95548%2Dd054%2D4be2%2Db220%2D734e7d0d88dc).

### data_survey_03_combining.qmd 

This file is step 3 in processing the source data from Link2Care (L2C) into a single data set for analysis. This file involves processing and merging the data into a combined and organized data set, using the Variable Map created in previous steps.

- Imports: `Visit_1_Data.SAV`, `Visit_2_Data.SAV`, `Visit_3_Data.SAV`, `Visit_4_Data.SAV`, `Visit_5_Data.SAV`, `All_Visits_Redcap.sav`, `master_log.xlsx`, `TLFB_Database.sav`, `l2c_ddt_database_2_long.rds`, `arrest_1.rds`, `bridge_1.rds`, `variable_map_01.rds`

- Exports: `combined_data_01.rds`, `combined_data_01.sav`

- Uses: This file should need modification rarely, if ever. It should really only need to be modified if `data_survey_01_preprocess.qmd` and/or `data_survey_02_map_variables.qmd` are modified.

- If modified: 

  - Rerun `data_survey_04_calculating.qmd` through `data_survey_06_codebookr.qmd`.
  - If the files exported from this file are modified, they must be manually saved to the `Combined Participant Data` folder in the [SharePoint Document Library](https://uthtmc.sharepoint.com/sites/Link2Careproject/Shared%20Documents/Forms/AllItems.aspx?FolderCTID=0x0120006E0BACD8A16088448D2612FA6139360C&id=%2Fsites%2FLink2Careproject%2FShared%20Documents%2FGeneral%2FParticipant%20Data%2FCombined%20Participant%20Data&viewid=2ea95548%2Dd054%2D4be2%2Db220%2D734e7d0d88dc).

### data_survey_04_calculating.qmd 

This file is step 4 in processing the source data from Link2Care (L2C) into a single data set for analysis. This file involves consolidating redundant variables within the combined data set and recreation of **calculated variables**.

This file imports `race_point_fixes.xlsx`, which contains point-fixes for race values. There were several disparities in values for race, Hispanic origin, and age found previously between the Master Log and subject responses. These disparities were resolved in discussion with the PIs on 2023-11-22; The values for race require several point-fixes. If `race_point_fixes.xlsx` is modified, it must be manually saved to the `Combined Participant Data` folder in the [SharePoint Document Library](https://uthtmc.sharepoint.com/sites/Link2Careproject/Shared%20Documents/Forms/AllItems.aspx?FolderCTID=0x0120006E0BACD8A16088448D2612FA6139360C&id=%2Fsites%2FLink2Careproject%2FShared%20Documents%2FGeneral%2FParticipant%20Data%2FCombined%20Participant%20Data&viewid=2ea95548%2Dd054%2D4be2%2Db220%2D734e7d0d88dc) and to the `Data for link2care_public` folder in the [SharePoint Document Library](https://uthtmc.sharepoint.com/:f:/r/sites/Link2Careproject/Shared%20Documents/General/Participant%20Data/Data%20for%20link2care_public?csf=1&web=1&e=bSD3dj).

- Imports: `combined_data_01.rds`, `variable_map_01.rds`, `master_log.xlsx`, `ml_protocol_dates.rds`, `race_point_fixes.xlsx`

- Exports: `combined_data_02.rds`, `combined_data_02.sav`, `variable_map_02.rds`, `variable_map_02.xlsx`

- Uses:

  - This file uses and modifies the variable map. 
  - This file uses and modifies the combined participant survey data.
  - This file may need to be modified more often than the previous files. For example, if we need modify or created calculated variables, add new variables, or drop columns from the combined participant survey data.
  
- If modified: 

  - Rerun `data_survey_05_post_processing.qmd` and `data_survey_06_codebookr.qmd`.
  - If the files exported from this file are modified, they must be manually saved to the `Combined Participant Data` folder in the [SharePoint Document Library](https://uthtmc.sharepoint.com/sites/Link2Careproject/Shared%20Documents/Forms/AllItems.aspx?FolderCTID=0x0120006E0BACD8A16088448D2612FA6139360C&id=%2Fsites%2FLink2Careproject%2FShared%20Documents%2FGeneral%2FParticipant%20Data%2FCombined%20Participant%20Data&viewid=2ea95548%2Dd054%2D4be2%2Db220%2D734e7d0d88dc).

### data_survey_05_post_processing.qmd 

This file is step 5 in processing the source data from Link2Care (L2C) into a single data set for analysis. This file includes final variable naming, flagging PHI variables, adding some attributes for the codebook, annonymizing care manager names, and miscellaneous other post-processing modifications.
  
- Imports: `combined_data_02.rds`, `variable_map_02.rds`

- Exports: `combined_data_03.rds`, `combined_data_03.sav`, `variable_map_03.rds`, `variable_map_03.xlsx`

- Uses:

  - This file uses and modifies the variable map. 
  - This file uses and modifies the combined participant survey data.
  - This file may need to be modified more often than some of the previous files. For example, if we need modify variable names or attributes for the codebook.
  
- If modified: 

  - Rerun `data_survey_06_codebookr.qmd`.
  - If the files exported from this file are modified, they must be manually saved to the `Combined Participant Data` folder in the [SharePoint Document Library](https://uthtmc.sharepoint.com/sites/Link2Careproject/Shared%20Documents/Forms/AllItems.aspx?FolderCTID=0x0120006E0BACD8A16088448D2612FA6139360C&id=%2Fsites%2FLink2Careproject%2FShared%20Documents%2FGeneral%2FParticipant%20Data%2FCombined%20Participant%20Data&viewid=2ea95548%2Dd054%2D4be2%2Db220%2D734e7d0d88dc).
  
### data_survey_06_codebookr.qmd 

This file generates a codebook from the combined Link2Care (L2C) data set and variable map using the [codebookr](https://github.com/brad-cannell/codebookr) package. It also creates a more stylized and human-legible form of the Variable Map, with any identifiers in labels removed.

- Imports: `combined_data_03.rds`, `variable_map_03.rds`

- Exports: `Link2Care Combined Subject Data.docx`, `combined_participant_data_map.xlsx`, `combined_participant_data.rds`, `combined_participant_data.sav`

- Uses:

  - This file uses and modifies the variable map. 
  - This file uses and modifies the combined participant survey data.
  - This file needs to be modified when the codebook needs to be updated. The codebook needs to be updated every time there is a change to `combined_participant_data.rds` and `combined_participant_data.sav`.
  
- If modified: 

  - Open the Word version of the codebook and save it as a PDF file every time it is updated. The codebook is a large file and it is typically easier to share and use in PDF form.
  - If the files exported from this file are modified, they must be manually saved to the `Combined Participant Data` folder in the [SharePoint Document Library](https://uthtmc.sharepoint.com/sites/Link2Careproject/Shared%20Documents/Forms/AllItems.aspx?FolderCTID=0x0120006E0BACD8A16088448D2612FA6139360C&id=%2Fsites%2FLink2Careproject%2FShared%20Documents%2FGeneral%2FParticipant%20Data%2FCombined%20Participant%20Data&viewid=2ea95548%2Dd054%2D4be2%2Db220%2D734e7d0d88dc).

[Top](#top)

# File naming conventions

* Separate data cleaning and data analysis into separate Rmd files.
  - Data cleaning files should be named: 
    + data_[order number]_[purpose]
    + Example: data_03_prep_for_sna
  - Analysis files that do not directly create a table or figure should be
    named: 
    + analysis_[order number]_[brief summary of content]
    + Example: analysis_01_exploratory
  - Analysis files that DO directly create a table or figure should be named:
    + table_[brief summary of content] or 
    + fig_[brief summary of content]
    + Example: table_network_characteristics

* Images should be png and should be saved to the img folder and given a 
  descriptive name.

* Word and pdf files should be saved to the docs folder and given a 
  descriptive name.

* RDS, RData, CSV, Excel, etc. files should be saved to the data folder and
  given a descriptive name.
