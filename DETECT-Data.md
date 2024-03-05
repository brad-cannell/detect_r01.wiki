# DETECT Follow-Up Interviews Data

The DETECT Follow-Up Interviews data is not stored in this repository because it must be securely stored and transferred to protect participants' privacy. Files uploaded to GitHub are available to the public by default and are not considered secure. 

Therefore, most of the DETECT data is currently stored in a UTHealth [SharePoint Document Library](https://uthtmc.sharepoint.com/:f:/r/sites/SPHDETECT-RPC/Shared%20Documents/DETECT%20R01%202018/02%20Shared%20Folders/DETECT%20Follow-up%20Interview%20Data%20Shared/[data](https://uthtmc.sharepoint.com/:f:/r/sites/SPHDETECT-RPC/Shared%20Documents/DETECT%20R01%202018/02%20Shared%20Folders/DETECT%20Follow-up%20Interview%20Data%20Shared/data?csf=1&web=1&e=QDDBNo)?csf=1&web=1&e=QDDBNo). If you are an IRB approved investigator or research assistant, please contact Brad Cannell ([Michael.B.Cannell@uth.tmc.edu](mailto:Michael.B.Cannell@uth.tmc.edu)) for access to the SharePoint Document Library. 

## Cleaned Data for analysis
 
The cleaned DETECT Follow-Up Interviews data is currently stored on the UTHealth [SharePoint Document Library](https://uthtmc.sharepoint.com/:f:/r/sites/SPHDETECT-RPC/Shared%20Documents/DETECT%20R01%202018/02%20Shared%20Folders/DETECT%20Follow-up%20Interview%20Data%20Shared/data/[cleaned_rds_files](https://uthtmc.sharepoint.com/:f:/r/sites/SPHDETECT-RPC/Shared%20Documents/DETECT%20R01%202018/02%20Shared%20Folders/DETECT%20Follow-up%20Interview%20Data%20Shared/data/cleaned_rds_files?csf=1&web=1&e=Q7v1o1)?csf=1&web=1&e=Q7v1o1) in a folder called `cleaned_rds_files`. This is the path to access it:
**DETECT Sharepoint > Documents > DETECT R01 2018 > 02 Shared Folders > DETECT Follow-up Interview Data Shared > data > cleaned_rds_files**. After navigating to the correct folder on SharePoint, you can download the data to your computer and complete your analysis.

**You must securely store the analysis data on your computer. If you aren't sure how to do that, please contact one of the study's principal investigators.**

### Raw Data

For most data analysis projects, you shouldn't need to modify, or even concern yourself, with the raw DETECT data. The data sets in the cleaned_rds_files should be all you need. However, there may be times when the cleaned data sets need to be modified for some reason.
To access the raw DETECT data, complete the following steps after you have [[cloned|Cloning the Repository]] the detect_fu_interviews_public repository to your computer.

1. There will be a folder at the top level of your local repository called `data/`. It is ignored by git and GitHub. This means that any files -- including data files -- you add to this folder will only exist on your local computer. They will not be synced with the public GitHub repository.

2. Download the entire folder named `raw` from the the UTHealth [https://uthtmc.sharepoint.com/:f:/r/sites/SPHDETECT-RPC/Shared%20Documents/DETECT%20R01%202018/02%20Shared%20Folders/DETECT%20Follow-up%20Interview%20Data%20Shared/data/raw?csf=1&web=1&e=J1g9zy). This is the path to access it:
**DETECT Sharepoint > Documents > DETECT R01 2018 > 02 Shared Folders > DETECT Follow-up Interview Data Shared > data > raw**.

3. Move the _contents_ of that folder (not the folder itself) to the `data` folder you created in your local repository in step 1 above. You may have to unzip the folder first. 

Your repository should now have all of the individual data sets needed to recreate or modify the combined participant survey data.