# User Guide for AI_MDM_Prototype

## Installation

You can find detailed installation instructions on the [[Installation]] page.

## Quick Overview

> In this section we assume that the tool has been installed using the instructions on the [[Installation]] page.
  
> We use a sample dataset "resto.csv" which can be downloaded [here](https://github.com/hogent-cads/AI_MDM_Prototype/wiki//files/resto.csv). This file contains restaurant info collected from different sources:

[[/images/resto.png|Restaurant samples]]

We present a scenario where you can use a large part of the tool's functionality.
If you followed the installation instructions, the tool will be available as a web application (web page) 
that you can access using your browser, e.g. [http://localhost/aimdmtool](http://localhost/aimdmtool). Visiting
this page should yield a page very similar to the one below:

[[/images/start-screen.png|Starting screen of the tool]]

Expanding the `Functionality` menu let's you choose between the different functionalities of the tool.

[[/images/start-screen-functionalities.png|Starting screen of the tool with functionality menu expanded]]

### Data Profiling

Data Profiling is all about __getting to know your data__.  It is the process of examining your data and collecting and displaying statistics or informative summaries about that data. The tool provides two profiling reports, that learn you a.o. which variables are correlated, which variables are as good as constant or have many missing values. 

You have the choice between `Pandas Profiling` and `Dataprep Profiling`, which are both open source tools:

[[/images/profiling.png|Profiling tools]]

Both reports show some basis statistical information about your data. The example below show the Dataprep report for the field "type" in the resto dataset:

[[/images/dataprep.png|Dataprep]]

Studying the data profiling reports might uncover possible areas for use of the other tools, which we discuss briefly hereafter. 

### Data Cleaning

We now choose Data Cleaning from the Functionality dropdown and load again the resto dataset:

[[/images/datacleaning_resto.png|Datacleaning-resto]]

We now have three options for data cleaning: Structure Detection, Fuzzy Matching and Cleaning Pipelines. 

#### Structure Detection

Hiermee vinden we  gemakkelijk waarden in een kolom met een afwijkend patroon, bijv. een cijfer in één enkele familienaam, terwijl in de rest van de lijnen de familienaam enkel letters bevat. 

With structure detection we can easily find fields with an anomalous pattern, e.g. a digit in a lastname, if all other rows only have letters in their lastname. 

#### Fuzzy Matching

Fuzzy matching allows to find similar values in a single column based on some distance measure (or cluster method), which you can choose between fingerprint, phonetic-fingerprint,  ngram-fingerpint and levenshtein. After configuring the chosen method, the tool detects clusters of similar values as in the example below. 

[[/images/fuzzy-matching-clusters.png|Fuzzy Matching-resto]]

Finally, you can confirm the found clusters and replace choose an single value for each cluster. 

#### Cleaning Pipelines



### Deduplication

### Rule Learning

## User Guide

In the user guide we give a more detailed overview of the different functionalities of the tool. When appropriate we also give some explanation about the underlying algorithms.

### Data Cleaning

You can find the user guide for the data cleaning functionality on the [[Data-Cleaning-User-Guide]] page.

### Deduplication

You can find the user guide for the deduplication functionality on the [[Deduplication-User-Guide]] page.

### Rule Learning

You can find the user guide for the rule learning functionality on the [[Rule-Learning-User-Guide]] page.
