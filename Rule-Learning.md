# Rule Learning

## Introduction

In this part of the quick start guide we will guide you through a typical usage of the "Rule Learning" functionality of the application.

The goals of the rule learning functionality are twofold:

1. Learn association rules, or (approximate) functional dependencies from a dataset
2. Use these rules to find possible mistakes in the dataset and to suggest corrections.

[[/images/select-rule-learning.png|Selecting the rule learning functionality]]

## Selecting a Dataset

As with any functionality of the application, the functionality is only available if a dataset is selected. A dataset can be selected by clicking the `Browse files` button and navigating to the directory containing the dataset. The dataset must be in CSV format.

## Description of the Dataset

In this quick start guide we will use a synthetic dataset. The main 
advantage of using a synthetic dataset is that we know the "correct"
approximate functional dependencies that are present in the data. Thus, we can check whether the tool is able to find these dependencies and whether it is able to suggest the correct corrections.

The dataset we will use contains 7 columns, all containing categorical variables. The columns are simply named `a` through `g`. The dataset has 1000 rows.

Columns `a` through `e` contain values of the form `a_zero`, `a_one`, etc.
Columns `f` and `g` contain integer numerical values. The ranges are as follows:

- column `a`: 3 values, `a_zero`, `a_one`, `a_two`
- column `b`: 6 values, `b_zero`, `b_one`, ..., `b_five`
- column `c`: 8 values, `c_zero`, `c_one`, ..., `c_seven`
- column `d`: 2 values, `d_zero`, `d_one`
- column `e`: 8 values, `e_zero`, `e_one`, ..., `e_seven`
- column `f`: 11 values. Integers between 0 and 10.
- column `g`: 21 values. Integers between 0 and 20.


> The dataset can be downloaded from [here](https://raw.githubusercontent.com/hogent-cads/AI_MDM_Prototype/main/data/wiki/example-dataset-rule-learning.csv).

The dataset has the following structure:

- columns `a` and `b` together determine column `c` (i.e. `a,b -> c`).
  - More specifically, `c` is the "sum" of the values in `a` and `b`, e.g. if the value in column `a` is `a_one` and the value in column `b` is `b_two`, then the value in column `c` is `c_three`.
- column `c` in turn determines column `d` (i.e. `c -> d`).
    - More specifically, `d` is `d_zero` is `c` is "even" and `d_one` if `c` is "odd".
- column `e` is such that the "sum" of the values in columns `c` and `e` equals "7".
  - E.g. a value of `c_one` in column `c` will (or should) be accompanied by a value of `e_six` in column `e`.
- columns `f` and `g` are independent of the other columns.

In this dataset a small percentage of the values in columns `c` and `d` have been randomly changed into a different value. These changes are considered to 
be the mistakes in the dataset. It is these mistakes that we want to find and correct.

This dataset contains the following (approximate) functional dependencies:

- `a,b -> c`, but also `a,c -> b` and `b,c -> a`
- `c -> d` and thus also `a,b -> d`
- `c -> e`, but also `e -> c` and thus also `e -> d`
- `a,b -> e`, but also `a,e -> b` and `b,e -> a`


## Running the Rule Learning Functionality

After selecting the dataset with `Browse files` you will see the following screen:

[[/images/rule-learning-initial-screen.png|Initial screen of the rule learning functionality]]

Here, we can see that the dataset has been loaded correctly.

> It is always a good idea to check if the dataset has been loaded correctly before proceeding.

Switching to the `Rule learning` tab will yield the following screen where 
you can choose the settings to apply to the rule learning algorithm.

[[/images/rule-learning-settings.png|Rule Learning Settings]]

For now, we will only change the `Speed` setting to `0.60` and then  click the `Analyse Data` button at the bottom of the page to start the learning process.  Setting the `Speed` to a lower value will cause the algorithm to work more thoroughly (and hence slower), but it will potentially find more rules.

> The settings are explained in detail in the User Guide section of this wiki.

When the algorithm has finished you should see a screen similar to the one below:

[[/images/rule-learning-results.png|Rule Learning Results]]

The most important part of the page can be seen below `Found rules`. 
These are the rules that were discovered by the algorithm.
Next to each rule you can see the **confidence** of each rule.

> The confidence of a rule is the percentage of rows in the dataset that satisfy the rule.

On the right side of the screen you can find more information about the 
individual rules. You can see:

- The **mapping** that was created for the selected rule, which in the screenshot above is `a,b -> c`. E.g. you can see that the algorithm discovered that `a_one` and `b_five` always leads to `c_six`. In this case you can see that the combination `a_one` and `b_five` occurs 50 times (`__SUPPORT_LHS`) and that is was always followed by `c_six` 50 times (`__SUPPORT_LHS_AND_RHS`). However, on the third row, we can see that the combination `a_one` and `b_one` lead to `c_two` 52 times out of 54. The two rows where this isn't the case are potential errors in the dataset.
- Rows in the dataset that do not comply with this mapping. E.g. the top row shows a row that contains `a_two` and `b_four` that is mapped to `c_four` where the mapping above will tell you that this should be `c_six` (although this is not visible on the screenshot above). 

 Once you are satisfied that at least some of the rules found by the algorithm are correct and you want to use them to get suggestions for corrections, you can select these rules and then click the `Give Suggestions` button.

[[/images/rule-learning-selecting-rules.png|Rule Learning Selecting Rules]]

After running for a (little) while, the application will present you with a list of suggestions for corrections.

[[/images/rule-learning-suggestions-page.png|Rule Learning Suggestions]]

For each suggestion you can see:
- The "best" rule that was applied for this suggestion `__BEST_RULE`.
- The "best" prediction made by this rule: `__BEST_PREDICTION`.

If you select one of those suggestions, the value in the consequent column (i.e. the column on the right of the `=>`) will be replaced by the value in the `__BEST_PREDICTION` column.  (This will only happen after you click the `Apply the selected suggestions` button.)

You can (and should) look at the suggested suggestions and decide which one you want to apply to your dataset. You can the click the `Apply the selected suggestions` button to apply the selected suggestions to your dataset.

After doing this you can either

- Update the rules, by clicking the `Update rules` button.
- Or, you can download the modified dataset.

[[/images/rule-learning-after-applying-some-suggestions.png|Rule Learning After Applying Some Suggestions]]

When you click the `Update rules` button you will be returned to the screen where the found rules are shown, but they will have their statistics updated according to the modified dataset.

You can then once more go through the process of selecting some rules to get suggestions, and applying these suggestions to the dataset until you are satisfied with the results.

If we do this for this synthetic dataset, then we should be able to correct "all" the errors in the dataset by selecting all the rules and applying all the suggestions.