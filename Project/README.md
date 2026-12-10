# Description of project 
The purpose of this project is to analyse data collected through a quiz game. 

## Folder structure
Do not change the structure of the folders, it could cause the script to not run as intended. 
The structure is as follows, everything is stored within a folder named "Project". 
This folder contains the folders "data", "figures" and "scripts". The "figures"-folder is empty.
In "data", the raw data files are stored together with the processed files which are used in analysis. 
The raw data files are only used for preprocessing. 
In addition, there is a file in the "data" folder containing all the data from the raw files, 
combined in one file. 

The "scripts"-folder contains two scripts, one named "analysis", which is the main script, and
one named "preprocessing".

### Preprocessing
The preprocessing of the data is included and available, but it is not necessary to run the script to run the analysis. 
Running the preprocessing script will result in an attempt to create a document which already exists in the data folder. 
It is included for the sake of transparency about what is done to the data. 

In this script, the raw data files are combined and only the data deemed relevant for the forthcoming analysis is included. 

### Analysis
This is the script you are going to use, this is the script containing the analysis. 
This script relies on the file created in the "preprocessing"-script. 

Running this script will generate an HTML-document in addition to the analysis of the data, 
this is because of one of the code chunks in the data exploration part. This is not necessary for the present analysis, 
but included as a future reference in case this could be relevant for forthcoming projects. 
This chunk contains the comment "# This chunk can be skipped". 

## The material
The data material is provided by Benjamin Anible. 
 
