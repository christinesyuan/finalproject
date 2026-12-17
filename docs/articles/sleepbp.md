# How Sleep Affects Blood Pressure, NHANES

## Abstract

Hours of sleep is often underlooked when it comes to blood pressure in a
medical setting, although some existing literature suggest a significant
association between the two. We use the National Health and Nutrition
Examination Survey (NHANES) to investigate this potential link in United
States adults over the age of 20. We discover that when treating
systolic blood pressure as a continuous variable, hours of sleep did not
have a statistically significant relationship, even when accounting for
other covariates and confounders. However, there was proof of a
non-linear relationship between sleep and blood pressure, which
encouraged us to approach our question using an ordinal categorical
model. Here, we did find a protective effect of sleep(β = -0.047, p =
0.0177), where each additional hour of sleep resulted in approximately
0.954 times odds of being in a higher blood pressure category. Further
investigations should take this non-linear effect into account and
explore flexible modeling approaches as well as more concentrated
samples across age and socioeconomic statuses.

## Background

According to Ogugu et al. ([2022](#ref-Ogugu2022)), hypertension (high
blood pressure) affects almost half of all US adults, but only 20.6% of
those affected achieved blood pressure control in 2015-2018. We often
think of changes in weight, diet, and physical activity to address blood
pressure, but not sleep. Previous literature have found associations
between sleep duration and blood pressure; the biological mechanisms
involved include “disturbed autonomic balance, hormonal imbalances,
increased adiposity and metabolic dysfunction, and disrupted circadian
rhythmicity” ([Makarem et al. 2019](#ref-Makarem2019)). The National
Health and Nutrition Examination Survey (NHANES) provides a nationally
representative sample with standardized blood pressure measurements and
self-reported sleep habits, allowing us to examine this link and its
surrounding variables.

## Data Provenance

Our data is obtained from the NHANES package in R, but is also available
within this package. We select our variables, including our input and
output (sleep hours and systolic blood pressure), as well as an array of
potential confounders. These include but are not limited to age, sex,
race, BMI, and proxies for socioeconomic status. We also filter our data
to include only adults to maintain a consistent cohort. Using the
American Heart Association and American College of Cardiology
guidelines, we also create a new categorical variable titled
‘BPCategory’ to sort our observations into the categories of normal,
elevated, Stage 1 hypertension and Stage 2 hypertension.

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

# Selecting Variables
sleepdata <- NHANES %>% dplyr::select(ID, SurveyYr, BPSysAve, SleepHrsNight, Age, Sex, Race1, Education, Poverty, BMI, Diabetes, PhysActive, Smoke100, SleepTrouble, HealthGen) %>% filter(Age >= 18) 

# Creation of BLood Pressure Category
sleepdata$BPCategory <- cut(sleepdata$BPSysAve, breaks = c(-Inf, 120, 130, 140, Inf), labels = c("Normal", "Elevated", "Stage 1", "Stage 2"), right = FALSE, ordered_result = TRUE)
```

## Data Exploration

First, let’s look at our primary outcome. There is a very minute amount
of missingness (0.2%), so there is little cause for concern. Our data
appears approximately normal, with a bell-shaped curve, with a mean of
approximately 6.9 hours and a median of 7 hours.

Code

``` r

summary(sleepdata$SleepHrsNight)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's
      2.000   6.000   7.000   6.905   8.000  12.000      17 

Code

``` r

ggplot(sleepdata, aes(x = SleepHrsNight)) + geom_histogram(binwidth = 1, fill = "darkblue", color = "white") + labs(title = "Distribution of Nightly Sleep Duration", x = "Hours of Sleep", y = "Number of Individuals") + theme_minimal()
```

![](sleepbp_files/figure-html/unnamed-chunk-2-1.png)

For systolic blood pressure, our missing data is slightly higher at
3.7%. The distribution of blood pressure has a slight right skew and a
mean of 120.7.

Code

``` r

summary(sleepdata$BPSysAve)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max.    NA's
       78.0   109.0   118.0   120.7   129.0   226.0     276 

Code

``` r

ggplot(sleepdata, aes(x = BPSysAve)) + geom_histogram(binwidth = 5, fill = "pink", color = "white") + labs(title = "Distribution of Systolic Blood Pressure", x = "Systolic Blood Pressure (mmHg)", y = "Number of Individuals") + theme_minimal()
```

![](sleepbp_files/figure-html/unnamed-chunk-3-1.png)

Visually, our LOESS curve stays relatively flat, with a very slight
decrease in blood pressure as sleep hours increases.

Code

``` r

ggplot(sleepdata, aes(x = SleepHrsNight, y = BPSysAve)) + geom_jitter(alpha = 0.15, width = 0.15, height = 0.5) + geom_smooth(method = "loess", color = "red", se = TRUE) + labs(title = "Sleep Duration and Systolic Blood Pressure", x = "Hours of Sleep", y = "Systolic Blood Pressure (mmHg)") + theme_minimal()
```

    `geom_smooth()` using formula = 'y ~ x'

![](sleepbp_files/figure-html/unnamed-chunk-4-1.png)

We should also examine how blood pressure changes with two big
confounders, age and sex. Comparing the female and male curve, it
appears that the potential effect of sleep hours on systolic blood
pressure varies between the two, suggesting that including sex in our
model is a necessary choice. For males, it seems that blood pressure
abruptly drops off as you near 10-12 hours of sleep. For females, it
seems that there is a local minimum around 7.5 hours of sleep, with a
raise in blood pressure with very little hours of sleep or a lot of
sleep. However, we should also be careful reading into this because our
sample sizes shrink towards the ends, as shown by the widening
confidence intervals. As for age, as expected, average blood pressure
rises as an individual grows older.

Code

``` r

ggplot(sleepdata, aes(x = SleepHrsNight, y = BPSysAve, color = Sex)) + geom_smooth(method = "loess") + labs(title = "Sleep Duration and Blood Pressure by Sex", x = "Hours of Sleep", y = "Systolic Blood Pressure (mmHg)", color = "Sex") + theme_minimal()
```

    `geom_smooth()` using formula = 'y ~ x'

![](sleepbp_files/figure-html/unnamed-chunk-5-1.png)

Code

``` r

ggplot(sleepdata, aes(x = Age, y = BPSysAve)) + geom_point(alpha = 0.2) + geom_smooth(method = "loess", color = "red") + labs(title = "Age and Systolic Blood Pressure", x = "Age (years)", y = "Systolic Blood Pressure (mmHg)") + theme_minimal()
```

    `geom_smooth()` using formula = 'y ~ x'

![](sleepbp_files/figure-html/unnamed-chunk-5-2.png)

Most of our potential confounders have less than 5% missing data, which
is good! However, poverty level has a higher missingness rate of 7.63%.
As a proxy for socioeconomic status, poverty should be examined with
additional caution, as excluding individuals with missing values could
reduce our sample size and potentially introduce bias if the missingness
is related to our outcome and input.

Code

``` r

missingdata <- sleepdata %>% summarise(across(c(Age, Sex, Race1, Education, Poverty, BMI, Diabetes, PhysActive, Smoke100), ~ mean(is.na(.)) * 100)) %>% pivot_longer(cols = everything(), names_to = "Variable", values_to = "Percent_Missing") %>% arrange(desc(Percent_Missing))
missingdata
```

    # A tibble: 9 × 2
      Variable   Percent_Missing
      <chr>                <dbl>
    1 Poverty             7.63
    2 Education           3.48
    3 Smoke100            3.29
    4 BMI                 0.896
    5 Diabetes            0.0267
    6 Age                 0
    7 Sex                 0
    8 Race1               0
    9 PhysActive          0     

## Analysis

We can start with a basic linear model regressing average systolic blood
pressure on hours of sleep per night with our desired covariates and
confounders After adjusting for these variables, hours of sleep per
night was not statistically significant (β = -0.244, p = 0.111).
However, several of our other covariates were statistically significant.
Age had a positive association with systolic blood pressure (β = 0.426,
p \< 0.001), suggesting that for an increase of one year in age,
systolic blood pressure rose by approximately 0.43 mmHg, holding all
other variables constant. Male participants also had higher average
systolic blood pressure than female participants, with an estimated
difference of approximately 4.03 mmHg (p \< 0.001).

Code

``` r

fullmodel <- lm(data = sleepdata, BPSysAve ~ SleepHrsNight + Age + Sex + Race1 + Education + Poverty + BMI + Diabetes + PhysActive + Smoke100 + SleepTrouble + HealthGen)
summary(fullmodel)
```


    Call:
    lm(formula = BPSysAve ~ SleepHrsNight + Age + Sex + Race1 + Education +
        Poverty + BMI + Diabetes + PhysActive + Smoke100 + SleepTrouble +
        HealthGen, data = sleepdata)

    Residuals:
        Min      1Q  Median      3Q     Max
    -55.772  -9.388  -0.708   7.974 100.891

    Coefficients:
                            Estimate Std. Error t value Pr(>|t|)
    (Intercept)             99.21329    2.03414  48.774  < 2e-16 ***
    SleepHrsNight           -0.24386    0.15283  -1.596 0.110628
    Age                      0.42606    0.01291  32.997  < 2e-16 ***
    Sexmale                  4.02972    0.40120  10.044  < 2e-16 ***
    Race1Hispanic           -1.87277    1.05167  -1.781 0.075005 .
    Race1Mexican            -2.86296    0.97352  -2.941 0.003286 **
    Race1White              -2.13279    0.67766  -3.147 0.001656 **
    Race1Other              -3.59640    0.98307  -3.658 0.000256 ***
    Education9 - 11th Grade -0.23711    1.07335  -0.221 0.825171
    EducationHigh School     0.06473    1.02517   0.063 0.949657
    EducationSome College    0.75012    1.02086   0.735 0.462496
    EducationCollege Grad   -1.68409    1.07132  -1.572 0.116008
    Poverty                 -0.69298    0.14142  -4.900 9.83e-07 ***
    BMI                      0.17692    0.03135   5.644 1.74e-08 ***
    DiabetesYes              0.16295    0.68884   0.237 0.813010
    PhysActiveYes            1.10373    0.43251   2.552 0.010738 *
    Smoke100Yes              0.42694    0.41669   1.025 0.305599
    SleepTroubleYes         -1.47445    0.46869  -3.146 0.001664 **
    HealthGenVgood          -0.92891    0.67388  -1.378 0.168118
    HealthGenGood            0.78903    0.68324   1.155 0.248200
    HealthGenFair            0.80296    0.85112   0.943 0.345510
    HealthGenPoor            0.70069    1.44446   0.485 0.627633
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 15 on 5866 degrees of freedom
      (1593 observations deleted due to missingness)
    Multiple R-squared:  0.2077,    Adjusted R-squared:  0.2049
    F-statistic: 73.22 on 21 and 5866 DF,  p-value: < 2.2e-16

We can next investigate if sex modifies the relationship between sleep
duration and systolic blood pressure by adding an interaction term
between hours of sleep and sex. The interaction term was not
statistically significant (β = -0.0053, p = 0.986), suggesting that
there is no evidence of a difference in the association between sleep
duration and systolic blood pressure between males and females. The
interaction model provides little evidence that the relationship between
sleep duration and systolic blood pressure varies by sex.

Code

``` r

interactionmodel <- lm(BPSysAve ~ SleepHrsNight * Sex + Age + Race1 + Education + Poverty + BMI + Diabetes + PhysActive + Smoke100 + SleepTrouble + HealthGen, data = sleepdata)
summary(interactionmodel)
```


    Call:
    lm(formula = BPSysAve ~ SleepHrsNight * Sex + Age + Race1 + Education +
        Poverty + BMI + Diabetes + PhysActive + Smoke100 + SleepTrouble +
        HealthGen, data = sleepdata)

    Residuals:
        Min      1Q  Median      3Q     Max
    -55.777  -9.388  -0.709   7.975 100.899

    Coefficients:
                             Estimate Std. Error t value Pr(>|t|)
    (Intercept)             99.195048   2.274232  43.617  < 2e-16 ***
    SleepHrsNight           -0.241347   0.207216  -1.165 0.244182
    Sexmale                  4.066268   2.076107   1.959 0.050207 .
    Age                      0.426063   0.012914  32.992  < 2e-16 ***
    Race1Hispanic           -1.872703   1.051767  -1.781 0.075041 .
    Race1Mexican            -2.862729   0.973691  -2.940 0.003294 **
    Race1White              -2.132596   0.677798  -3.146 0.001661 **
    Race1Other              -3.596472   0.983164  -3.658 0.000256 ***
    Education9 - 11th Grade -0.236936   1.073490  -0.221 0.825321
    EducationHigh School     0.064586   1.025284   0.063 0.949774
    EducationSome College    0.750319   1.021009   0.735 0.462442
    EducationCollege Grad   -1.683871   1.071481  -1.572 0.116112
    Poverty                 -0.693042   0.141465  -4.899 9.89e-07 ***
    BMI                      0.176934   0.031361   5.642 1.76e-08 ***
    DiabetesYes              0.162704   0.689038   0.236 0.813338
    PhysActiveYes            1.103825   0.432581   2.552 0.010745 *
    Smoke100Yes              0.426901   0.416733   1.024 0.305689
    SleepTroubleYes         -1.474378   0.468748  -3.145 0.001667 **
    HealthGenVgood          -0.929179   0.674107  -1.378 0.168137
    HealthGenGood            0.789142   0.683321   1.155 0.248194
    HealthGenFair            0.802770   0.851260   0.943 0.345701
    HealthGenPoor            0.700973   1.444669   0.485 0.627543
    SleepHrsNight:Sexmale   -0.005293   0.295008  -0.018 0.985686
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 15 on 5865 degrees of freedom
      (1593 observations deleted due to missingness)
    Multiple R-squared:  0.2077,    Adjusted R-squared:  0.2047
    F-statistic: 69.88 on 22 and 5865 DF,  p-value: < 2.2e-16

We should also consider if the relationship between sleep duration and
systolic blood pressure is nonlinear by adding a quadratic term for
hours of sleep. The quadratic term was statistically significant (β =
-0.150, p = 0.025), suggesting the relationship between sleep duration
and systolic blood pressure may not follow a strictly linear pattern.

Code

``` r

quadraticmodel <- lm(data = sleepdata, BPSysAve ~ SleepHrsNight + I(SleepHrsNight^2) + Sex + Age + Race1 + Education + Poverty + BMI + Diabetes + PhysActive + Smoke100 + SleepTrouble + HealthGen)
summary(quadraticmodel)
```


    Call:
    lm(formula = BPSysAve ~ SleepHrsNight + I(SleepHrsNight^2) +
        Sex + Age + Race1 + Education + Poverty + BMI + Diabetes +
        PhysActive + Smoke100 + SleepTrouble + HealthGen, data = sleepdata)

    Residuals:
        Min      1Q  Median      3Q     Max
    -55.802  -9.343  -0.727   7.841 101.580

    Coefficients:
                            Estimate Std. Error t value Pr(>|t|)
    (Intercept)             92.71411    3.53843  26.202  < 2e-16 ***
    SleepHrsNight            1.78981    0.91892   1.948 0.051494 .
    I(SleepHrsNight^2)      -0.14967    0.06669  -2.244 0.024847 *
    Sexmale                  3.99009    0.40146   9.939  < 2e-16 ***
    Age                      0.42690    0.01291  33.060  < 2e-16 ***
    Race1Hispanic           -1.93498    1.05168  -1.840 0.065833 .
    Race1Mexican            -2.98698    0.97476  -3.064 0.002191 **
    Race1White              -2.23191    0.67886  -3.288 0.001016 **
    Race1Other              -3.69576    0.98373  -3.757 0.000174 ***
    Education9 - 11th Grade -0.26010    1.07303  -0.242 0.808479
    EducationHigh School     0.04616    1.02485   0.045 0.964080
    EducationSome College    0.73751    1.02053   0.723 0.469909
    EducationCollege Grad   -1.72856    1.07113  -1.614 0.106632
    Poverty                 -0.71224    0.14163  -5.029 5.08e-07 ***
    BMI                      0.17672    0.03134   5.639 1.79e-08 ***
    DiabetesYes              0.18752    0.68869   0.272 0.785416
    PhysActiveYes            1.06736    0.43266   2.467 0.013655 *
    Smoke100Yes              0.46507    0.41690   1.116 0.264654
    SleepTroubleYes         -1.44045    0.46877  -3.073 0.002130 **
    HealthGenVgood          -0.95568    0.67375  -1.418 0.156116
    HealthGenGood            0.79638    0.68301   1.166 0.243667
    HealthGenFair            0.86638    0.85130   1.018 0.308855
    HealthGenPoor            0.88505    1.44630   0.612 0.540598
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

    Residual standard error: 14.99 on 5865 degrees of freedom
      (1593 observations deleted due to missingness)
    Multiple R-squared:  0.2084,    Adjusted R-squared:  0.2054
    F-statistic: 70.17 on 22 and 5865 DF,  p-value: < 2.2e-16

Our models can be compared using metrics such as AIC, BIC, adjusted
R-squared, and ANOVAs, and show no major difference from each other. The
quadratic model and full model perform better than the model with the
interaction term, suggesting the addition of an interaction term did not
significantly explain more of the unexplained variance. However, when
comparing the full model and quadratic model, the ANOVA results indicate
that the quadratic model provides a statistically significant
improvement in fit, suggesting that the quadratic term contributes
significantly to explanation of the unexplained variance. This suggests
evidence of a nonlinear association between sleep duration and systolic
blood pressure.

Code

``` r

models <- list("Full Model" = fullmodel, "Interaction Model" = interactionmodel, "Quadratic Model" = quadraticmodel)
modelcomparison <- data.frame(Model = names(models), AIC = sapply(models, AIC), BIC = sapply(models, BIC), Adjusted_R2 = sapply(models, function(x) summary(x)$adj.r.squared), R2 = sapply(models, function(x) summary(x)$r.squared), Residual_SE = sapply(models, function(x) summary(x)$sigma))
modelcomparison
```

                                  Model      AIC      BIC Adjusted_R2        R2
    Full Model               Full Model 48622.82 48776.47   0.2048532 0.2076896
    Interaction Model Interaction Model 48624.82 48785.15   0.2047177 0.2076897
    Quadratic Model     Quadratic Model 48619.76 48780.10   0.2054000 0.2083695
                      Residual_SE
    Full Model           14.99928
    Interaction Model    15.00056
    Quadratic Model      14.99413

Code

``` r

anova(fullmodel, interactionmodel)
```

    Analysis of Variance Table

    Model 1: BPSysAve ~ SleepHrsNight + Age + Sex + Race1 + Education + Poverty +
        BMI + Diabetes + PhysActive + Smoke100 + SleepTrouble + HealthGen
    Model 2: BPSysAve ~ SleepHrsNight * Sex + Age + Race1 + Education + Poverty +
        BMI + Diabetes + PhysActive + Smoke100 + SleepTrouble + HealthGen
      Res.Df     RSS Df Sum of Sq     F Pr(>F)
    1   5866 1319724
    2   5865 1319724  1  0.072433 3e-04 0.9857

Code

``` r

anova(fullmodel, quadraticmodel)
```

    Analysis of Variance Table

    Model 1: BPSysAve ~ SleepHrsNight + Age + Sex + Race1 + Education + Poverty +
        BMI + Diabetes + PhysActive + Smoke100 + SleepTrouble + HealthGen
    Model 2: BPSysAve ~ SleepHrsNight + I(SleepHrsNight^2) + Sex + Age + Race1 +
        Education + Poverty + BMI + Diabetes + PhysActive + Smoke100 +
        SleepTrouble + HealthGen
      Res.Df     RSS Df Sum of Sq      F  Pr(>F)
    1   5866 1319724
    2   5865 1318592  1    1132.5 5.0371 0.02485 *
    ---
    Signif. codes:  0 '***' 0.001 '**' 0.01 '*' 0.05 '.' 0.1 ' ' 1

We can also fit an ordinal categorical model. Using guidelines from the
AHA and ACC, we have four categories for blood pressure: healthy,
elevated, Stage 1 hypertension, and Stage 2 hypertension. The benefit of
sorting blood pressure into ordinal categories is that it can improve
interpretation of blood pressure. We can relate the odds of being in one
category to another, rather than using blood pressure units (mmhg) as a
reference point, which may be confusing if you are not an expert. The
coefficient for nightly sleep duration was negative and statistically
significant (β = -0.047, p = 0.0177). The odds ratio of 0.954 suggests
that each additional hour of sleep is associated with approximately
0.954 times odds of being in a higher blood pressure category, adjusting
for the other covariates. This is a protective effect, and does not
reflect our results above, suggesting categorizing blood pressure
changed the results of our analysis. This does not mean our above
results are invalid, nor does it mean these results are what we should
base our findings off of.

Code

``` r

ordinalmodel <- polr(BPCategory ~ SleepHrsNight + Age + Sex + Race1 + Education + Poverty + BMI + Diabetes + PhysActive + Smoke100 + SleepTrouble + HealthGen, data = sleepdata, Hess = TRUE, na.action = na.omit)
results <- coef(summary(ordinalmodel))
p_values <- 2 * pnorm(abs(results[, "t value"]), lower.tail = FALSE)
cbind(results, "p value" = p_values, "exp" = exp(coef(ordinalmodel)))
```

                                   Value  Std. Error    t value       p value
    SleepHrsNight           -0.046958455 0.019806308 -2.3708839  1.774561e-02
    Age                      0.053399859 0.001838422 29.0465766 1.699888e-185
    Sexmale                  0.465825335 0.053195394  8.7568735  2.007408e-18
    Race1Hispanic           -0.171775142 0.137336750 -1.2507588  2.110225e-01
    Race1Mexican            -0.383840398 0.130919389 -2.9318835  3.369131e-03
    Race1White              -0.199408287 0.086754648 -2.2985315  2.153156e-02
    Race1Other              -0.306836209 0.130670708 -2.3481637  1.886623e-02
    Education9 - 11th Grade -0.101533385 0.138293648 -0.7341869  4.628348e-01
    EducationHigh School     0.004523744 0.132419594  0.0341622  9.727478e-01
    EducationSome College    0.104882455 0.132259878  0.7930028  4.277762e-01
    EducationCollege Grad   -0.322928159 0.139747924 -2.3107904  2.084444e-02
    Poverty                 -0.063869671 0.018734577 -3.4091867  6.515687e-04
    BMI                      0.026937649 0.004139411  6.5076044  7.635869e-11
    DiabetesYes              0.009870150 0.085365303  0.1156225  9.079517e-01
    PhysActiveYes            0.175671167 0.057005411  3.0816578  2.058514e-03
    Smoke100Yes              0.029182645 0.054384008  0.5366034  5.915416e-01
    SleepTroubleYes         -0.196493959 0.061996765 -3.1694228  1.527420e-03
    HealthGenVgood          -0.136897410 0.091631629 -1.4939973  1.351763e-01
    HealthGenGood            0.112188119 0.092194138  1.2168682  2.236543e-01
    HealthGenFair            0.087440410 0.113080739  0.7732564  4.393706e-01
    HealthGenPoor            0.207706189 0.182553336  1.1377836  2.552109e-01
    Normal|Elevated          2.881581183 0.271639412 10.6081115  2.732152e-26
    Elevated|Stage 1         4.121633830 0.274379529 15.0216521  5.297083e-51
    Stage 1|Stage 2          5.044397598 0.276841780 18.2212295  3.501974e-74
                                  exp
    SleepHrsNight           0.9541270
    Age                     1.0548514
    Sexmale                 1.5933287
    Race1Hispanic           0.8421685
    Race1Mexican            0.6812401
    Race1White              0.8192153
    Race1Other              0.7357711
    Education9 - 11th Grade 0.9034510
    EducationHigh School    1.0045340
    EducationSome College   1.1105801
    EducationCollege Grad   0.7240259
    Poverty                 0.9381273
    BMI                     1.0273037
    DiabetesYes             1.0099190
    PhysActiveYes           1.1920460
    Smoke100Yes             1.0296126
    SleepTroubleYes         0.8216063
    HealthGenVgood          0.8720597
    HealthGenGood           1.1187233
    HealthGenFair           1.0913772
    HealthGenPoor           1.2308515
    Normal|Elevated         0.9541270
    Elevated|Stage 1        1.0548514
    Stage 1|Stage 2         1.5933287

## Limitations

This study contains several limitations. First, sleep duration was
self-reported, which may result in reporting bias. Additionally,
although our percentage of missing data is low for some variables, we
may have bias in our estimates because we only used complete cases. One
of the caveats of turning a continuous variable into a categorical
variable, like we did with blood pressure, is that we lose information.
However, the categorical variable captures the non-linear relationship
more appropriately and allows ease of interpretation.

## Conclusions

In our linear regression models, hours of sleep per night does not seem
to have a significant association with systolic blood pressure. We did
find evidence that there is a non-linear relationship between these two,
but more importantly, factors outside of sleep, such as age, sex, race,
socioeconomic status, and BMI, seem to have a stronger influence on
blood pressure. However, when we treat systolic blood pressure as a
categorical ordinal variable, following suggestions from the American
Heart Association and American College of Cardiology, we discover a
significant association. Sleep appears to have a protective effect
against hypertension, while retaining the significance of our other
covariates.

Future research should further investigate the relationship between
sleep duration and blood pressure using longitudinal data to navigate
individual effects. Researchers could also turn sleep hours into
categorical data and use more flexible models, such as splines and
generalize additive models, to capture potential non-linear
associations. Finally, examining differences across demographic and
socioeconomic groups (as indicated by our significant covariates for
race and socioeconomic proxies) may provide insight as to how the effect
of sleep hours varies between population subgroups.

Makarem, Nour, Ari Shechter, Mercedes R. Carnethon, Janet M. Mullington,
Martica H. Hall, and Marwah Abdalla. 2019. “Sleep Duration and Blood
Pressure: Recent Advances and Future Directions.” *Current Hypertension
Reports* 21 (5): 33. <https://doi.org/10.1007/s11906-019-0938-7>.

Ogugu, Everlyne G., Sheryl L. Catz, Janice F. Bell, Christiana Drake,
Julie T. Bidwell, and James E. Gangwisch. 2022. “The Association Between
Habitual Sleep Duration and Blood Pressure Control in United States (US)
Adults with Hypertension.” *Integrated Blood Pressure Control* 15:
53–66. <https://doi.org/10.2147/IBPC.S359444>.
