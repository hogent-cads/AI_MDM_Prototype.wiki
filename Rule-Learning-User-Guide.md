# Rule Learning: User Guide

In this part of the guide we explain in detail the different settings that can be applied to the rule learning algorithm.

## Algorithm Settings

### Selecting Columns Participating in Rule Finding

By default, the `Rule Finding` functionality will use all columns to find 
(approximate) functional dependencies. However, there are some good reasons to 
**exclude** some columns from the rule finding process:

- the column may consist mainly of missing values;
- the column may be dominated by a single value;
- the column may (almost) be a unique identifier for each row.

In each of these cases it is unlikely that the column will be useful in finding
approximate functional dependencies.

The `Rule Finding` functionality allows you to exclude columns from the rule
by clicking open the `Exclusion setting` menu.
Using three sliders you can change the setting for each of the three above cases.
Once a column satisfies at least one criterion for exclusion, it will be shown 
in the overview and the matching criterion will be highlighted.

By default, each column satisfying at least one criterion is selected.
You can change the selection by clicking next to the column name.
By clicking `Exclude selected columns` you can move the selected columns
to the field/selection box below `Columns that are excluded for rule learning`.
You can also manually add columns to this field/selection box.

### Rule Quality Settings

In the `Basic Settings` area you can choose

- The algorithm that will be applied to find rule.
  - `FPG-FD` is an algorithm developed by the authors of this tool that uses the FP-Growth algorithm to find approximate functional dependencies.
  - `Pyro` is another algorithm to find approximate functional dependencies described in [this paper](https://www.vldb.org/pvldb/vol11/p759-kruse.pdf).

When using the `FPG-FD` algorithm, you can also choose the following settings:

- `Rule length`: The maximum length of the rules that will be found. E.g. when this value is set to `3`, the algorithm will find rules of the form `A -> B` and `A,B -> C`. 
  - The rules will always have a single **consequent**, i.e. the right-hand side of the rule will always consist of a single column.
  - The number of columns on the left hand side will be at most `Rule length - 1`.
- `Speed`: This is a value between `0` and `1` that (partially) determines the speed of the algorithm. A higher value will typically result in a faster algorithm, but it may also result in some rules not being found, that would have been found with a lower `speed` value.
- `Minimum confidence`: this value between `0` and `1` determines the minimum confidence of the rules that will be shown.
  - The **confidence** of a rule is defined as the fraction of the rows for which the (value) mapping of the rule holds. Stated otherwise, it is the fractions of the rows for which the values in the columns on the left hand side correctly predict the right hand side. 
  - For error detection and correction you typically want a fairly large value for the minimum confidence, e.g. `0.9` or `0.95`.
- `Quality`: this is a value between `0` and `5` that acts as a kind of "star rating" for the rules.
  - The `quality` is the **c-metric** as defined in [this master's thesis](https://documentserver.uhasselt.be/handle/1942/35321).

> Definition of  **Speed**. The FPG-FD algorithm starts with a call to the FP-growth algorithm on a one-hot encoded form of the dataset. The FP-growth algorithm itself is an algorithm to find "frequent itemsets", i.e. combinations of "values" that often occur together.  E.g. `A_a1,B_b2 -> C_c3` means that a value of `a1` in column `A` and a value of `b2` in column `B` often leads to a value of `c3` in column `C`.  Such a rule is called a *value rule*, and this one is associated with a (possible) *column rule* `A,B -> C`. 
> 
> The *support* of a value rule is the fraction of the rows in the dataset that have the particular values in the antecedent of the value rule. E.g. if there are a 1000 rows, and 10 of them contain the combination of values `a1` in column `A` and `b2` in column `B`, then the support of the value rule `A_a1,B_b2 -> C_c3` is 10/1000 or 1 percent.  For each (possible) column rule we take the sum of all the supports of all the value rules associated with this column rule. If this sum is lower than the value of `speed` then this possible column rule is discarded, and it will never be reported.
>
> The rationale is that when the total support of all the value rules found is small, that the resulting column rule will not be very useful as it either will consist of mappings that have very small support and hence the mapping will be very scattered.

> Definition of **Quality**. The quality (or c-metric) combines three measures for a rule into a single number.
>
> - The **g3** metric, which is derived from the `g3'` metric which in turn is derived from  `G3`.  Given an approximate functional dependency $X \rightarrow Y$, `G3` is defined as follows: "it is the minimum number of rows that needs to be changed (or removed) so that the confidence of $X \rightarrow Y$ is $100\%$. Hence, the value of `G3` is between $0$ and the number of rows minus the number of different values in $X$ ($n - |X|$). We can normalize to get `g3'`: $g_3' = \frac{G_3}{n - |X|}$. Finally, we can invert to get `g3`: $g_3 = 1 - g_3'$. A rule with a confidence of 100% has a `g3` value of $1$.
> - The **fi** metric, which stands for "Fraction of Information". The `fi` metric of an approximate functional dependency $X \rightarrow Y$ stands for the relative drop in uncertainty in $Y$ given $X$, where the uncertainty is measured using the (conditional) entropy. More in particular:
$$FI(X \rightarrow Y) = 0\  \mathrm{if}\ |\mathrm{dom}(Y)| = 1$$ and  
$$FI(X \rightarrow Y)= \frac{H(Y) - H(Y|X)}{H(Y)}\ \mathrm{otherwise}.$$
> In this formula
$$H(Y) = - \sum_{y \in \mathrm{dom}(Y)} p(y) \log p(y)\quad \mathrm{and} \quad H(Y|X) = - \sum_{xy \in \mathrm{dom}(XY)} p_{xy} \log \frac{p_{xy}}{p_x}$$
> - Finally, there is the "reliable fraction of information" or `RFI` which is meant to combat the fact that `FI` systematically overestimates the dependency between $X$ and $Y$, especially when $X$ has a large domain. Unfortunately, the calculation of the RFI-metric is very computationally expensive, so you have to try and avoid its calculation if possible.


When selecting the `Pyro` algorithm, the following settings are available:

- `Minimum confidence`: same as for the `FPG-FD` algorithm.
- `Quality`: same as for the `FPG-FD` algorithm.

The `Advanced Settings` area allows you to change the following settings:

- `Minimum number of records for a mapping of a rule`. The FPG-FD algorithm starts with a call to the FP-growth algorithm on a one-hot encoded form of the dataset. The FP-growth algorithm itself is an algorithm to find "frequent itemsets", i.e. combinations of "values" that often occur together. The `minimum number of records` setting determines the minimum number of records that a combination of values must occur in to be considered a "frequent itemset". The default values is `3`.
  - The reason `3` is the default value is because a value mapping that has fewer than three occurrences is not useful for error detection.
  - If you change this to a higher value, the algorithm will (probably) run faster, but it may possibly miss some rules that it would otherwise have found.
- `g3_threshold`: A rule will only be shown if its `g3` value is higher than this threshold.
- `fi_threshold`: A rule will only be shown if its `fi` value is higher than this threshold.  Both these thresholds are used to more quickly discard rules without having the calculate the value of the c-metric which may involve having to calculate the RFI-metric which is computationally expensive.


## Found Rules

The `Found Rules` page shows the rules that have been found.

Beneath `Choose rules to give suggestions` you can see each rule that has been found. You can sort the rules according to their confidence.  By selecting one or more rules by clicking the checkbox next to the rule, you can use these rules to give suggestions for error correction.

Below this list you find two buttons:
- `Give Suggestions` will use the **selected** rules to give suggestions for error correction. These suggestions will be shown on the `Suggestions` page.
- `Download Selected Rules` will download the selected rules as a file in JSON-format.

In order to help you decide which rules to use you can more information about each rule by selecting the rule in the dropdown menu below `More info about a rule:`. This will show you the following information:
-  `Found Mapping`: for each combination of the values in the LHS of the rule the most common corresponding RHS value is shown. The columns `__SUPPORT_LHS` and `__SUPPORT_LHS_AND_RHS` show the support of the LHS and the combination of the LHS and RHS respectively.  

> The support of the LHS is the number of times the LHS appears in the dataset. The support of the LHS and RHS is the number of times the combination of the LHS and RHS appears in the dataset.  The confidence of a rule is hence equal to the support of the LHS and RHS divided by the support of the LHS.

Beneath `Rows that do not comply with the found mapping` all the rows that do not comply with the found mapping are shown. For your convenience, also the `Row in the data` is shown. This is the row number in the original data set. 

> Note: you can filter these columns to limit the number of rows that is shown.

It may happen that a rule hasn't been found that you believe should exist in the dataset.
Below `Validate own rule` you can create a rule by adding columns in the drop down box below `Choose the antecedent set`.  After choosing the consequent column in `Choose the consequent column` you can click `Validate own rule` to compute the value mapping and the confidence for this rule.  You get the same information as for the found rules:
- The mapping that was found, beneath `Most likely mapping`.
- The rows that do not comply with this mapping, beneath `Rows that do not comply with the found mapping`.

If you are happy and would like this rule to give suggestions for error correction, you can click `Add own rule to suggestions`.  This will add the rule to the list of rules that can be used to give suggestions for error correction, i.e. it will move the rule into the list of rules beneath `Choose rules to give suggestions`.

## Suggestions

The `Suggestions` page shows the suggestions that have been found. For each suggestion you can see
- the `Row in the data` which is the row number in the original data set;
- the `__BEST_RULE` which is the rule that was used to generate the suggestion. The suggestion is always for the consequent column of the rule;
- the `__BEST_PREDICTION` which is the value that was predicted for the column that was corrected;	
- the `__ACTUAL_RHS` which is the value that is currently present in the RHS column.

> **How are suggestions generated?** 
> This side note describes the algorithm behind the generation of suggestions.
>
> The input to this algorithm is a set of rules, and a dataset.  The output is a set of suggestions for error correction.
>
> The main issue is that different rules may give different suggestions for the same row.
> The underlying idea of the algorithm is to give that suggestion that **maximizes the number of rules that will be satisfied after the correction**.
> 
> The algorithm starts by gathering all the rows of the dataset that *might* need correcting according to at least one of the rules.
> Then the following algorithm is executed.
> ```
> for each row r that might need correcting:
>   best_rule = None; best_score = -infinity
>   for each column rule cr:
>     score = 0
>     adapted_row = apply suggestion made by cr to r
>     for each column rule cr2:
>       if cr2 is satisfied by adapted_row:
>         score = score + 1
>       else:
>         score = score - 1
>     if score > best_score:
>       best_score = score
>       best_rule = cr
>
>   remember best_rule as the rule that should be used to correct r
>```
>
> As you can see, this algorithm can become quite slow when a lot of rules are involved. The number of rows will typically grow and the algorithm itself is quadractic in the number of rules. If you find that the algorithm is too slow it may help to reduce the number of rules that are used to generate suggestions.


You should look carefully at the given suggestions and decide which ones you deem to be "correct". You can select a suggestion by clicking the check box next to it.

By clicking the `Apply the selected suggestions button` you can apply the selected suggestions to the dataset.  This will replace the values in the RHS column with the predicted values.

After applying the suggestions some more buttons will appear:

- `Update rules`: this will take you back to the previous screen, but the rules will be updated to reflect the changes that were made to the dataset.
- `Download modified dataset` will download the modified dataset as a CSV file.


