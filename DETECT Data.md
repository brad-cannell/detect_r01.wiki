# Link2Care Data

The Link2Care data is not stored in this repository because it must be securely stored and transferred to protect participants' privacy. Files uploaded to GitHub are available to the public by default and not considered secure. 

Therefore, most of the Link2Care data is currently stored in a UTHealth [SharePoint Document Library](https://uthtmc.sharepoint.com/sites/Link2Careproject/Shared%20Documents/Forms/AllItems.aspx?newTargetListUrl=%2Fsites%2FLink2Careproject%2FShared%20Documents&viewpath=%2Fsites%2FLink2Careproject%2FShared%20Documents%2FForms%2FAllItems%2Easpx&id=%2Fsites%2FLink2Careproject%2FShared%20Documents%2FGeneral%2FParticipant%20Data&viewid=2ea95548%2Dd054%2D4be2%2Db220%2D734e7d0d88dc). If you are an IRB approved investigator or research assistant, please contact Brad Cannell ([Michael.B.Cannell@uth.tmc.edu](mailto:Michael.B.Cannell@uth.tmc.edu)) for access to the SharePoint Document Library. 

The EMA data is not stored in the UTHealth SharePoint Document Library. The EMA data is stored on [Insight](https://www.insightmhealth.com/). If you are an IRB approved investigator or research assistant, please contact Michael Businelle ([michael-businelle@ouhsc.edu](mailto:michael-businelle@ouhsc.edu)) to request access to the EMA data.

## Data for analysis

You will typically want to use the file named `combined_participant_data` for analysis projects. It is currently saved in two different formats -- .Rds for analysis in R and .SAV for analysis in SPSS. The combined participant survey data is stored on the UTHealth [SharePoint Document Library](https://uthtmc.sharepoint.com/sites/Link2Careproject/Shared%20Documents/Forms/AllItems.aspx?newTargetListUrl=%2Fsites%2FLink2Careproject%2FShared%20Documents&viewpath=%2Fsites%2FLink2Careproject%2FShared%20Documents%2FForms%2FAllItems%2Easpx&id=%2Fsites%2FLink2Careproject%2FShared%20Documents%2FGeneral%2FParticipant%20Data&viewid=2ea95548%2Dd054%2D4be2%2Db220%2D734e7d0d88dc). This is the path to access it:
**Link 2 Care Project SharePoint > Documents > General > Participant Data > Combined Participant Data**. After navigating to the correct folder on SharePoint, you can download the data to your computer and complete your analysis.

**You must securely store the analysis data on your computer. If you aren't sure how to do that, please contact one of the study principal investigators.**

### Data recreating or modifying the combined participant survey data

For most data analysis projects, you shouldn't need to modify, or even concern yourself, with the code in this repository or the individual data sets that were used to create the combined participant survey data. The data set named `combined_participant_data` should be all you need. And any data analysis code you create that is specific to a manuscript, poster, or report should be stored in a separate repository. However, there may be times when the combined participant data set needs to be modified for some reason. In those cases, you will need to complete the following steps after you have [[cloned|Cloning the Repository]] the Link2Care Public repository to your computer.

1. There will be a folder at the top level of your local repository called `data/`. It is ignored by git and GitHub. This means that any files -- including data files -- you add to this folder will only exist on your local computer. They will not be synced with the public GitHub repository.

2. Download the entire folder named `Data for link2care_public` from the the UTHealth [SharePoint Document Library](https://uthtmc.sharepoint.com/sites/Link2Careproject/Shared%20Documents/Forms/AllItems.aspx?newTargetListUrl=%2Fsites%2FLink2Careproject%2FShared%20Documents&viewpath=%2Fsites%2FLink2Careproject%2FShared%20Documents%2FForms%2FAllItems%2Easpx&id=%2Fsites%2FLink2Careproject%2FShared%20Documents%2FGeneral%2FParticipant%20Data&viewid=2ea95548%2Dd054%2D4be2%2Db220%2D734e7d0d88dc). This is the path to access it:
**Link 2 Care Project SharePoint > Documents > General > Participant Data > Data for link2care_public**.

3. Move the _contents_ of that folder (not the folder itself) to the `data` folder you created in your local repository in step 1 above. You may have to unzip the folder first. 

Your repository should now have all of the individual data sets need to recreate or modify the combined participant survey data.