# Welcome to the link2care_public wiki!

This wiki Contains notes on using the link2care_public repository. This GitHub repository (i.e., brad-cannell/link2care_public) contains the statistical programming code that was used to clean the Link2Care data and prepare if for analysis (most of it written in the R language). 

If you are reading this, you are probably interested in analyzing Link2Care project data. For most data analysis projects, you shouldn't need to modify, or even concern yourself with, the code in this repository. Why? Because the data set named `combined_participant_data.Rds`/`combined_participant_data.sav` (R/SPSS formats) should be all you need for your analysis, and the code in this repository is for _creating_ those data sets -- not _analyzing_ them. Any data analysis code you create that is specific to a manuscript, poster, report, etc. should be stored in a separate repository.

However, there may be times when the combined participant data set needs to be modified for some reason. Below, we give instructions for doing so. 

## Quick start

Here's a quick overview of how to start working with the Link2Care data. Additional details are provided on the topic-specific pages available in the table of contents on the right-hand side of the screen.

To get started, you will want to make sure you have [R](https://cran.r-project.org/) and [RStudio](https://www.rstudio.com/products/rstudio/) installed on your computer. If you don't know how to install them, you can find instructions in [R for Epidemiology](https://www.r4epi.com/installing-r-and-rstudio.html) or on [RStudio's website](https://posit.co/download/rstudio-desktop/). Additionally, the majority of the code files are saved in the **Quarto** file format. If you are unfamiliar with Quarto files, you can read more about them in [R for Epidemiology](https://www.r4epi.com/quarto-files) or on the [Quarto homepage](https://quarto.org/).

### If you just want to analyze the cleaned Link2Care survey data

This section gives instructions for analyzing the cleaned Link2Care survey data, as opposed to _modifying_ the cleaned Linked2Care survey data.

1. View or download the codebook. Please view the [[Codebooks]] wiki page for more information.

2. Download the data. Please view the [[Link2Care Data]] wiki page for more information.

3. Complete your data analysis. We recommend that you [create a GitHub repository](https://docs.github.com/en/repositories/creating-and-managing-repositories/quickstart-for-repositories) for your data analysis project. If you do so, please let us know so that we can link to it from this repository.

### If you want to modify the cleaned Link2Care survey data

This section gives instructions for modifying the cleaned Link2Care survey data. Again, this should not be done frequently, and should never be done without notifying the project's principal investigators.

1. Clone the repository. Please view the [[Cloning the Repository]] wiki page for more information.

2. Download the data. Please view the [[Link2Care Data]] wiki page for more information.

3. Begin editing the code files. Please view the [[File Structure]] wiki page for more information about the purpose of each file.

4. Create a pull request to request that the changes you made to the code files be permanently incorporated into the repository. If you are unfamiliar with pull requests, you can learn more about them in [R for Epidemiology](https://www.r4epi.com/using-git-and-github#creating-a-pull-request) or in the [GitHub documentation](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/about-pull-requests). 

[Top](#top)

# Data management decisions

To make the data as transparent and easy to maintain as possible, this public wiki includes other pages that discuss _why_ various other data management decisions were made and _how_ they were implemented. Please use the navigation pane on the right side of this screen to view them. 

[Top](#top)
