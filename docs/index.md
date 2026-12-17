# BST260 Final Project

Welcome to my BST260 Final Project! This website presents two analyses
run on two data sets.

------------------------------------------------------------------------

National Center for Health Statistics Natality: [This
project](https://christinesyuan.github.io/finalproject/articles/agemorbidity.html)
investigates the relationship between paternal age and maternal
morbidity. We find that the association changes from positive to
negative after adjusting for confounders, and that there is a slight
protective effect of paternal age. We also find evidence of a non-linear
relationship between paternal age and maternal morbidity, with maternal
morbidity odds decreasing at younger paternal ages and increasing at
older ages.

![Maternal Age, Paternal Age, Maternal Morbidity](images/nchs1.png)

Maternal Age, Paternal Age, Maternal Morbidity

------------------------------------------------------------------------

National Health and Nutrition Examination Survey (NHANES): [This
project](https://christinesyuan.github.io/finalproject/articles/sleepbp.html)
looks at the relationship between sleep duration and blood pressure in
U.S. adults over age 20. We find no significant association when
systolic blood pressure is modeled as a continuous outcome, but find
evidence of a non-linear relationship with sleep and blood pressure. An
additional ordinal regression model shows that each additional hour of
sleep is associated with approximately 4.6% lower odds of being in a
higher blood pressure category (OR = 0.954, p = 0.0177), suggesting
categorical data is favorable both for ease of interpretation and being
able to capture the non-linear relationship.

![Sleep Duration and Systolic Blood Pressure](images/nhanes1.png)

Sleep Duration and Systolic Blood Pressure

------------------------------------------------------------------------

AI Use Statement: Generative AI tools were only used for minor coding
assistance, such as identifying R functions to help recode variables.
All statistical analyses, interpretation of results, conclusions, and
building of this website were completed by me.
