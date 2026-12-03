Massachusetts Highway Stops
================
Hong Zhang
2026-11-30

- [Grading Rubric](#grading-rubric)
  - [Individual](#individual)
  - [Submission](#submission)
- [Setup](#setup)
  - [**q1** Go to the Stanford Open Policing Project page and download
    the Massachusetts State Police records in `Rds` format. Move the
    data to your `data` folder and match the `filename` to load the
    data.](#q1-go-to-the-stanford-open-policing-project-page-and-download-the-massachusetts-state-police-records-in-rds-format-move-the-data-to-your-data-folder-and-match-the-filename-to-load-the-data)
- [EDA](#eda)
  - [**q2** Do your “first checks” on the dataset. What are the basic
    facts about this
    dataset?](#q2-do-your-first-checks-on-the-dataset-what-are-the-basic-facts-about-this-dataset)
  - [**q3** Check the set of factor levels for `subject_race` and
    `raw_Race`. What do you note about overlap / difference between the
    two
    sets?](#q3-check-the-set-of-factor-levels-for-subject_race-and-raw_race-what-do-you-note-about-overlap--difference-between-the-two-sets)
  - [**q4** Check whether `subject_race` and `raw_Race` match for a
    large fraction of cases. Which of the two hypotheses above is most
    likely, based on your
    results?](#q4-check-whether-subject_race-and-raw_race-match-for-a-large-fraction-of-cases-which-of-the-two-hypotheses-above-is-most-likely-based-on-your-results)
  - [Vis](#vis)
    - [**q5** Compare the *arrest rate*—the fraction of total cases in
      which the subject was arrested—across different factors. Create as
      many visuals (or tables) as you need, but make sure to check the
      trends across all of the `subject` variables. Answer the questions
      under *observations*
      below.](#q5-compare-the-arrest-ratethe-fraction-of-total-cases-in-which-the-subject-was-arrestedacross-different-factors-create-as-many-visuals-or-tables-as-you-need-but-make-sure-to-check-the-trends-across-all-of-the-subject-variables-answer-the-questions-under-observations-below)
- [Modeling](#modeling)
  - [**q6** Run the following code and interpret the regression
    coefficients. Answer the the questions under *observations*
    below.](#q6-run-the-following-code-and-interpret-the-regression-coefficients-answer-the-the-questions-under-observations-below)
  - [**q7** Re-fit the logistic regression from q6 setting `"white"` as
    the reference level for `subject_race`. Interpret the the model
    terms and answer the questions
    below.](#q7-re-fit-the-logistic-regression-from-q6-setting-white-as-the-reference-level-for-subject_race-interpret-the-the-model-terms-and-answer-the-questions-below)
  - [**q8** Re-fit the model using a factor indicating the presence of
    contraband in the subject’s vehicle. Answer the questions under
    *observations*
    below.](#q8-re-fit-the-model-using-a-factor-indicating-the-presence-of-contraband-in-the-subjects-vehicle-answer-the-questions-under-observations-below)
  - [**q9** Go deeper: Pose at least one more question about the data
    and fit at least one more model in support of answering that
    question.](#q9-go-deeper-pose-at-least-one-more-question-about-the-data-and-fit-at-least-one-more-model-in-support-of-answering-that-question)
  - [Further Reading](#further-reading)

*Purpose*: In this last challenge we’ll focus on using logistic
regression to study a large, complicated dataset. Interpreting the
results of a model can be challenging—both in terms of the statistics
and the real-world reasoning—so we’ll get some practice in this
challenge.

<!-- include-rubric -->

# Grading Rubric

<!-- -------------------------------------------------- -->

Unlike exercises, **challenges will be graded**. The following rubrics
define how you will be graded, both on an individual and team basis.

## Individual

<!-- ------------------------- -->

| Category | Needs Improvement | Satisfactory |
|----|----|----|
| Effort | Some task **q**’s left unattempted | All task **q**’s attempted |
| Observed | Did not document observations, or observations incorrect | Documented correct observations based on analysis |
| Supported | Some observations not clearly supported by analysis | All observations clearly supported by analysis (table, graph, etc.) |
| Assessed | Observations include claims not supported by the data, or reflect a level of certainty not warranted by the data | Observations are appropriately qualified by the quality & relevance of the data and (in)conclusiveness of the support |
| Specified | Uses the phrase “more data are necessary” without clarification | Any statement that “more data are necessary” specifies which *specific* data are needed to answer what *specific* question |
| Code Styled | Violations of the [style guide](https://style.tidyverse.org/) hinder readability | Code sufficiently close to the [style guide](https://style.tidyverse.org/) |

## Submission

<!-- ------------------------- -->

Make sure to commit both the challenge report (`report.md` file) and
supporting files (`report_files/` folder) when you are done! Then submit
a link to Canvas. **Your Challenge submission is not complete without
all files uploaded to GitHub.**

*Background*: We’ll study data from the [Stanford Open Policing
Project](https://openpolicing.stanford.edu/data/), specifically their
dataset on Massachusetts State Patrol police stops.

``` r
library(tidyverse)
```

    ## ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ## ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ## ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ## ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ## ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ## ✔ purrr     1.2.2     
    ## ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ## ✖ dplyr::filter() masks stats::filter()
    ## ✖ dplyr::lag()    masks stats::lag()
    ## ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(modelr)
library(broom)
```

    ## 
    ## Attaching package: 'broom'
    ## 
    ## The following object is masked from 'package:modelr':
    ## 
    ##     bootstrap

# Setup

<!-- -------------------------------------------------- -->

### **q1** Go to the [Stanford Open Policing Project](https://openpolicing.stanford.edu/data/) page and download the Massachusetts State Police records in `Rds` format. Move the data to your `data` folder and match the `filename` to load the data.

*Note*: An `Rds` file is an R-specific file format. The function
`readRDS` will read these files.

``` r
## TODO: Download the data, move to your data folder, and load it
filename <- "./data/yg821jf8611_ma_statewide_2020_04_01.rds"
df_data <- readRDS(filename)
```

# EDA

<!-- -------------------------------------------------- -->

### **q2** Do your “first checks” on the dataset. What are the basic facts about this dataset?

``` r
df_data %>% glimpse()
```

    ## Rows: 3,416,238
    ## Columns: 24
    ## $ raw_row_number             <chr> "1", "2", "3", "4", "5", "6", "7", "8", "9"…
    ## $ date                       <date> 2007-06-06, 2007-06-07, 2007-06-07, 2007-0…
    ## $ location                   <chr> "MIDDLEBOROUGH", "SEEKONK", "MEDFORD", "MED…
    ## $ county_name                <chr> "Plymouth County", "Bristol County", "Middl…
    ## $ subject_age                <int> 33, 36, 56, 37, 22, 34, 54, 31, 21, 56, 56,…
    ## $ subject_race               <fct> white, white, white, white, hispanic, white…
    ## $ subject_sex                <fct> male, male, female, male, female, male, mal…
    ## $ type                       <fct> vehicular, vehicular, vehicular, vehicular,…
    ## $ arrest_made                <lgl> FALSE, FALSE, FALSE, FALSE, FALSE, FALSE, F…
    ## $ citation_issued            <lgl> TRUE, FALSE, FALSE, FALSE, TRUE, TRUE, TRUE…
    ## $ warning_issued             <lgl> FALSE, TRUE, TRUE, TRUE, FALSE, FALSE, FALS…
    ## $ outcome                    <fct> citation, warning, warning, warning, citati…
    ## $ contraband_found           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_drugs           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_weapons         <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ contraband_alcohol         <lgl> FALSE, FALSE, FALSE, FALSE, FALSE, FALSE, F…
    ## $ contraband_other           <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ frisk_performed            <lgl> NA, FALSE, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ search_conducted           <lgl> FALSE, TRUE, FALSE, FALSE, FALSE, FALSE, FA…
    ## $ search_basis               <fct> NA, other, NA, NA, NA, NA, NA, NA, NA, NA, …
    ## $ reason_for_stop            <chr> "Speed", NA, NA, NA, NA, "Speed", NA, NA, N…
    ## $ vehicle_type               <chr> "Passenger", "Commercial", "Passenger", "Co…
    ## $ vehicle_registration_state <fct> MA, MA, MA, MA, MA, MA, MA, MA, MA, MA, MA,…
    ## $ raw_Race                   <chr> "White", "White", "White", "White", "Hispan…

``` r
df_data %>% summary()
```

    ##    raw_row_number         date                 location      
    ##  Length   :3416238   Min.   :2007-01-01   Length   :3416238  
    ##  N.unique :3416238   1st Qu.:2009-04-22   N.unique :    350  
    ##  N.blank  :      0   Median :2011-07-08   N.blank  :      0  
    ##  Min.nchar:      1   Mean   :2011-07-16   Min.nchar:      3  
    ##  Max.nchar:      7   3rd Qu.:2013-08-27   Max.nchar:     18  
    ##                      Max.   :2015-12-31   NAs      :   6666  
    ##                                                              
    ##     county_name       subject_age                     subject_race    
    ##  Length   :3416238   Min.   :10.00    asian/pacific islander: 166842  
    ##  N.unique :     14   1st Qu.:25.00    black                 : 351610  
    ##  N.blank  :      0   Median :34.00    hispanic              : 338317  
    ##  Min.nchar:     12   Mean   :36.47    white                 :2529780  
    ##  Max.nchar:     17   3rd Qu.:46.00    other                 :  11008  
    ##  NAs      :   6666   Max.   :94.00    unknown               :  17017  
    ##                      NAs    :158006   NAs                   :   1664  
    ##  subject_sex              type         arrest_made     citation_issued
    ##  male  :2362238   pedestrian:      0   Mode :logical   Mode :logical  
    ##  female:1038377   vehicular :3416238   FALSE:3323303   FALSE:1244039  
    ##  NAs   :  15623                        TRUE :92019     TRUE :2171283  
    ##                                        NAs  :916       NAs  :916      
    ##                                                                       
    ##                                                                       
    ##                                                                       
    ##  warning_issued      outcome        contraband_found contraband_drugs
    ##  Mode :logical   warning :1146078   Mode :logical    Mode :logical   
    ##  FALSE:2269244   citation:2171283   FALSE:28256      FALSE:36296     
    ##  TRUE :1146078   summons :      0   TRUE :27474      TRUE :19434     
    ##  NAs  :916       arrest  :  92019   NAs  :3360508    NAs  :3360508   
    ##                  NAs     :   6858                                    
    ##                                                                      
    ##                                                                      
    ##  contraband_weapons contraband_alcohol contraband_other frisk_performed
    ##  Mode :logical      Mode :logical      Mode :logical    Mode :logical  
    ##  FALSE:53237        FALSE:3400070      FALSE:51708      FALSE:51029    
    ##  TRUE :2493         TRUE :16168        TRUE :4022       TRUE :3602     
    ##  NAs  :3360508                         NAs  :3360508    NAs  :3361607  
    ##                                                                        
    ##                                                                        
    ##                                                                        
    ##  search_conducted         search_basis      reason_for_stop   
    ##  Mode :logical    k9            :      0   Length   :3416238  
    ##  FALSE:3360508    plain view    :      0   N.unique :      7  
    ##  TRUE :55730      consent       :   6903   N.blank  :      0  
    ##                   probable cause:  25898   Min.nchar:      5  
    ##                   other         :  18228   Max.nchar:     24  
    ##                   NAs           :3365209   NAs      :1659589  
    ##                                                               
    ##     vehicle_type     vehicle_registration_state      raw_Race      
    ##  Length   :3416238   MA     :3053713            Length   :3416238  
    ##  N.unique :      7   CT     :  82906            N.unique :      8  
    ##  N.blank  :      0   NY     :  69059            N.blank  :      0  
    ##  Min.nchar:      2   NH     :  51514            Min.nchar:      1  
    ##  Max.nchar:     11   RI     :  39375            Max.nchar:     45  
    ##  NAs      :   4963   (Other): 109857            NAs      :   1664  
    ##                      NAs    :   9814

**Observations**:

- What are the basic facts about this dataset?
  - The data has 3,416,238 rows and 24 columns. Each row is one stop by
    the Massachusetts State Police.
  - The summary shows the stops go from 2007-01-01 to 2015-12-31. The
    `type` column is `vehicular` for every stop and `pedestrian` has 0.
    These are all traffic stops.
  - The summary shows `arrest_made` is TRUE for 92,019 stops and FALSE
    for 3,323,303, with 916 NAs. Only about 2.7% of the stops with a
    record ended in an arrest.
  - Most stops have a white subject. The summary shows 2,529,780 white,
    351,610 black, 338,317 hispanic, 166,842 asian/pacific islander,
    17,017 unknown, and 11,008 other, with 1,664 NAs.
  - The summary shows 2,362,238 male and 1,038,377 female subjects, with
    15,623 NAs.
  - `subject_age` goes from 10 to 94 with a median of 34. It has 158,006
    NAs, the most of the subject columns. An age of 10 is very young for
    a driver, which makes me think the youngest ages might be entry
    errors. I come back to this in q5.
  - `search_conducted` is TRUE for 55,730 stops. `contraband_found`,
    `contraband_drugs`, `contraband_weapons`, and `contraband_other`
    each have 3,360,508 NAs, which is exactly the number of stops where
    `search_conducted` is FALSE. This suggests these columns are only
    filled in when the car was searched. I check this row by row for
    `contraband_found` in q8. `contraband_alcohol` has no NAs. It is
    filled in for every stop, searched or not.

Note that we have both a `subject_race` and `race_Raw` column. There are
a few possibilities as to what `race_Raw` represents:

- `race_Raw` could be the race of the police officer in the stop
- `race_Raw` could be an unprocessed version of `subject_race`

Let’s try to distinguish between these two possibilities.

### **q3** Check the set of factor levels for `subject_race` and `raw_Race`. What do you note about overlap / difference between the two sets?

``` r
## TODO: Determine the factor levels for subject_race and raw_Race
df_data %>%
  pull(subject_race) %>%
  levels()
```

    ## [1] "asian/pacific islander" "black"                  "hispanic"              
    ## [4] "white"                  "other"                  "unknown"

``` r
# raw_Race is a character column, so count its values instead
df_data %>%
  count(raw_Race)
```

    ## # A tibble: 9 × 2
    ##   raw_Race                                            n
    ##   <chr>                                           <int>
    ## 1 A                                                   2
    ## 2 American Indian or Alaskan Native               11006
    ## 3 Asian or Pacific Islander                      102292
    ## 4 Black                                          351610
    ## 5 Hispanic                                       338317
    ## 6 Middle Eastern or East Indian (South Asian)     64550
    ## 7 None - for no operator present citations only   17017
    ## 8 White                                         2529780
    ## 9 <NA>                                             1664

**Observations**:

- What are the unique values for `subject_race`?
  - `subject_race` is a factor with six levels, “asian/pacific
    islander”, “black”, “hispanic”, “white”, “other”, and “unknown”. The
    summary in q2 also shows 1,664 NAs.
- What are the unique values for `raw_Race`?
  - `raw_Race` is a character column instead of a factor, which means it
    has no factor levels. The count table shows eight values plus NA.
    They are “A”, “American Indian or Alaskan Native”, “Asian or Pacific
    Islander”, “Black”, “Hispanic”, “Middle Eastern or East Indian
    (South Asian)”, “None - for no operator present citations only”, and
    “White”.
- What is the overlap between the two sets?
  - White, Black, Hispanic, and Asian or Pacific Islander are in both
    sets. They start with capital letters in `raw_Race`. “Asian or
    Pacific Islander” also uses “or” in place of the slash.
- What is the difference between the two sets?
  - `raw_Race` has more detailed groups. It has “Middle Eastern or East
    Indian (South Asian)”, “American Indian or Alaskan Native”, “None -
    for no operator present citations only”, and “A”, which are not in
    `subject_race`. `subject_race` has “other” and “unknown”, which are
    not in `raw_Race`.

### **q4** Check whether `subject_race` and `raw_Race` match for a large fraction of cases. Which of the two hypotheses above is most likely, based on your results?

*Note*: Just to be clear, I’m *not* asking you to do a *statistical*
hypothesis test.

``` r
## TODO: Devise your own way to test the hypothesis posed above.
# count every combination of the two columns
df_data %>%
  count(subject_race, raw_Race) %>%
  mutate(percent = 100 * n / sum(n)) %>%
  knitr::kable(digits = 2)
```

| subject_race | raw_Race | n | percent |
|:---|:---|---:|---:|
| asian/pacific islander | Asian or Pacific Islander | 102292 | 2.99 |
| asian/pacific islander | Middle Eastern or East Indian (South Asian) | 64550 | 1.89 |
| black | Black | 351610 | 10.29 |
| hispanic | Hispanic | 338317 | 9.90 |
| white | White | 2529780 | 74.05 |
| other | A | 2 | 0.00 |
| other | American Indian or Alaskan Native | 11006 | 0.32 |
| unknown | None - for no operator present citations only | 17017 | 0.50 |
| NA | NA | 1664 | 0.05 |

**Observations**

Between the two hypotheses:

- `race_Raw` could be the race of the police officer in the stop
- `race_Raw` could be an unprocessed version of `subject_race`

which is most plausible, based on your results?

- `raw_Race` being an unprocessed version of `subject_race` is most
  plausible.
  - The count table shows each `raw_Race` value goes with only one
    `subject_race` value. For example, all 351,610 “Black” rows are
    “black”. All 2,529,780 “White” rows are “white”.
  - The rows where both columns name the same race (White, Black,
    Hispanic, and Asian or Pacific Islander) add up to about 97.2% of
    the stops in the count table. Almost all of the other 2.8% are
    `raw_Race` values that were put into a bigger group or renamed.
    “Middle Eastern or East Indian (South Asian)” goes into
    “asian/pacific islander”, “American Indian or Alaskan Native” and
    “A” go into “other”, and “None - for no operator present citations
    only” goes into “unknown”. The last 0.05% are rows where both
    columns are NA.
  - If `raw_Race` were the officer’s race, I would expect officers of
    one race to stop drivers of many races. The count table would then
    have combinations like a “White” `raw_Race` with a “black”
    `subject_race`. That combination never happens.
  - The value “None - for no operator present citations only” also
    describes the stop having no driver present. That value is about the
    subject of the stop.

## Vis

<!-- ------------------------- -->

### **q5** Compare the *arrest rate*—the fraction of total cases in which the subject was arrested—across different factors. Create as many visuals (or tables) as you need, but make sure to check the trends across all of the `subject` variables. Answer the questions under *observations* below.

(Note: Create as many chunks and visuals as you need)

``` r
# arrest rate at each age, leaving out stops with no age or no arrest record
df_age <-
  df_data %>%
  filter(!is.na(arrest_made), !is.na(subject_age)) %>%
  group_by(subject_age) %>%
  summarize(
    n = n(),
    arrest_rate = mean(arrest_made)
  )

# visual 1: point size shows how many stops each age has
df_age %>%
  ggplot(aes(subject_age, arrest_rate)) +
  geom_line() +
  geom_point(aes(size = n)) +
  labs(
    title = "Visual 1: Arrest rate by age",
    x = "Subject age",
    y = "Arrest rate",
    size = "Stops"
  )
```

![](c12-policing-assignment_files/figure-gfm/q5-age-1.png)<!-- -->

``` r
# the youngest and oldest ages, which have the fewest stops
df_age %>%
  filter(subject_age <= 17 | subject_age > 85)
```

    ## # A tibble: 17 × 3
    ##    subject_age     n arrest_rate
    ##          <int> <int>       <dbl>
    ##  1          10   398     0.00251
    ##  2          11   397     0.00252
    ##  3          12   262     0.0115 
    ##  4          13   206     0.0291 
    ##  5          14   306     0.0490 
    ##  6          15   474     0.0928 
    ##  7          16  2049     0.0512 
    ##  8          17 17512     0.0193 
    ##  9          86   545     0.00183
    ## 10          87   440     0      
    ## 11          88   283     0.00707
    ## 12          89   175     0      
    ## 13          90   125     0.008  
    ## 14          91    63     0      
    ## 15          92    45     0.0222 
    ## 16          93    17     0      
    ## 17          94     5     0

``` r
df_sex <-
  df_data %>%
  filter(!is.na(arrest_made), !is.na(subject_sex)) %>%
  group_by(subject_sex) %>%
  summarize(
    n = n(),
    arrest_rate = mean(arrest_made)
  )

df_sex
```

    ## # A tibble: 2 × 3
    ##   subject_sex       n arrest_rate
    ##   <fct>         <int>       <dbl>
    ## 1 male        2361589      0.0321
    ## 2 female      1038114      0.0154

``` r
# visual 2
df_sex %>%
  ggplot(aes(fct_reorder(subject_sex, arrest_rate), arrest_rate)) +
  geom_col() +
  labs(
    title = "Visual 2: Arrest rate by sex",
    x = "Subject sex",
    y = "Arrest rate"
  )
```

![](c12-policing-assignment_files/figure-gfm/q5-sex-1.png)<!-- -->

``` r
df_race <-
  df_data %>%
  filter(!is.na(arrest_made), !is.na(subject_race)) %>%
  group_by(subject_race) %>%
  summarize(
    n = n(),
    arrest_rate = mean(arrest_made)
  ) %>%
  arrange(desc(arrest_rate))

df_race
```

    ## # A tibble: 6 × 3
    ##   subject_race                 n arrest_rate
    ##   <fct>                    <int>       <dbl>
    ## 1 hispanic                338213     0.0594 
    ## 2 black                   351536     0.0348 
    ## 3 other                    11000     0.0282 
    ## 4 white                  2529107     0.0224 
    ## 5 asian/pacific islander  166794     0.0165 
    ## 6 unknown                  17013     0.00406

``` r
# visual 3
df_race %>%
  ggplot(aes(fct_reorder(subject_race, arrest_rate), arrest_rate)) +
  geom_col() +
  coord_flip() +
  labs(
    title = "Visual 3: Arrest rate by race",
    x = "Subject race",
    y = "Arrest rate"
  )
```

![](c12-policing-assignment_files/figure-gfm/q5-race-1.png)<!-- -->

``` r
# visual 4: age and sex together within the four largest race groups
# fig.width = 10 so the four panels side by side are wide enough to read
df_data %>%
  filter(
    !is.na(arrest_made),
    !is.na(subject_age),
    !is.na(subject_sex),
    subject_race %in% c("white", "black", "hispanic", "asian/pacific islander")
  ) %>%
  group_by(subject_race, subject_sex, subject_age) %>%
  summarize(
    n = n(),
    arrest_rate = mean(arrest_made)
  ) %>%
  ungroup() %>%
  # leave out ages with fewer than 500 stops so tiny groups don't add noise
  filter(n >= 500) %>%
  # order the panels by arrest rate, highest first
  mutate(subject_race = fct_reorder(subject_race, -arrest_rate)) %>%
  ggplot(aes(subject_age, arrest_rate, color = subject_sex)) +
  geom_line() +
  facet_grid(cols = vars(subject_race)) +
  scale_x_continuous(breaks = seq(20, 80, by = 10)) +
  labs(
    title = "Visual 4: Arrest rate by age and sex within each race",
    x = "Subject age",
    y = "Arrest rate",
    color = "Subject sex"
  )
```

![](c12-policing-assignment_files/figure-gfm/q5-all-1.png)<!-- -->

**Observations**:

- How does `arrest_rate` tend to vary with `subject_age`?
  - In Visual 1, the arrest rate goes up from about 0.02 at ages 17 and
    18 to a peak of about 0.037 near age 28. After that it mostly goes
    down. It is below 0.01 from the late 60s on, apart from one small
    point above age 90.
  - The ages under 17 jump around a lot, up to above 0.09 at age 15. The
    table of the youngest and oldest ages shows ages 10 to 15 each have
    fewer than 500 stops, compared to 17,512 at age 17. Ages this young
    are also unusual for drivers. I don’t trust these points much. The
    ages above 85 jump around too. Each of them has 545 stops or fewer.
  - Visual 4 only shows ages with at least 500 stops in each race and
    sex group, which is why some lines are shorter. After about age 20,
    the male lines in all four race groups also go up to a peak in the
    late 20s and then go down. In the hispanic, black, and white panels
    the male line starts high at the youngest age shown and drops before
    rising again.
- How does `arrest_rate` tend to vary with `subject_sex`?
  - Stopped men are arrested at about twice the rate of stopped women.
    In Visual 2 and the `df_sex` table, the arrest rate is 0.0321 for
    men and 0.0154 for women.
  - In Visual 4, the male line is above the female line at most ages in
    all four race groups. In the white panel the lines cross a few times
    after age 70, where both rates are below 0.01. In the asian/pacific
    islander panel the female line is slightly above the male line at a
    couple of ages. These crossings are small and happen where the rates
    are low. They might just be noise. The female lines stay below about
    0.035 in every panel.
- How does `arrest_rate` tend to vary with `subject_race`?
  - In Visual 3 and the `df_race` table, hispanic subjects have the
    highest arrest rate (0.0594), followed by black (0.0348), other
    (0.0282), white (0.0224), asian/pacific islander (0.0165), and
    unknown (0.00406). The hispanic rate is more than 2.5 times the
    white rate. The black rate is about 1.5 times the white rate.
  - The other and unknown groups are much smaller, with 11,000 and
    17,013 stops in the `df_race` table. The unknown group has the
    lowest rate. In the q4 count table every “unknown” subject has the
    raw value “None - for no operator present citations only”. This
    suggests most of these stops had no driver present, which could
    explain the low arrest rate.
  - In Visual 4, the hispanic male line is the highest of all the
    panels. Its first point is just under 0.1. After that it is above
    0.08 at most ages from 26 to 34 and reaches about 0.087 near age 28.
    That is more than twice the white male peak of about 0.037.
  - These are raw rates. They do not account for differences between the
    groups, like age, sex, or where the stops happened. The models below
    account for age and sex.

# Modeling

<!-- -------------------------------------------------- -->

We’re going to use a model to study the relationship between `subject`
factors and arrest rate, but first we need to understand a bit more
about *dummy variables*

### **q6** Run the following code and interpret the regression coefficients. Answer the the questions under *observations* below.

``` r
## NOTE: No need to edit; inspect the estimated model terms.
fit_q6 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex,
    data = df_data %>%
      filter(
        !is.na(arrest_made),
        subject_race %in% c("white", "black", "hispanic")
      ),
    family = "binomial"
  )

fit_q6 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -2.67    0.0132      -202.  0        
    ## 2 subject_age           -0.0142  0.000280     -50.5 0        
    ## 3 subject_racehispanic   0.513   0.0119        43.3 0        
    ## 4 subject_racewhite     -0.380   0.0103       -37.0 3.12e-299
    ## 5 subject_sexfemale     -0.755   0.00910      -83.0 0

**Observations**:

- Which `subject_race` levels are included in fitting the model?
  - The filter keeps only “white”, “black”, and “hispanic”. Those three
    levels are included.
- Which `subject_race` levels have terms in the model?
  - Only hispanic and white have terms (`subject_racehispanic` and
    `subject_racewhite`). Black has no term, which means black is the
    reference level. In the q3 levels, black is the first of the three
    included levels (“asian/pacific islander” comes first but is
    filtered out).
  - The terms are compared to black. `subject_racehispanic` is 0.513.
    This means hispanic subjects have higher log-odds of arrest than
    black subjects of the same age and sex. `subject_racewhite` is
    -0.380, which means white subjects have lower log-odds of arrest
    than black subjects.
- What do the other terms mean?
  - `subject_age` is -0.0142. Older subjects have slightly lower
    log-odds of arrest for each extra year of age. This fits the mostly
    downward trend after the late 20s in Visual 1. The model uses one
    straight-line term for age, which means it can’t show the rise from
    age 17 to 28 in Visual 1.
  - `subject_sexfemale` is -0.755. Female subjects have lower log-odds
    of arrest than male subjects of the same age and race. This fits
    Visual 2.

You should find that each factor in the model has a level *missing* in
its set of terms. This is because R represents factors against a
*reference level*: The model treats one factor level as “default”, and
each factor model term represents a change from that “default” behavior.
For instance, the model above treats `subject_sex==male` as the
reference level, so the `subject_sexfemale` term represents the *change
in probability* of arrest due to a person being female (rather than
male).

The this reference level approach to coding factors is necessary for
[technical
reasons](https://www.andrew.cmu.edu/user/achoulde/94842/lectures/lecture10/lecture10-94842.html#why-is-one-of-the-levels-missing-in-the-regression),
but it complicates interpreting the model results. For instance; if we
want to compare two levels, neither of which are the reference level, we
have to consider the difference in their model coefficients. But if we
want to compare all levels against one “baseline” level, then we can
relevel the data to facilitate this comparison.

By default `glm` uses the first factor level present as the reference
level. Therefore we can use
`mutate(factor = fct_relevel(factor, "desired_level"))` to set our
`"desired_level"` as the reference factor.

### **q7** Re-fit the logistic regression from q6 setting `"white"` as the reference level for `subject_race`. Interpret the the model terms and answer the questions below.

``` r
## TODO: Re-fit the logistic regression, but set "white" as the reference
## level for subject_race
# build the modeling data once and reuse it in q8 and q9
df_model <-
  df_data %>%
  filter(
    !is.na(arrest_made),
    subject_race %in% c("white", "black", "hispanic")
  ) %>%
  mutate(subject_race = fct_relevel(subject_race, "white"))

fit_q7 <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex,
    data = df_model,
    family = "binomial"
  )

fit_q7 %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -3.05    0.0109      -279.  0        
    ## 2 subject_age           -0.0142  0.000280     -50.5 0        
    ## 3 subject_raceblack      0.380   0.0103        37.0 3.12e-299
    ## 4 subject_racehispanic   0.893   0.00859      104.  0        
    ## 5 subject_sexfemale     -0.755   0.00910      -83.0 0

``` r
# turn log-odds into a probability (from the logistic regression exercise)
inv.logit <- function(x) {
  exp(x) / (1 + exp(x))
}

# model probability of arrest for a 34 year old, the median age in q2
df_q7_pred <-
  expand_grid(
    subject_age = 34,
    subject_race = c("white", "black", "hispanic"),
    subject_sex = c("male", "female")
  ) %>%
  add_predictions(fit_q7, var = "log_odds_ratio") %>%
  mutate(
    pr_arrest = inv.logit(log_odds_ratio),
    # male first so the colors match visual 4
    subject_sex = fct_relevel(subject_sex, "male")
  )

df_q7_pred
```

    ## # A tibble: 6 × 5
    ##   subject_age subject_race subject_sex log_odds_ratio pr_arrest
    ##         <dbl> <chr>        <fct>                <dbl>     <dbl>
    ## 1          34 white        male                 -3.53    0.0284
    ## 2          34 white        female               -4.29    0.0136
    ## 3          34 black        male                 -3.15    0.0410
    ## 4          34 black        female               -3.91    0.0197
    ## 5          34 hispanic     male                 -2.64    0.0667
    ## 6          34 hispanic     female               -3.39    0.0325

``` r
# visual 5
df_q7_pred %>%
  ggplot(aes(fct_reorder(subject_race, pr_arrest), pr_arrest)) +
  geom_point(aes(color = subject_sex), size = 3) +
  labs(
    title = "Visual 5: Model probability of arrest at age 34",
    x = "Subject race",
    y = "Probability of arrest (fit_q7)",
    color = "Subject sex"
  )
```

![](c12-policing-assignment_files/figure-gfm/q7-probability-1.png)<!-- -->

**Observations**:

- Which `subject_race` level has the highest probability of being
  arrested, according to this model? Which has the lowest probability?
  - Hispanic has the highest probability and white has the lowest. In
    the `fit_q7` table both race terms are positive, which means both
    have higher log-odds of arrest than white. `subject_racehispanic`
    (0.893) is larger than `subject_raceblack` (0.380).
  - Visual 5 and the `df_q7_pred` table turn the model into
    probabilities for a 34 year old. For men, the probability of arrest
    is 0.0284 for white, 0.0410 for black, and 0.0667 for hispanic. A
    hispanic man has more than twice the model probability of a white
    man of the same age. The order is the same for women (0.0136,
    0.0197, and 0.0325). This has to happen with this model. Each race
    term adds the same amount to the log-odds at every age and sex.
  - The races are in the same order as the raw rates in Visual 3.
    Accounting for age and sex does not make the differences between
    races go away.
- What could explain this difference in probabilities of arrest across
  race? List **multiple** possibilities.
  - The groups could differ in how often something arrestable is found
    during the stop, like drugs or weapons in the car.
  - Officers could search some groups more often. A search gives more
    chances to find something that leads to an arrest.
  - The stops could happen in different places. If the counties with
    more arrests also have more black and hispanic drivers, race and
    arrest would be linked through location.
  - The reasons for the stops could differ between groups, like speeding
    compared to a seat belt stop.
  - Officers could be biased in deciding whom to arrest.
- Look at the set of variables in the dataset; do any of the columns
  relate to a potential explanation you listed?
  - Yes. `contraband_found` and the `contraband_drugs`,
    `contraband_weapons`, `contraband_alcohol`, and `contraband_other`
    columns relate to whether something arrestable was found.
    `search_conducted` and `search_basis` relate to searches.
    `county_name` and `location` relate to where the stop happened.
    `reason_for_stop` relates to why the driver was stopped. The q2
    summary shows it is NA for 1,659,589 stops, about half of them.
  - No column measures officer bias directly. There is also no column
    for the officer. I can’t check whether a few officers make most of
    the arrests.

One way we can explain differential arrest rates is to include some
measure indicating the presence of an arrestable offense. We’ll do this
in a particular way in the next task.

### **q8** Re-fit the model using a factor indicating the presence of contraband in the subject’s vehicle. Answer the questions under *observations* below.

``` r
## TODO: Repeat the modeling above, but control for whether contraband was found
## during the police stop
fit_q8 <-
  glm(
    formula = arrest_made ~
      subject_age + subject_race + subject_sex + contraband_found,
    data = df_model,
    family = "binomial"
  )

fit_q8 %>% tidy()
```

    ## # A tibble: 6 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -1.72    0.0339      -50.8  0        
    ## 2 subject_age            0.0225  0.000866     26.0  2.19e-149
    ## 3 subject_raceblack     -0.0511  0.0270       -1.90 5.80e-  2
    ## 4 subject_racehispanic   0.221   0.0237        9.31 1.32e- 20
    ## 5 subject_sexfemale     -0.306   0.0257      -11.9  1.06e- 32
    ## 6 contraband_foundTRUE   0.609   0.0192       31.7  4.29e-221

``` r
# contraband_found is only filled in when a search happened
df_model %>%
  group_by(search_conducted) %>%
  summarize(
    stops = n(),
    contraband_recorded = sum(!is.na(contraband_found))
  )
```

    ## # A tibble: 2 × 3
    ##   search_conducted   stops contraband_recorded
    ##   <lgl>              <int>               <int>
    ## 1 FALSE            3165057                   0
    ## 2 TRUE               53799               53799

``` r
# the q7 model again, but fit only on the stops where contraband was recorded
fit_q8_searched <-
  glm(
    formula = arrest_made ~ subject_age + subject_race + subject_sex,
    data = df_model %>% filter(!is.na(contraband_found)),
    family = "binomial"
  )

fit_q8_searched %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -1.25    0.0299      -42.0  0        
    ## 2 subject_age            0.0184  0.000847     21.7  1.19e-104
    ## 3 subject_raceblack     -0.0767  0.0267       -2.88 4.03e-  3
    ## 4 subject_racehispanic   0.163   0.0234        6.99 2.76e- 12
    ## 5 subject_sexfemale     -0.340   0.0255      -13.4  1.17e- 40

``` r
# race terms from the three models side by side
df_race_terms <-
  bind_rows(
    fit_q7 %>% tidy() %>% mutate(model = "q7 all stops"),
    fit_q8_searched %>% tidy() %>% mutate(model = "searched stops"),
    fit_q8 %>% tidy() %>% mutate(model = "q8 searched + contraband")
  ) %>%
  filter(str_detect(term, "subject_race")) %>%
  select(model, term, estimate, std.error) %>%
  # rough interval of estimate plus or minus 1.96 standard errors
  mutate(
    lower = estimate - 1.96 * std.error,
    upper = estimate + 1.96 * std.error
  )

df_race_terms
```

    ## # A tibble: 6 × 6
    ##   model                    term               estimate std.error  lower    upper
    ##   <chr>                    <chr>                 <dbl>     <dbl>  <dbl>    <dbl>
    ## 1 q7 all stops             subject_raceblack    0.380    0.0103   0.360  0.400  
    ## 2 q7 all stops             subject_racehispa…   0.893    0.00859  0.876  0.909  
    ## 3 searched stops           subject_raceblack   -0.0767   0.0267  -0.129 -0.0244 
    ## 4 searched stops           subject_racehispa…   0.163    0.0234   0.118  0.209  
    ## 5 q8 searched + contraband subject_raceblack   -0.0511   0.0270  -0.104  0.00173
    ## 6 q8 searched + contraband subject_racehispa…   0.221    0.0237   0.174  0.267

``` r
# visual 6
df_race_terms %>%
  mutate(
    model = fct_relevel(
      model,
      "q7 all stops",
      "searched stops",
      "q8 searched + contraband"
    ),
    term = str_remove(term, "subject_race")
  ) %>%
  ggplot(aes(model, estimate, color = term)) +
  geom_hline(yintercept = 0, linetype = "dashed") +
  geom_line(aes(group = term)) +
  geom_errorbar(aes(ymin = lower, ymax = upper), width = 0.1) +
  geom_point(size = 3) +
  labs(
    title = "Visual 6: Race terms (compared to white) in each model",
    x = "Model",
    y = "Estimate (log-odds)",
    color = "Subject race"
  )
```

![](c12-policing-assignment_files/figure-gfm/q8-compare-1.png)<!-- -->

**Observations**:

- How does controlling for found contraband affect the `subject_race`
  terms in the model?
  - Going from `fit_q7` to `fit_q8`, both race terms get much closer
    to 0. The dashed line at 0 in Visual 6 is where a group has the same
    log-odds as white subjects. In Visual 6 and the `df_race_terms`
    table, `subject_raceblack` goes from 0.380 to -0.0511.
    `subject_racehispanic` goes from 0.893 to 0.221.
  - This drop does not come from the contraband term. The `q8-searched`
    table shows `contraband_found` is only recorded for the 53,799
    searched stops, out of 3,218,856 stops in `df_model`. The model
    drops rows with NA. This means `fit_q8` only uses searched stops.
  - To separate the two, I fit the `fit_q7` model again on only the
    searched stops (`fit_q8_searched`). In Visual 6, the whole drop
    happens between “q7 all stops” and “searched stops”, before
    contraband is added. Adding contraband then moves both terms up a
    little. The black term goes from -0.0767 to -0.0511, a bit closer
    to 0. The hispanic term goes from 0.163 to 0.221, a bit farther
    from 0. Among searched stops, controlling for contraband makes the
    hispanic gap slightly bigger.
  - The `lower` and `upper` columns in the `df_race_terms` table are the
    estimate plus or minus 1.96 times the std.error. They are the error
    bars in Visual 6. For `fit_q8`, the hispanic interval goes from
    about 0.174 to 0.267 and does not include 0. Among searched stops
    with the same age, sex, and contraband result, hispanic subjects
    still have higher log-odds of arrest than white subjects. The black
    interval goes from about -0.104 to 0.002 and includes 0. I can’t say
    black and white subjects in those stops are arrested at different
    rates.
  - `contraband_foundTRUE` is 0.609 in the `fit_q8` table. Among
    searched stops, finding contraband goes with higher log-odds of
    arrest.
- What does the *finding of contraband* tell us about the stop? What
  does it *not* tell us about the stop?
  - It tells us the officer searched the car and found contraband, like
    drugs or weapons. That can give the officer a reason to arrest.
  - It does not tell us why the driver was stopped, why the officer
    decided to search, or whether the search was fair. On its own,
    `contraband_found` does not say what was found. The data has
    `contraband_drugs`, `contraband_weapons`, `contraband_alcohol`, and
    `contraband_other` columns for the type. No column says how much was
    found. It also says nothing about the 3,165,057 stops with no search
    in the `q8-searched` table, about 98% of the stops. Those drivers
    might or might not have had contraband.
  - Since `fit_q8` only uses searched stops, it can’t tell us about
    arrests in most stops. It also can’t tell us whether black and
    hispanic drivers were more likely to be searched in the first place.
    I look at that in q9.

### **q9** Go deeper: Pose at least one more question about the data and fit at least one more model in support of answering that question.

``` r
df_search <-
  df_model %>%
  group_by(subject_race) %>%
  summarize(
    stops = n(),
    searches = sum(search_conducted),
    search_rate = mean(search_conducted),
    contraband_rate = mean(contraband_found, na.rm = TRUE)
  )

df_search
```

    ## # A tibble: 3 × 5
    ##   subject_race   stops searches search_rate contraband_rate
    ##   <fct>          <int>    <int>       <dbl>           <dbl>
    ## 1 white        2529107    34428      0.0136           0.519
    ## 2 black         351536     8427      0.0240           0.484
    ## 3 hispanic      338213    10944      0.0324           0.445

``` r
# visual 7: races ordered by search rate in both panels
df_search %>%
  mutate(subject_race = fct_reorder(subject_race, search_rate)) %>%
  pivot_longer(
    cols = c(search_rate, contraband_rate),
    names_to = "measure",
    values_to = "rate"
  ) %>%
  mutate(
    measure = if_else(
      measure == "search_rate",
      "search_rate (out of all stops)",
      "contraband_rate (out of searched stops)"
    ),
    measure = fct_relevel(measure, "search_rate (out of all stops)")
  ) %>%
  ggplot(aes(subject_race, rate)) +
  geom_col() +
  facet_wrap(~measure, scales = "free_y") +
  labs(
    title = "Visual 7: Search rate and contraband rate by race",
    x = "Subject race",
    y = "Rate"
  )
```

![](c12-policing-assignment_files/figure-gfm/q9-rates-1.png)<!-- -->

``` r
# chance of being searched, out of all stops
fit_q9_search <-
  glm(
    formula = search_conducted ~ subject_age + subject_race + subject_sex,
    data = df_model,
    family = "binomial"
  )

fit_q9_search %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)           -2.76    0.0141      -195.  0        
    ## 2 subject_age           -0.0379  0.000406     -93.2 0        
    ## 3 subject_raceblack      0.461   0.0124        37.1 1.84e-301
    ## 4 subject_racehispanic   0.685   0.0113        60.8 0        
    ## 5 subject_sexfemale     -0.728   0.0114       -63.8 0

``` r
# chance that a search finds contraband, out of searched stops
fit_q9_contraband <-
  glm(
    formula = contraband_found ~ subject_age + subject_race + subject_sex,
    data = df_model %>% filter(search_conducted),
    family = "binomial"
  )

fit_q9_contraband %>% tidy()
```

    ## # A tibble: 5 × 5
    ##   term                 estimate std.error statistic   p.value
    ##   <chr>                   <dbl>     <dbl>     <dbl>     <dbl>
    ## 1 (Intercept)            0.939   0.0288       32.6  8.72e-234
    ## 2 subject_age           -0.0258  0.000837    -30.9  4.13e-209
    ## 3 subject_raceblack     -0.191   0.0248       -7.70 1.41e- 14
    ## 4 subject_racehispanic  -0.360   0.0225      -16.0  1.21e- 57
    ## 5 subject_sexfemale     -0.266   0.0231      -11.5  1.03e- 30

**Observations**:

- Document your question and findings
  - My question is whether black and hispanic drivers are searched more
    often than white drivers. I also wanted to know whether contraband
    is found as often when they are searched.
  - Yes, black and hispanic drivers are searched more often. In Visual 7
    and the `df_search` table, the search rate is 0.0136 for white
    drivers, 0.0240 for black drivers, and 0.0324 for hispanic drivers.
    Hispanic drivers are searched more than twice as often as white
    drivers.
  - No, contraband is found less often when black and hispanic drivers
    are searched. The contraband rate only counts searched stops. In the
    `contraband_rate` panel of Visual 7 and the `df_search` table, it is
    0.519 for white drivers, 0.484 for black drivers, and 0.445 for
    hispanic drivers. The order is the opposite of the `search_rate`
    panel.
  - The models agree with Visual 7 for drivers of the same age and sex.
    In the `fit_q9_search` table, `subject_raceblack` (0.461) and
    `subject_racehispanic` (0.685) are positive. Both groups have higher
    log-odds of being searched than white drivers. In the
    `fit_q9_contraband` table, both terms are negative (-0.191 and
    -0.360). Their searches have lower log-odds of finding contraband.
  - None of these four race terms are close to 0 compared to their
    std.error. In both tables the `statistic` column (estimate divided
    by std.error) is above 7 or below -7 for every race term. An
    interval of the estimate plus or minus 1.96 times the std.error
    would not include 0 for any of them.
  - If officers needed the same amount of evidence to search everyone, I
    would expect searches of black and hispanic drivers to find
    contraband about as often as searches of white drivers. The lower
    rate suggests officers may search black and hispanic drivers with
    less evidence.
  - I can’t be sure of this from these models. They only include age,
    sex, and race. The groups could be stopped in different places or
    searched for different reasons. Adding `county_name` to both models
    would show whether the gaps stay when comparing drivers in the same
    county. Adding `search_basis` to the contraband model would show
    whether the gap in contraband found stays for the same type of
    search. `search_basis` describes why a search happened, which means
    it only applies to searched stops. It can’t go in the search model.
    The data also only covers the Massachusetts State Police from 2007
    to 2015. These results might not hold for other police departments
    or years.

## Further Reading

<!-- -------------------------------------------------- -->

- Stanford Open Policing Project
  [findings](https://openpolicing.stanford.edu/findings/).
