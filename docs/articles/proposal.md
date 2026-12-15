# Proposals for the BST260 Teaching Team, Fall 2026

## Proposal 1: Paternal Age and Maternal Morbidity

Reference 1: ([Wiener-Megnazi, Auslender, and Dirnfeld
2012](#ref-Wiener-Megnazi2012))

Reference 2: ([Khandwala et al. 2018](#ref-Khandwalak4372))

### Research Question

Does the age of the father affect maternal morbidity?

### Specification of Unit of Analysis and Population

The unit of analysis will be the individual live birth record in the
NCHS Natality Public Use File, with each observation representing one
live birth recorded in the United States. The study population will
consist of all live births occurring in the United States during the
selected study period.

### Exposure

The exposure is paternal age in years. We can examine this as a
continuous or categorical variable, and will most likely be categorical
in decades (20-29, 30-39, etc.). We can consider using continuous as
well for interpretation or if it fits the model well. Missing responses
could be imputed using factors like maternal age, but I would need to
figure out what method to use. I could also group all missing responses
into their own category and see if it has a significant result.

### Outcome

The outcome is maternal morbidity, defined as a binary variable, with
value 1 if the mother experienced maternal transfusion, third or
fourth-degree perineal laceration, ruptured uterus, unplanned
hysterectomy, and admission to an intensive care unit, and 0 otherwise.

### Confounders

Confounders include but are not limited to mother’s age, race/ethnicity,
education, number of previous births, BMI, smoking, pre-existing
conditions, if its twins or more, and socioeconomic status. Paternal
confounders can also include the above. Most of these are subject-matter
knowledge.

## Proposal 2: Sleep and Blood Pressure

Reference 1: ([Ogugu et al. 2022](#ref-Ogugu2022))

Reference 2: ([Makarem et al. 2019](#ref-Makarem2019))

### Research Question

Does sleep hours affect blood pressure?

### Specification of Unit of Analysis and Population

The unit of analysis will be the individuals in the NHANES data set,
most likely with the 2009-2012 edition we have examined already but also
could potentially look at the 2025 data set online. Each observation is
one person in the data set; according to the CDC, the sample is meant to
represent the nation and is conducted through sampling units randomly
selected and people are invited to take the survey. The survey is
voluntary so there could be selection bias at play.

### Exposure

The exposure is the number of hours an individual reports they sleep on
a weekday or workday. The question is only available to those age 16 and
up. This is a numerical variable that could be treated as continuous or
ordinal because it is only in integers and not truly continuous. We
could look at ordinal using intervals of 2, or just intervals that
differ by one. Selection will depend on how the models compare and the
ease of interpretation. Missing data could be imputed using other
covariates or treated as a separate category.

### Outcome

The outcome will be the systolic blood pressure of the individuals,
reported in mmHg. This is a numerical continuous category.

### Confounders

Confounders include sex, age, BMI, pre-existing conditions (especially
hypertension), race/ethnicity, socioeconomic status, cholesterol, mental
health, smoking, marijuana and drug usage.

Khandwala, Yash S, Valerie L Baker, Gary M Shaw, David K Stevenson, Ying
Lu, and Michael L Eisenberg. 2018. “Association of Paternal Age with
Perinatal Outcomes Between 2007 and 2016 in the United States:
Population Based Cohort Study.” *BMJ* 363.
<https://doi.org/10.1136/bmj.k4372>.

Makarem, Nour, Ari Shechter, Mercedes R. Carnethon, Janet M. Mullington,
Martica H. Hall, and Marwah Abdalla. 2019. “Sleep Duration and Blood
Pressure: Recent Advances and Future Directions.” *Current Hypertension
Reports* 21 (5): 33. <https://doi.org/10.1007/s11906-019-0938-7>.

Ogugu, Everlyne G., Sheryl L. Catz, Janice F. Bell, Christiana Drake,
Julie T. Bidwell, and James E. Gangwisch. 2022. “The Association Between
Habitual Sleep Duration and Blood Pressure Control in United States (US)
Adults with Hypertension.” *Integrated Blood Pressure Control* 15:
53–66. <https://doi.org/10.2147/IBPC.S359444>.

Wiener-Megnazi, Zofnat, Ron Auslender, and Martha Dirnfeld. 2012.
“Advanced Paternal Age and Reproductive Outcome.” *Asian Journal of
Andrology* 14 (1): 69–76. <https://doi.org/10.1038/aja.2011.69>.
