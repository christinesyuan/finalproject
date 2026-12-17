# Does Paternal Age Increase Maternal Morbidity?

## Abstract

Paternal age and its effects on pregnancy outcomes is not often studied.
We seek to evaluate the effects of increasing paternal age on maternal
morbidity, defined as the occurrence of at least one of five
complications, including maternal transfusion, severe perineal
laceration, uterine rupture, unplanned hysterectomy, or intensive care
unit admission. We use the 2025 National Center for Health Statistics
Natality data to examine this relationship. Using logistic regression
and accounting for maternal and paternal demographic, socioeconomic, and
health characteristics, we find that although the unadjusted model shows
a harmful association of increasing paternal age, the association
becomes protective after adjusting for potential confounders. We also
find evidence of a nonlinear, U-shaped relationship, with the odds of
maternal morbidity decreasing at younger paternal ages before increasing
at older ages. These findings suggest that the relationship between
paternal age and maternal morbidity is complex and may be influenced by
other parental characteristics, hypothesized to be socioeconomic status
that comes with increasing age. Since our findings contradict some
existing literature, I suggest researchers form their own inferences and
account for variables we were unable to truly account for, such as
income.

## Background

The average age of first-time parents is increasing. We often look to
maternal age for reproductive and pregnancy outcomes. But what about the
father? While the effects of advanced maternal age on fertility and
pregnancy complications have been extensively studied, paternal age has
received comparatively less attention ([Wiener-Megnazi, Auslender, and
Dirnfeld 2012](#ref-Wiener-Megnazi2012)). However, some studies suggest
paternal age may also influence maternal health. In a large US
population-based cohort study, Khandwala et al.
([2018](#ref-Khandwalak4372)) found that advanced paternal age was
associated with increased odds of gestational diabetes, as well as
several adverse natality outcomes. These findings motivate further
investigation into the relationship between paternal age and maternal
morbidity, especially given the limited research on paternal
contributions to maternal health outcomes.

## Data Provenance

The full data set is available in the [National Vital Statistics System:
Birth Data](https://www.cdc.gov/nchs/nvss/births.htm) website, which
includes United States birth data for each year. Also available is a
[data
dictionary](https://ftp.cdc.gov/pub/Health_Statistics/NCHS/Dataset_Documentation/DVS/natality/UserGuide2025.pdf).
For this project, the data is obtained from 2025 in a txt file. This txt
file was then converted to parquet, and our desired columns of variables
were chosen, before being converted to rda, for storage purposes.

Our response variable is maternal morbidity, which is defined as if the
mother experienced maternal transfusion, third or fourth-degree perineal
laceration, ruptured uterus, unplanned hysterectomy, and admission to an
intensive care unit. We create our response variable as a binary
variable, 1 if any of the above are true, and 0 otherwise. Our primary
explanatory variable is paternal age, coded in two ways. FAGECOMB is the
continuous option, from 09 to 98, and 99 as unknown. FAGEREC11 is the
ages recoded into decades. To be able to achieve valid inference
approaching father’s age, we replace 99 with NA in a new variable called
“FatherAge”.

We had to recode the rest of the variables as well, including maternal
age, maternal race, maternal education, maternal BMI, maternal smoking,
pre-pregnancy diabetes, pre-pregnancy hypertension, previous preterm
birth, maternal WIC, and paternal education and race. A few of these
variables had too many levels and would result in too large of a model,
so we had to condense some categories, such as education. Many of these
variables were simply factored so we could run logistic regression on
it. Additionally, many numeric variables would have an arbitrary number
such as 99 represent unknown values, so we had to replace those with
their own category or with NA.

Code

``` r

# Packages
library(NHANES)
library(dplyr)
```


    Attaching package: 'dplyr'

    The following objects are masked from 'package:stats':

        filter, lag

    The following objects are masked from 'package:base':

        intersect, setdiff, setequal, union

Code

``` r

library(ggplot2)
library(tidyr)
library(MASS)
```


    Attaching package: 'MASS'

    The following object is masked from 'package:dplyr':

        select

Code

``` r

library(finalproject)
library(car)
```

    Loading required package: carData


    Attaching package: 'car'

    The following object is masked from 'package:dplyr':

        recode

Code

``` r

# Reading Data
data("NCHSNatality", package = "finalproject")

# Recoding Variables

NCHSNatality <- NCHSNatality %>% 
  mutate(
    Morbidity = ifelse(if_any(c(MM_MTR, MM_PLAC, MM_RUPT, MM_UHYST, MM_AICU), ~ .x == "Y"), 1, 0), 
    FatherAge = ifelse(FAGECOMB == 99, NA, FAGECOMB), 
    MaternalAgeGroup = case_when(MAGER < 20 ~ "<20", MAGER < 30 ~ "20-29", MAGER < 35 ~ "30-34", MAGER < 40 ~ "35-39", MAGER < 50 ~ "40-49", MAGER == 50 ~ "50+", TRUE ~ NA_character_),
    MaternalRace = factor(MRACEHISP, levels = 1:8, labels = c("White", "Black", "AIAN", "Asian", "NHOPI", "Multiracial", "Hispanic", "Unknown")),
    MaternalEducation = factor(case_when(MEDUC %in% 1:3 ~ "High school or less", MEDUC %in% 4:5 ~ "Some college or Associate", MEDUC == 6 ~ "Bachelor's", MEDUC %in% 7:8 ~ "Graduate/Professional", MEDUC == 9 | is.na(MEDUC) ~ "Unknown", TRUE ~ NA_character_)),
    MaternalBMI = ifelse(BMI == 99.9, NA, BMI),
    MaternalSmoking = factor(CIG_REC),
    PPDiabetes = factor(RF_PDIAB),
    PPHypertension = factor(RF_PHYPE),
    PreviousPretermBirth = factor(RF_PPTERM),
    PaternalEducation = factor(case_when(FEDUC %in% 1:3 ~ "High school or less", FEDUC %in% 4:5 ~ "Some college or Associate", FEDUC == 6 ~ "Bachelor's", FEDUC %in% 7:8 ~ "Graduate/Professional", FEDUC == 9 | is.na(FEDUC) ~ "Unknown", TRUE ~ NA_character_)),
    FatherRace = factor(FRACEHISP, levels = 1:8, labels = c("White", "Black", "AIAN", "Asian", "NHOPI", "Multiracial", "Hispanic", "Unknown")),
    MaternalWIC = factor(WIC))

NCHSNatality$MaternalSmoking[NCHSNatality$MaternalSmoking == "U"] <- NA
NCHSNatality$PPDiabetes[NCHSNatality$PPDiabetes == "U"] <- NA
NCHSNatality$PPHypertension[NCHSNatality$PPHypertension == "U"] <- NA
NCHSNatality$PreviousPretermBirth[NCHSNatality$PreviousPretermBirth == "U"] <- NA
NCHSNatality$MaternalWIC[NCHSNatality$MaternalWIC == "U"] <- NA
```

## Data Exploration

First, let’s look at missing data in every variable. Father’s age seems
to have the highest missingness at 9.3%. We could create a category for
unknown age, but for now, I want to preserve the continuous integrity of
the paternal age category. The rest of the data has very little percent
missingness, which suggests we are not in need of imputation and can
draw valid inferences.

Code

``` r

colMeans(is.na(NCHSNatality[, 21:33]))
```

               Morbidity            FatherAge     MaternalAgeGroup
             0.000000000          0.093209097          0.000000000
            MaternalRace    MaternalEducation          MaternalBMI
             0.000000000          0.000000000          0.021870779
         MaternalSmoking           PPDiabetes       PPHypertension
             0.004219901          0.004869350          0.004869350
    PreviousPretermBirth    PaternalEducation           FatherRace
             0.004869350          0.000000000          0.011596165
             MaternalWIC
             0.027509745 

Let’s examine the distribution of paternal age. Our data appears
approximately normal with a slight left skew, and a median and mean of
roughly 32 years old. We have a few outliers, considering how our
minimum age is 9 and maximum is 98; sensitivity analyses can be done
later to warrant their removal. We also have roughly 10% of our data as
missing.

Code

``` r

summary(NCHSNatality$FatherAge)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's
       9.00   27.00   32.00   32.18   36.00   98.00  337416 

Code

``` r

ggplot(NCHSNatality, aes(x = FatherAge)) + geom_histogram(binwidth = 5, fill = "darkslategray3", color = "white", na.rm = TRUE) + labs(title = "Distribution of Paternal Age", x = "Father's Age", y = "Number of Births") + theme_minimal()
```

![](agemorbidity_files/figure-html/unnamed-chunk-3-1.png)

As for maternal morbidity, only approximately 1.56% of mothers
experienced a morbidity-categorized event. We may have class imbalance
in our models that we use as a result. We should also analyze if certain
morbidity events are more likely as paternal age increases.

Code

``` r

table(NCHSNatality$Morbidity) / nrow(NCHSNatality)
```


             0          1
    0.98435686 0.01564314 

Visually, it appears that paternal age does not differ by maternal
morbidity; they look phenomenally similar. Additionally, when we look at
how maternal morbidity rate differs among paternal age groups, we see
they are also very similar, except for a increase in the 60+ category.
However, we cannot conclude anything thus far as there are very obvious
confounders, like the average mother’s age increasing as father’s age
increases.

Code

``` r

ggplot(NCHSNatality, aes(x = factor(Morbidity), y = FatherAge)) + geom_boxplot(fill = "darkcyan", na.rm = TRUE) + labs(title = "Paternal Age by Maternal Morbidity", x = "Maternal Morbidity", y = "Father's Age") + theme_minimal()
```

![](agemorbidity_files/figure-html/unnamed-chunk-5-1.png)

Code

``` r

NCHSNatality %>% filter(!is.na(FatherAge), !is.na(Morbidity)) %>%mutate(FatherAgeGroup = cut(FatherAge, breaks = c(0, 20, 30, 40, 50, 60, Inf), labels = c("<20", "20-29", "30-39", "40-49", "50-59", "60+"), right = FALSE)) %>% group_by(FatherAgeGroup) %>% summarise(MorbidityRate = mean(Morbidity), n = n(), .groups = "drop") %>% ggplot(aes(x = FatherAgeGroup, y = MorbidityRate)) + geom_col(fill = "darkcyan") + labs(title = "Maternal Morbidity Rate by Paternal Age", x = "Paternal Age Group", y = "Proportion with Maternal Morbidity") + theme_minimal()
```

![](agemorbidity_files/figure-html/unnamed-chunk-5-2.png)

Let’s also examine maternal age. An issue here is the MAGER varible has
individual years for every age except for if the mother is 50 and over,
in which they are lumped together in one category. This makes examining
mother’s age as a continuous variable impossible, and we’d be committing
serious statistical error if we did. Thus, we have to recode mother’s
age into a categorical form.

A majority of the mothers are in the 20-29 age category and decreasing
as age increases.

Code

``` r

ggplot(NCHSNatality, aes(x = MaternalAgeGroup)) + geom_bar(fill = "deeppink4") + labs(title = "Distribution of Maternal Age Groups", x = "Maternal Age Group", y = "Number of Births") + theme_minimal()
```

![](agemorbidity_files/figure-html/unnamed-chunk-6-1.png)

With maternal age, all age groups retain a similar rate of maternal
morbidity, except for the 50+ category, much like our paternal data.

Code

``` r

NCHSNatality %>% group_by(MaternalAgeGroup) %>% summarise(MorbidityRate = mean(Morbidity), n = n(), .groups = "drop") %>% ggplot(aes(x = MaternalAgeGroup, y = MorbidityRate)) + geom_col(fill = "hotpink4") + labs(title = "Maternal Morbidity Rate by Mother's Age", x = "Mother's Age Group", y = "Proportion with Maternal Morbidity") + theme_minimal()
```

![](agemorbidity_files/figure-html/unnamed-chunk-7-1.png)

Here, we can examine both paternal and maternal age at once. The biggest
difference between our lines tend to rely on the tails, but it is not
definitive whether or not we a large enough sample size towards the
ends. Maternal morbidity seems to decrease in most age groups as
paternal age increases; except for the 25-34 age group, which increases
sharply.

Code

``` r

NCHSNatality %>% mutate(MaternalAgeGroup = cut(MAGER, breaks = c(0, 25, 35, 45, Inf), labels = c("<25", "25-34", "35-44", "45+"), right = FALSE)) %>% group_by(FatherAge, MaternalAgeGroup) %>% summarise(MorbidityRate = mean(Morbidity), n = n(), .groups = "drop") %>% ggplot(aes(x = FatherAge, y = MorbidityRate, color = MaternalAgeGroup)) + geom_smooth(method = "loess", se = TRUE) + labs(title = "Paternal Age and Maternal Morbidity by Maternal Age", x = "Paternal Age", y = "Maternal Morbidity Rate", color = "Maternal Age Group") + theme_minimal()
```

    `geom_smooth()` using formula = 'y ~ x'

![](agemorbidity_files/figure-html/unnamed-chunk-8-1.png)

## Analysis

Let’s start by examining the relationship between paternal age and
maternal morbidity without adjusting for other variables, using paternal
age as a continuous variable. We see that without adjusting for
anything, father’s age significantly affects maternal morbidity (β =
0.003, p \< 0.00001).An additional year of paternal age is associated
with a 0.3% increase in the odds of maternal morbidity, on average,
holding all other covariates constant. However, we cannot use these
results without accounting for confounders.

Code

``` r

model1 <- glm(Morbidity ~ FatherAge, data = NCHSNatality, family = binomial)
summary(model1)
```


    Call:
    glm(formula = Morbidity ~ FatherAge, family = binomial, data = NCHSNatality)

    Coefficients:
                  Estimate Std. Error z value Pr(>|z|)
    (Intercept) -4.2472018  0.0217878 -194.93  < 2e-16 ***
    FatherAge    0.0029631  0.0006599    4.49 7.13e-06 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    (Dispersion parameter for binomial family taken to be 1)

        Null deviance: 524843  on 3282573  degrees of freedom
    Residual deviance: 524823  on 3282572  degrees of freedom
      (337416 observations deleted due to missingness)
    AIC: 524827

    Number of Fisher Scoring iterations: 7

Let’s fit a logistic model with all variables included. Here, we include
maternal characteristics such as demographics (age, race), socioeconomic
indicators (education, WIC participation), and characteristics about
health (previous preterm birth, pre-pregnancy diabetes, pre-pregnancy
hypertension). We also include characteristics about the father such as
education and race. We discover that paternal age remains significantly
associated with maternal morbidity, (β = -0.0065, p =
$`3.37 * 10^-10`$). Unlike our first model, the coefficient is negative,
meaning the effect changed directions. For each additional year of
paternal age, the odds of maternal morbidity decrease by approximately
0.6%, on average, holding all other covariates constant. This is a
protective effect, unlike what we saw in the base model.

Code

``` r

model2 <- glm(Morbidity ~ FatherAge + MaternalAgeGroup + MaternalRace + MaternalEducation + MaternalBMI + MaternalSmoking + MaternalSmoking + PPDiabetes + PPHypertension + PreviousPretermBirth + PaternalEducation + FatherRace + MaternalWIC, data = NCHSNatality, family = binomial)
summary(model2)
```


    Call:
    glm(formula = Morbidity ~ FatherAge + MaternalAgeGroup + MaternalRace +
        MaternalEducation + MaternalBMI + MaternalSmoking + MaternalSmoking +
        PPDiabetes + PPHypertension + PreviousPretermBirth + PaternalEducation +
        FatherRace + MaternalWIC, family = binomial, data = NCHSNatality)

    Coefficients:
                                                 Estimate Std. Error z value
    (Intercept)                                -3.2993180  0.0424673 -77.691
    FatherAge                                  -0.0064841  0.0010324  -6.281
    MaternalAgeGroup20-29                      -0.1002190  0.0311585  -3.216
    MaternalAgeGroup30-34                      -0.1628264  0.0338527  -4.810
    MaternalAgeGroup35-39                      -0.2482126  0.0364886  -6.802
    MaternalAgeGroup40-49                      -0.1367458  0.0429643  -3.183
    MaternalAgeGroup50+                         0.5211416  0.1879319   2.773
    MaternalRaceBlack                           0.2027785  0.0259651   7.810
    MaternalRaceAIAN                            0.3638551  0.0623520   5.836
    MaternalRaceAsian                           0.4303198  0.0252796  17.022
    MaternalRaceNHOPI                           0.6998267  0.0963962   7.260
    MaternalRaceMultiracial                     0.0083512  0.0319997   0.261
    MaternalRaceHispanic                       -0.0435347  0.0170041  -2.560
    MaternalRaceUnknown                         0.2450914  0.0604168   4.057
    MaternalEducationGraduate/Professional      0.0773352  0.0139308   5.551
    MaternalEducationHigh school or less       -0.1864736  0.0160691 -11.605
    MaternalEducationSome college or Associate -0.1777324  0.0147275 -12.068
    MaternalEducationUnknown                   -0.1341617  0.0542522  -2.473
    MaternalBMI                                -0.0133596  0.0007691 -17.370
    MaternalSmokingY                            0.2027851  0.0403953   5.020
    PPDiabetesY                                 0.4271793  0.0343475  12.437
    PPHypertensionY                             0.3212379  0.0237188  13.544
    PreviousPretermBirthY                       0.1455051  0.0234653   6.201
    PaternalEducationGraduate/Professional      0.0521607  0.0153498   3.398
    PaternalEducationHigh school or less       -0.1578106  0.0157370 -10.028
    PaternalEducationSome college or Associate -0.1047393  0.0147528  -7.100
    PaternalEducationUnknown                   -0.0801760  0.0455620  -1.760
    FatherRaceBlack                            -0.2365491  0.0251370  -9.410
    FatherRaceAIAN                              0.1804268  0.0654041   2.759
    FatherRaceAsian                             0.1536753  0.0264930   5.801
    FatherRaceNHOPI                            -0.0031451  0.1018958  -0.031
    FatherRaceMultiracial                      -0.0465550  0.0319378  -1.458
    FatherRaceHispanic                         -0.1360680  0.0173011  -7.865
    FatherRaceUnknown                          -0.0297433  0.0462207  -0.644
    MaternalWICY                               -0.0759357  0.0125728  -6.040
                                               Pr(>|z|)
    (Intercept)                                 < 2e-16 ***
    FatherAge                                  3.37e-10 ***
    MaternalAgeGroup20-29                      0.001298 **
    MaternalAgeGroup30-34                      1.51e-06 ***
    MaternalAgeGroup35-39                      1.03e-11 ***
    MaternalAgeGroup40-49                      0.001459 **
    MaternalAgeGroup50+                        0.005554 **
    MaternalRaceBlack                          5.73e-15 ***
    MaternalRaceAIAN                           5.36e-09 ***
    MaternalRaceAsian                           < 2e-16 ***
    MaternalRaceNHOPI                          3.87e-13 ***
    MaternalRaceMultiracial                    0.794111
    MaternalRaceHispanic                       0.010460 *
    MaternalRaceUnknown                        4.98e-05 ***
    MaternalEducationGraduate/Professional     2.83e-08 ***
    MaternalEducationHigh school or less        < 2e-16 ***
    MaternalEducationSome college or Associate  < 2e-16 ***
    MaternalEducationUnknown                   0.013401 *
    MaternalBMI                                 < 2e-16 ***
    MaternalSmokingY                           5.17e-07 ***
    PPDiabetesY                                 < 2e-16 ***
    PPHypertensionY                             < 2e-16 ***
    PreviousPretermBirthY                      5.62e-10 ***
    PaternalEducationGraduate/Professional     0.000678 ***
    PaternalEducationHigh school or less        < 2e-16 ***
    PaternalEducationSome college or Associate 1.25e-12 ***
    PaternalEducationUnknown                   0.078457 .
    FatherRaceBlack                             < 2e-16 ***
    FatherRaceAIAN                             0.005804 **
    FatherRaceAsian                            6.61e-09 ***
    FatherRaceNHOPI                            0.975377
    FatherRaceMultiracial                      0.144929
    FatherRaceHispanic                         3.70e-15 ***
    FatherRaceUnknown                          0.519896
    MaternalWICY                               1.54e-09 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    (Dispersion parameter for binomial family taken to be 1)

        Null deviance: 488807  on 3094158  degrees of freedom
    Residual deviance: 483613  on 3094124  degrees of freedom
      (525831 observations deleted due to missingness)
    AIC: 483683

    Number of Fisher Scoring iterations: 7

Our variables do not seem to have troubling multicollinearity.

Code

``` r

vif(model2)
```

                              GVIF Df GVIF^(1/(2*Df))
    FatherAge             2.110809  1        1.452862
    MaternalAgeGroup      2.333172  5        1.088415
    MaternalRace         60.806561  7        1.340988
    MaternalEducation     4.217744  4        1.197113
    MaternalBMI           1.128434  1        1.062278
    MaternalSmoking       1.033681  1        1.016701
    PPDiabetes            1.030050  1        1.014914
    PPHypertension        1.063167  1        1.031100
    PreviousPretermBirth  1.017169  1        1.008548
    PaternalEducation     4.778186  4        1.215928
    FatherRace           71.163454  7        1.356139
    MaternalWIC           1.324444  1        1.150845

We should also examine if the father’s age has a non-linear relationship
with morbidity. The linear paternal age coefficient remains negative (β
= −0.0342, \$ p \< 4.93 \* 10^-11\$), while the quadratic coefficient
was positive (β = 0.000392, \$ p \< 4.7 \* 10^-8 \$), which suggests a
U-shaped relationship. Running an ANOVA reveals that the quadratic term
significantly improves model fit, and suggests a non-linear relationship
between father’s age and maternal morbidity. Our results above remain
consistent though, as father’s age still contains a slight protective
effect in this case, despite us looking interpretability due to the
inclusion of a quadratic term.

Code

``` r

model3 <- glm(Morbidity ~ FatherAge + I(FatherAge^2) + MaternalAgeGroup + MaternalRace + MaternalEducation + MaternalBMI + MaternalSmoking + MaternalSmoking + PPDiabetes + PPHypertension + PreviousPretermBirth + PaternalEducation + FatherRace + MaternalWIC, data = NCHSNatality, family = binomial)
summary(model3)
```


    Call:
    glm(formula = Morbidity ~ FatherAge + I(FatherAge^2) + MaternalAgeGroup +
        MaternalRace + MaternalEducation + MaternalBMI + MaternalSmoking +
        MaternalSmoking + PPDiabetes + PPHypertension + PreviousPretermBirth +
        PaternalEducation + FatherRace + MaternalWIC, family = binomial,
        data = NCHSNatality)

    Coefficients:
                                                 Estimate Std. Error z value
    (Intercept)                                -2.891e+00  8.633e-02 -33.491
    FatherAge                                  -3.421e-02  5.204e-03  -6.573
    I(FatherAge^2)                              3.917e-04  7.171e-05   5.462
    MaternalAgeGroup20-29                      -4.545e-02  3.277e-02  -1.387
    MaternalAgeGroup30-34                      -8.995e-02  3.649e-02  -2.465
    MaternalAgeGroup35-39                      -1.790e-01  3.872e-02  -4.623
    MaternalAgeGroup40-49                      -8.687e-02  4.398e-02  -1.975
    MaternalAgeGroup50+                         4.832e-01  1.881e-01   2.568
    MaternalRaceBlack                           2.003e-01  2.595e-02   7.717
    MaternalRaceAIAN                            3.614e-01  6.234e-02   5.798
    MaternalRaceAsian                           4.290e-01  2.526e-02  16.982
    MaternalRaceNHOPI                           6.975e-01  9.636e-02   7.239
    MaternalRaceMultiracial                     6.793e-03  3.200e-02   0.212
    MaternalRaceHispanic                       -4.372e-02  1.700e-02  -2.573
    MaternalRaceUnknown                         2.458e-01  6.040e-02   4.069
    MaternalEducationGraduate/Professional      7.793e-02  1.393e-02   5.594
    MaternalEducationHigh school or less       -1.924e-01  1.611e-02 -11.942
    MaternalEducationSome college or Associate -1.807e-01  1.474e-02 -12.261
    MaternalEducationUnknown                   -1.360e-01  5.424e-02  -2.507
    MaternalBMI                                -1.315e-02  7.697e-04 -17.085
    MaternalSmokingY                            2.042e-01  4.040e-02   5.056
    PPDiabetesY                                 4.272e-01  3.435e-02  12.437
    PPHypertensionY                             3.213e-01  2.372e-02  13.544
    PreviousPretermBirthY                       1.480e-01  2.347e-02   6.305
    PaternalEducationGraduate/Professional      5.189e-02  1.535e-02   3.380
    PaternalEducationHigh school or less       -1.644e-01  1.580e-02 -10.410
    PaternalEducationSome college or Associate -1.069e-01  1.476e-02  -7.242
    PaternalEducationUnknown                   -8.482e-02  4.557e-02  -1.861
    FatherRaceBlack                            -2.373e-01  2.512e-02  -9.448
    FatherRaceAIAN                              1.785e-01  6.539e-02   2.729
    FatherRaceAsian                             1.573e-01  2.648e-02   5.941
    FatherRaceNHOPI                            -2.545e-03  1.019e-01  -0.025
    FatherRaceMultiracial                      -4.779e-02  3.194e-02  -1.496
    FatherRaceHispanic                         -1.355e-01  1.729e-02  -7.838
    FatherRaceUnknown                          -3.102e-02  4.622e-02  -0.671
    MaternalWICY                               -7.883e-02  1.258e-02  -6.264
                                               Pr(>|z|)
    (Intercept)                                 < 2e-16 ***
    FatherAge                                  4.93e-11 ***
    I(FatherAge^2)                             4.70e-08 ***
    MaternalAgeGroup20-29                      0.165510
    MaternalAgeGroup30-34                      0.013706 *
    MaternalAgeGroup35-39                      3.79e-06 ***
    MaternalAgeGroup40-49                      0.048258 *
    MaternalAgeGroup50+                        0.010222 *
    MaternalRaceBlack                          1.19e-14 ***
    MaternalRaceAIAN                           6.72e-09 ***
    MaternalRaceAsian                           < 2e-16 ***
    MaternalRaceNHOPI                          4.52e-13 ***
    MaternalRaceMultiracial                    0.831875
    MaternalRaceHispanic                       0.010092 *
    MaternalRaceUnknown                        4.72e-05 ***
    MaternalEducationGraduate/Professional     2.22e-08 ***
    MaternalEducationHigh school or less        < 2e-16 ***
    MaternalEducationSome college or Associate  < 2e-16 ***
    MaternalEducationUnknown                   0.012176 *
    MaternalBMI                                 < 2e-16 ***
    MaternalSmokingY                           4.28e-07 ***
    PPDiabetesY                                 < 2e-16 ***
    PPHypertensionY                             < 2e-16 ***
    PreviousPretermBirthY                      2.88e-10 ***
    PaternalEducationGraduate/Professional     0.000724 ***
    PaternalEducationHigh school or less        < 2e-16 ***
    PaternalEducationSome college or Associate 4.41e-13 ***
    PaternalEducationUnknown                   0.062697 .
    FatherRaceBlack                             < 2e-16 ***
    FatherRaceAIAN                             0.006347 **
    FatherRaceAsian                            2.82e-09 ***
    FatherRaceNHOPI                            0.980064
    FatherRaceMultiracial                      0.134568
    FatherRaceHispanic                         4.58e-15 ***
    FatherRaceUnknown                          0.502099
    MaternalWICY                               3.75e-10 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    (Dispersion parameter for binomial family taken to be 1)

        Null deviance: 488807  on 3094158  degrees of freedom
    Residual deviance: 483585  on 3094123  degrees of freedom
      (525831 observations deleted due to missingness)
    AIC: 483657

    Number of Fisher Scoring iterations: 7

Code

``` r

anova(model2, model3)
```

    Analysis of Deviance Table

    Model 1: Morbidity ~ FatherAge + MaternalAgeGroup + MaternalRace + MaternalEducation +
        MaternalBMI + MaternalSmoking + MaternalSmoking + PPDiabetes +
        PPHypertension + PreviousPretermBirth + PaternalEducation +
        FatherRace + MaternalWIC
    Model 2: Morbidity ~ FatherAge + I(FatherAge^2) + MaternalAgeGroup + MaternalRace +
        MaternalEducation + MaternalBMI + MaternalSmoking + MaternalSmoking +
        PPDiabetes + PPHypertension + PreviousPretermBirth + PaternalEducation +
        FatherRace + MaternalWIC
      Resid. Df Resid. Dev Df Deviance Pr(>Chi)
    1   3094124     483613
    2   3094123     483585  1   28.469 9.52e-08 ***
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

## Limitations

This study faces several limitations. First, the NCHS Natality dataset
relies on information recorded on birth certificates, which contains
missing data and is subject to reporting errors. We did try to account
for all confounders possible, but are limited by personal subject
knowledge and the contents of the data set. Also, maternal morbidity is
defined using a combination of 5 complications/outcomes, which probably
doesn’t fully capture the severity or range of maternal health outcomes.
Our definition of morbidity is only as supplied by the NCHS website. We
also removed all observations where paternal age is not included, which
may introduce bias and loss of efficiency.

## Conclusions

We discover that even after adjusting for maternal and paternal
characteristics, paternal age still has a significant association with
maternal morbidity. We find that the direction of this association
changes after accounting for potential confounders, from a harmful
effect to a protective effect. We also find evidence of a nonlinear,
U-shaped relationship between paternal age and maternal morbidity. By
examining the quadratic term and its implications on the curvature, it
shows that the odds of morbidity decrease at younger paternal ages
before increasing at older ages. Since our findings directly oppose some
existing literature, I would suggest future studies conduct their own
analysis to see the true direction, or compare this study to existing
studies. I would also hypothesize that this “protective” effect we see
is more likely to do with socioeconomic conditions. Although we tried to
account for this, at the end of the day, our variables that we used were
proxies for income and are not indicative of true socioeconomic status.
If I had to speculate, I would argue that older men would have better
stability and higher socioeconomic status, resulting in better access to
prenatal care, causing this protective effect that we see.

Khandwala, Yash S, Valerie L Baker, Gary M Shaw, David K Stevenson, Ying
Lu, and Michael L Eisenberg. 2018. “Association of Paternal Age with
Perinatal Outcomes Between 2007 and 2016 in the United States:
Population Based Cohort Study.” *BMJ* 363.
<https://doi.org/10.1136/bmj.k4372>.

Wiener-Megnazi, Zofnat, Ron Auslender, and Martha Dirnfeld. 2012.
“Advanced Paternal Age and Reproductive Outcome.” *Asian Journal of
Andrology* 14 (1): 69–76. <https://doi.org/10.1038/aja.2011.69>.
