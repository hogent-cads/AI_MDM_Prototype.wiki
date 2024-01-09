# Data Cleaning: User Guide

In this part of the guide we detail the different options of the `Data Cleaning` functionality.

The `Data Cleaning` functionality consists of three main parts:

- **Structure Detection**. Detect structure in a single column and use this to detect errors by identifying values that deviate from the detected structure.
- **Fuzzy Matching**. Cluster values in a column together based on different similarity measures.
- **Cleaning Pipelines**: Construct your own cleaning pipeline to apply to a column.

## Structure Detection

On the `Structure Detection` tab, you must first choose a column to analyze.
This is done by choosing the column from the dropdown menu.

By default, the detected structure will only contain alphanumeric characters.  
A letter is represented as an `X` and a digit is represented as a `9`.
E.g. the value `abc:123` will be represented as `XXX999`.

However, the drop down menu below `Select the characters you want to keep in the pattern`
shows all the characters that are present in the column that are not alphanumeric.
You can select any number of these characters to be included in the detected patterns.
E.g. if you have selected the `:` character, then the value `abc:123` will be represented as `XXX:999`.

When the `Compress the found patterns` checkbox is selected, then the patterns will be compressed.
This means that multiple consecutive occurrences of the same character in a pattern will be replaced
by a single occurrence of that character. E.g. the pattern `XXX:999` will be compressed to `X:9`.


The patterns found in the column are displayed below the text `The found patterns are:`.
Next to each pattern a `percentage` is displayed. This percentage indicates how many values in the column
satisfy the pattern. You can sort in ascending or descending order by clicking on the `percentage` header.

By clicking next to a pattern, the rows in the dataset that satisfy the pattern (in the selected column)
are displayed. This part of the interface is editable, so any changes you make here will be reflected in the
dataset when you click the `Save changes` button.

## Fuzzy Matching

**Fuzzy matching** is a process of looking (often at the column level) at the values of records from a dataset in order to group (or 'cluster') similar values. Fuzzy matching uses algorithms to compare these values based on certain criteria, such as string similarity or phonetic similarity, and assigns a similarity score to these values.

> Note on the difference between *Fuzzy Matching* and *Deduplication*.
> The tool also offers a **Deduplication** functionality, which works on the *row* (or *record*) level.  The fuzzy matching functionality works at 
> the individual *column* (or *field*) level.

Before you can use the `Fuzzy Matching` functionality, you must first select a column to analyze. This is done by choosing the column from the dropdown menu.

The `Fuzzy Matching` functionality offers a number of different algorithms to cluster values together. These algorithms are:

- `fingerprint` 
- `phonetic-fingerprint`
- `ngram-fingerprint`
- `levenshtein`

#### Fingerprint

The **fingerprint** method generates a "fingerprint" or key from a string value
by performing the following steps in order on the string value:
- leading and trailing whitespace is removed
- all characters are converted to lowercase
- all punctuation and control characters are removed
- extended western characters are normalized to ASCII
- split the string into whitespace separated tokens
- the tokens are sorted and duplicates are removed
- the tokens are joined back together with a single space between them

Two strings end up in the same cluster if their fingerprints are identical.

This method requires no additional parameters.

This method tends to produce very little false positives, but may miss some duplicates.

#### Phonetic Fingerprint

With **phonetic fingerprinting** one tries to transform tokens into the way they are pronounced.  The main idea is that words that sound similar will end up having the same key, and hence will be clustered together.  Phonetic fingerprinting is useful when you expect lots of errors due to people not knowing how to spell a word after hearing it, e.g. this can be the case when you have a column with names in it.

The implementation in the tool uses the **double metaphone** algorithm, 
which transforms the string into a tuple of strings (where the second string 
is empty if it is identical to the first string). The implementation of the 
double metaphone algorithm is provided by the [Python metaphone package](https://pypi.org/project/Metaphone/).


This method requires no additional parameters.

#### N-gram Fingerprint

The $n$-gram fingerprint method also generates a fingerprint from a string value, but employs $n$-grams to do so.

In particular, the $n$-gram fingerprint method performs the following steps in order on the string value:
- all characters are converted to lowercase
- punctuation, whitespace and control characters are removed
- normalize extended western characters to ASCII
- string $n$-grams are computed
- the $n$-grams are sorted and duplicates are removed
- the sorted $n$-grams are joined back together without any separator between them

Two strings end up in the same cluster if their fingerprints are identical.

When using the $n$-gram fingerprint method you must specify the $n$ to use 
in the $n$-grams.

Using a large value for $n$ will yield very similar results to the "original" fingerprint method, but using a small value for $n$ may find clusters that the "original" fingerprint method misses, but this will come at the cost of more false positives.

> Note: the **$n$-grams** of a string are all the substrings of length $n$ that can be formed from the string. E.g. the 2-grams of the string `abc` are `ab` and `bc`.

#### Levenshtein

The **edit** or **Levenshtein distance** between two strings is the minimal number of  "changes", "insertions" and "deletions"  needed to convert one string
into the other.

The edit distance is good at recognizing small typos and misspellings.

When the `levenshtein` cluster method is selected, you will need to 
specify values for the following two parameters:
- `radius`: this value represents the maximum edit distance between two values in order for them to be clustered together. Stated otherwise, two values will be clustered together if their edit distance is less than or equal to the radius.
- `block size`: this is a rather technical parameter that is used to control the speed of the clustering process. The higher the block size, the faster the clustering process will be, but with a high value for `block size` the clustering may miss pairs of strings that should be clustered together.

> Note: without "blocking" the number of comparisons for a $n$ strings is $n(n-1)/2$. Even for smallish datasets this number of comparisons quickly becomes prohibitive. E.g. when $n=5000$, the number of comparisons is approximately 
> 12.5 million! With "blocking" only strings within the same block are compared to each other. Two strings belong to the same block when they share a substring 
> of length (at least) `block size`.

Increasing the `radius` will cluster more strings together.

### Merging Clusters

After hitting the `Cluster` button, the found clusters are shown *on multiple pages*.

You can sort the clusters on the number of *distinct* values in the cluster. 
You can choose to sort in increasing or decreasing order.

You will see five *cluster cards* per page.  Each cluster card shows the
the different values in the cluster, together with the number of times each value occurs in the column. 

There is a `merge` checkbox, as well as a `New value` text box.

- If the `merge` checkbox is *not* checked, then nothing will be changed to the values in this cluster.
- If the `merge` checkbox *is* checked, then the values that are selected will be merged into a single value.  The value that will be used is the value in the `New value` text box.

If you hit the `Apply Clusters` button then **all** changes will be applied to the dataset, not just the ones on the current page! You can then start a new clustering process.

> Note: a particular value may **appear in more than one cluster**. If you give this value multiple "new" values, it is essentially random which one will be used.


## Cleaning Pipelines