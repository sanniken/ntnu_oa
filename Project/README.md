---
title: 'Exam SPRÅK8887: Analysis of data material'
date of analysis: "11/12/2026"
topic: The relationship between response accuracy and response time in a language-based task.

---

# Description of project

The purpose of this project is to analyse data collected through a quiz game.

The analysis focuses on the relationship between answer correctness and response time, investigating whether participants spend more or less time answering depending on whether their answers are correct or incorrect.

# Folder structure

Do not change the structure of the folders, as this could cause the scripts to not run as intended.
Everything is stored within a folder named Project.

This folder contains three folders: data, figures, and scripts. 
In addition to the three folders, the Project folder contains a .pdf named knitted_analysis and this README.md. 

In data, the raw data files are stored together with the processed files used in the analysis.
The raw data files are only used for preprocessing.

In addition, there is a file in the data folder containing the data from all the raw files, combined into one data set.


The scripts folder contains two R Markdown scripts, one named analysis.Rmd, which is the main script, and one named preprocessing.Rmd.

## Preprocessing

The preprocessing of the data is included and available, but it is not necessary to run this script to perform the analysis.

Running the preprocessing script will result in an attempt to create a file that already exists in the data folder.

The script is included for the sake of transparency about what has been done to the data.

In this script, the raw data files are combined, and only the data deemed relevant for the forthcoming analysis is included.

The preprocessing also involves preparing the variables for analysis and ensuring that the data is stored in an appropriate format.

## Analysis

This is the main script, containing the exploration and analysis of the data.

The script relies on the file created in preprocessing.Rmd, which is already available in the data folder.

The analysis begins with an introduction to the research question and hypotheses, followed by a description and exploration of the dataset.

The data exploration includes investigating:
- Missing values and their distribution across participants and items.
- The distribution of correct and incorrect responses.
- The percentage of correct responses per participant.
- The distribution of incorrect responses across target words.
- Differences in response time between correct and incorrect answers.
- Differences in response time across the two conditions, form and meaning.
- Potential outliers in response time.

Following the exploration of the data, a linear mixed-effects regression is performed to investigate the relationship between answer correctness and response time.

This analysis accounts for differences between participants and target words, as these could influence the results.

The script also includes an interpretation of the results in relation to the research question.

**Note: Running this script will generate an additional HTML document containing an overview of the dataset. This is because of one of the code chunks in the data exploration section, which uses the DataExplorer package.**
- This document is not necessary for the present analysis but is included as a future reference in case it could be relevant for forthcoming projects.
The chunk responsible for generating this document contains the comment # This chunk can be skipped.

## Figures

The figures folder is intended for storing figures generated during the analysis. 
This folder is already populated with two .png-files showing the plots created using the script.

These figures are primarily used to visualise the distribution of the data and investigate possible relationships between variables.

# Required packages

The analysis and preprocessing scripts rely on several R packages.

The packages discussed and used throughout the project include:

| Package | Function |
|---|---|
| `readr` | Importing data files. |
| `dplyr` | Manipulating, filtering, and summarising data. |
| `ggplot2` | Creating figures and visualising the data. |
| `lme4` | Performing linear mixed-effects regression. |
| `lmerTest` | Providing statistical tests for mixed-effects models. |
| `DataExplorer` | Exploring the dataset and generating an HTML report. |
| `knitr` | Generating documents from R Markdown scripts. |

The required packages can be installed using `install.packages()`.

The packages are loaded in the scripts using `library()`.

# The material
The data material is provided by Benjamin Anible. 
All the files in the folder are in .csv-format. 

The dataset contains information collected through a quiz game in which participants respond to different target words. 
In the quiz game, the focus was on sign language. 

Each participant is identified by a participant ID, allowing responses from the same participant to be grouped together.

The dataset contains information about whether an answer was correct or incorrect, how long the participant spent answering, and which experimental condition the response belongs to.

The two conditions are form and meaning.

Not all participants necessarily answered all items, as the game involves a limited amount of time. Consequently, the dataset may contain missing responses.

## Description of variables in the data

The raw data file named gloseproeve_raw contains the following columns: 
| Column | Description |
|---|---|
| Question number | The number of the question in the quiz, ranging from 1 to 50. This is not numerical, as it is formatted with text and number. Character variable. |
| Question | The question presented to the participants. Character variable. |
| Answer 1 | The first possible answer. Character variable. |
| Answer 2 | The second possible answer. Character variable. |
| Answer 3 | The third possible answer. Character variable. |
| Answer 4 | The fourth possible answer. Character variable. |
| Correct answer | The correct answer to the question. Character variable. |
| Time allotted to answer | The time available to answer the question, measured in seconds. This was 20 seconds for all questions. Numerical variable. |
| Player | The participant ID. Character variable. |
| Correct | Indicates whether the participant answered correctly. 1 = correct, 0 = incorrect. Numerical variable. |
| Incorrect | Indicates whether the participant answered incorrectly. 1 = incorrect, 0 = correct. Numerical variable. |
| Score | The number of points awarded for the answer. Numerical variable. |
| Current total | The participant's accumulated points at that point in the quiz. Numerical variable. |
| Answer time (percent) | The time spent answering, expressed as a percentage of the available time. Character variable. |
| Answer time (seconds) | The time spent answering, measured in seconds. Numerical variable. |

The raw data file named gloseproeve_conditions contain the following columns: 
| Column | Description |
|---|---|
| `item` | The target word, which is the correct answer to the question. The word is associated with the sign presented to the participants. Character variable. |
| `type` | The condition of the sign. `form` indicates that the sign is based on the form of the word, while `meaning` indicates that the sign is based on the meaning of the word. Character variable. |

*This file is used during preprocessing to assign each target word to its corresponding condition. The information is then included in the processed dataset used for analysis.* 

The file used for the analysis, ny_dataset.csv contains the following: 
| Column | Description |
|---|---|
| `item` | The target word, which is the correct answer to the question. The word is associated with the sign presented to the participants. Character variable. |
| `Player` | The participant ID. Character variable. |
| `Answer` | The answer provided by the participant. Character variable. |
| `Correct` | Indicates whether the participant answered correctly. 1 = correct, 0 = incorrect. Numerical variable. |
| `answertime` | The time spent answering the question, measured in seconds. Numerical variable. |
| `type` | The condition of the sign. `form` indicates that the sign is based on the form of the word, while `meaning` indicates that the sign is based on the meaning of the word. Character variable. |

*Missing values are represented by NA where applicable.*

Note also: The data folder also contains an additional file in which the raw data and the conditions have been combined.

This file is not used in either the preprocessing or the analysis scripts, but is included as an additional reference. This file is called fulldataset.csv. 

# Reproducing the analysis

To reproduce the analysis, the following steps should be followed:

Make sure the original folder structure is maintained.
Open analysis.Rmd, located in the scripts folder.
Install the required packages if they are not already installed.
Run the script or knit the document to generate the analysis report.

It is not necessary to run preprocessing.Rmd before running the analysis, as the processed dataset is already available.

**If the preprocessing needs to be repeated, the script can be run separately.**
