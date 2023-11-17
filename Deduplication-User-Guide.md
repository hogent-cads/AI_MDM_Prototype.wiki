# Deduplication: User Guide

**Deduplication** is the process of identifying (and merging) clusters of similar, but not necessarily identical, records in a dataset. These records will typically refer to the same real-world entity.

The tool provides a frontend to the [Zingg](https://github.com/zinggAI/zingg) library. The Zingg library is written in Java and leverages Spark. The tool provides a web interface to the Zingg library, which allows you to perform deduplication on a dataset using a browser.

> Note: the tool currently uses a local Spark cluster that runs on the same machine as the tool. So, we can only handle datasets up to the size of the local machine.


## Selecting the Deduplication Functionality

The deduplication functionality can be accessed by selecting `Data Deduplication` in the `Functionality` menu and selecting a dataset.

You will then see the loaded dataset beneath the `Dataset` tab. Make sure that the dataset has been loaded correctly before proceeding.

[[/images/deduplication-loaded-dataset.png|Loaded dataset in deduplication functionality]]

## Configuring the Deduplication Functionality

Before we can start the deduplication process we need to configure the deduplication functionality. This comes down to

- Selecting the columns that we want to use for deduplication.
- For each of these columns, selecting the "type" of the column.  The type you specify here determines how the algorithm will treat this column.

By default, all columns are selected and their type is set to `FUZZY`.
The following types are available, see also the [Zingg documentation](https://docs.zingg.ai/zingg-0.3.4/stepbystep/configuration/field-definitions)

- `DONT_USE`: Appears in the output but no computation is done on these. Helpful for fields like ids that are required in the output.
- `FUZZY`: Broad matches with typos, abbreviations, and other variations.
- `EXACT`: No tolerance with variations. Preferable for country codes, pin codes, and other categorical variables where you expect no variations.
- `EMAIL`: Matches only the id part of the email before the @ character.
- `PINCODE`: Matches pin codes like xxxxx-xxxx with xxxxx.
- `NULL_OR_BLANK`: By default Zingg marks matches as
- `TEXT`: Compares words overlap between two strings.
- `NUMERIC`: Extracts numbers from strings and compares how many of them are the same across both strings.
- `NUMERIC_WITH_UNITS`: Extracts product codes or numbers with units, for example 16gb from strings and compares how many are same across both strings.
- `ONLY_ALPHABETS_EXACT`: Only looks at the alphabetical characters and compares if they are exactly the same.
- `ONLY_AlPHABETS_FUZZY`: Ignores any numbers in the strings and then does a fuzzy comparison.

You can change the type of a field or column by 

- First, selecting the column from the drop down menu beneath `column`,
- Second, selecting the type from the drop down menu beneath `Type`,
- Third, click the button `Change Type` to apply the change.

You can see the current setting for each column below the text: `Settings that will be used during active learning`.

Once you are happy, you can click the `Start training` button to start the "active learning" part of the deduplication process.

## Active Learning (aka Marking Pairs)

The goal of deduplication is to build an underlying "model" which for a pair 
of records can indicate whether or not they are duplicates. In order to build such a model, the algorithm needs some examples of pairs of records that are duplicates and some examples of pairs of records that are not duplicates. This is where the active learning part comes in.  

The algorithm works in a number of *rounds*.  In each round the algorithm presents you with a number of record pairs (typically around 20 pairs).
For each pair you should indicate whether this pair is

- `is a match`: the two records in the pair are duplicates of each other.
- `is not a match`: the two records in the pair are not duplicates of each other.
- `unsure`: you are unsure whether the two records in the pair are duplicates of each other.

Once you have labelled all the record pairs in this round, you should scroll back
up and click the `Update and give new pairs` button. This will update the way the algorithm goes about selecting the next pairs to present to you and it will present you with new pairs to label.

> Note: depending on the dataset size it may take quite a while for new pairs to be presented to you.

From the second round onwards, the algorithm will also tell what *it* thinks about a given pair and how sure it is about its prediction.

Once you have labelled sufficient pairs, you can go on to the next step by clicking the `Finish labelling, go to clustering` button.

> Note: any labels you gave to pairs in the last round will be ignored.

> Note: if model building was not successful, you will be shown a message, and you should label some more pairs.


## Merging Clusters

Once the model has been built, the algorithm will use it to cluster the records in the dataset.  This means that it will group together records that it thinks are duplicates of each other.

These clusters will be shown to you on the `Found Clusters` page.

> Only five clusters are shown per page. You can navigate through the results by clicking the `Previous results` and `Next results` buttons.

Sometimes, it may be useful to keep the values of certain fields unaltered during the merging of records.  At the top of this page you can select the fields that you want to keep unaltered during the merging process.  This is typically useful when fields have a primary key, and you want to know the original record.

The results (i.e. the proposed clusters) can be sorted in various ways:

- `Number of records in a cluster`: larger clusters will appear first.
- `Cluster confidence score`: clusters with a higher overall confidence will appear first.
- `Lowest similarity score`: the clusters with the lowest similarity score will appear first.
- `Highest similarity score`: the clusters with the highest similarity score will appear first.

> Note: a similarity score is a value between 0 and 1 that indicates how similar two records are according to the model. A score of 0 means that the two records are completely dissimilar, a score of 1 means that the two records are extremely likely to refer to the same real-world entity. It is import to remark that a similarity score of 1 does *not* mean that the two records are identical.

> Note: the model assigns a similarity score to each pair of records.
> When a cluster consists of exactly two records, then the `Cluster confidence score` and `Lowest similarity` and `Highest similarity` scores will be the same as the similarity score of the pair of records. However, when a cluster consists of more then two records, the `Lowest similarity score`  is the similarity score of the two records that are least similar (according to the model). The `highest similarity score` is the similarity score of the two records that are most similar (according to the model). The `Cluster confidence score` is the average similarity score of all pairs of records in the cluster.

For each cluster you have the following options:

- Don't change anything. This is done by **unchecking the checkbox** `Apply Changes!` at the top of the cluster card.
- Select a number of records to apply changes to. This is done by selecting the checkbox next to the record. The changes you can make are
  - keep the same number of records but change all the values that you didn't mark as "primary key fields" to the value in the record below it. You can edit the proposed values if you wish.
  - collapse the cluster to a single record. In this case, make sure to supply values for each field, including the fields that you marked as "primary key fields".

After you have gone through all the records on **all** the pages you can click the `Confirm clusters` button to apply the changes to the dataset.

> **Warning**: `Confirm clusters` will apply **all** the changes to the dataset, not just the ones on the current page.
















