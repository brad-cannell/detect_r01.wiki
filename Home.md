Welcome to the detect_fu_interviews_public wiki!

# File structure

* **analysis**. This folder contains code files used for analysis (e.g., for reports and manuscripts).

* **codebooks**. This folder contains the codebooks for the F/U interview data frames. It also contains the code used to create the codebooks.

* **data**. This folder contains data files (e.g., csv, Rds). 
  * This folder should not contain any raw study data. That study data should remain on FM Pro.

* **data_management**. This folder contains code files used to import, clean, and transform the F/U interview data.

* **docs**. This folder contains Word, PDF, and other documents that aren't direct inputs to, or outputs of, any data management or analysis code, but they do provide context or other useful information.

* **exploratory**. This folder contains code for minor one-off and exploratory analyses.

* **img**. This folder contains image files.

* **r**. This folder contains R scripts. Typically, R scripts are only used for writing custom functions.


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