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
> $$
> FI(X \rightarrow Y) = \begin{cases} 0 & \text{if } |\mathrm{dom}(Y)| = 1 \\ 
\frac{H(Y) - H(Y|X)}{H(Y)} & \text{otherwise} \end{cases}
> $$
> In this formula
> $$
> H(Y) = - \sum_{y \in \mathrm{dom}(Y)} p(y) \log p(y)\quad \text{and} \quad H(Y|X) = - \sum_{xy \in \mathrm{dom}(XY)} p_{xy} \log \frac{p_{xy}}{p_x}
> $$
> - Finally, there is the "reliable fraction of information" or `RFI` which is meant to combat the fact that `FI` systematically overestimates the dependency between $X$ and $Y$, especially when $X$ has a large domain. Unfortunately, the calculation of the RFI-metric is very computationally expensive, so you have to try and avoid it its calculation if possible.


When selecting the `Pyro` algorithm, the following settings are available:

- `Minimum confidence`: same as for the `FPG-FD` algorithm.
- `Quality`: same as for the `FPG-FD` algorithm.

The `Advanced Settings` area allows you to change the following settings:

- `Minimum number of records for a mapping of a rule`. The FPG-FD algorithm starts with a call to the FP-growth algorithm on a one-hot encoded form of the dataset. The FP-growth algorithm itself is an algorithm to find "frequent itemsets", i.e. combinations of "values" that often occur together. The `minimum number of records` setting determines the minimum number of records that a combination of values must occur in to be considered a "frequent itemset". The default values is `3`.
  - The reason `3` is the default value is because a value mapping that has fewer than three occurrences is not useful for error detection.
  - If you change this to a higher value, the algorithm will (probably) run faster, but it may possibly miss some rules that it would otherwise have found.
- `g3_threshold`: A rule will only be shown if its `g3` value is higher than this threshold.
- `fi_threshold`: A rule will only be shown if its `fi` value is higher than this threshold.  Both these thresholds are used to more quickly discard rules without having the calculate the value of the c-metric which may involve having to calculate the RFI-metric which is computationally expensive.


