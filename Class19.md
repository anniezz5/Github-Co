# Class19
Alondra Mariscal

``` r
library(tidyverse)
```

    ── Attaching core tidyverse packages ──────────────────────── tidyverse 2.0.0 ──
    ✔ dplyr     1.2.1     ✔ readr     2.2.0
    ✔ forcats   1.0.1     ✔ stringr   1.6.0
    ✔ ggplot2   4.0.3     ✔ tibble    3.3.1
    ✔ lubridate 1.9.5     ✔ tidyr     1.3.2
    ✔ purrr     1.2.2     
    ── Conflicts ────────────────────────────────────────── tidyverse_conflicts() ──
    ✖ dplyr::filter() masks stats::filter()
    ✖ dplyr::lag()    masks stats::lag()
    ℹ Use the conflicted package (<http://conflicted.r-lib.org/>) to force all conflicts to become errors

``` r
library(jsonlite)
```

    Attaching package: 'jsonlite'

    The following object is masked from 'package:purrr':

        flatten

``` r
library(lubridate)
```

> Q1. Investigating pertussis cases by year

``` r
cdc <- read.csv("pertussis.csv")
head(cdc)
```

      Year   Cases    Status
    1 1922 107,473 Finalized
    2 1923 164,191 Finalized
    3 1924 165,418 Finalized
    4 1925 152,003 Finalized
    5 1926 202,210 Finalized
    6 1927 181,411 Finalized

``` r
cdc <- read.csv("pertussis.csv")
cdc$Cases <- parse_number(cdc$Cases)

ggplot(cdc, aes(Year, Cases)) +
  geom_line() +
  labs(x = "Year", y = "Pertussis Cases")
```

![](Class19_files/figure-commonmark/unnamed-chunk-3-1.png)

> Q2. Vaccine introduction

``` r
ggplot(cdc, aes(Year, Cases)) +
  geom_line() +
  geom_vline(xintercept = 1948, col = "blue") +
  geom_vline(xintercept = 1992, col = "red") +
  geom_vline(xintercept = 2005, col = "green")
```

![](Class19_files/figure-commonmark/unnamed-chunk-4-1.png)

Pertussis cases decreased dramatically after the introduction of the wP
vaccine in 1948. However, cases began increasing again after the switch
to the aP vaccine in 1992.

> Q3. Why did cases increase?

After the introduction of the aP vaccine, pertussis cases began
increasing again. One possible explanation is that immunity from the aP
vaccine wanes faster than immunity from the wP vaccine.

> Q4. Number of aP and wP subjects

``` r
subject <- read_json(
  "https://www.cmi-pb.org/api/subject",
  simplifyVector = TRUE
)

table(subject$infancy_vac)
```

    aP wP 
    87 85 

> Q5. Number of male and female subjects

``` r
table(subject$biological_sex)
```

    Female   Male 
       112     60 

> Q6. Breakdown of race and biological sex

``` r
table(subject$race, subject$biological_sex)
```

                                               
                                                Female Male
      American Indian/Alaska Native                  0    1
      Asian                                         32   12
      Black or African American                      2    3
      More Than One Race                            15    4
      Native Hawaiian or Other Pacific Islander      1    1
      Unknown or Not Reported                       14    7
      White                                         48   32

> Q7. Average ages and significant differences

``` r
subject$age <- today() - ymd(subject$year_of_birth)

subject$age_years <- time_length(subject$age, "years")

subject |>
  group_by(infancy_vac) |>
  summarize(mean_age = mean(age_years, na.rm = TRUE))
```

    # A tibble: 2 × 2
      infancy_vac mean_age
      <chr>          <dbl>
    1 aP              28.8
    2 wP              37.6

``` r
t.test(age_years ~ infancy_vac, data = subject)
```

        Welch Two Sample t-test

    data:  age_years by infancy_vac
    t = -12.918, df = 104.03, p-value < 2.2e-16
    alternative hypothesis: true difference in means between group aP and group wP is not equal to 0
    95 percent confidence interval:
     -10.094058  -7.407351
    sample estimates:
    mean in group aP mean in group wP 
            28.82485         37.57555 

The average age of the wP group is 37.56 years, while the average age of
the aP group is 28.81 years. The difference is statistically significant
(p-value less than 2.2 × 10⁻¹⁶). This is consistent with the historical
transition from the wP vaccine to the aP vaccine.

> Q8. Age at time of boost

``` r
subject$age_at_boost <- time_length(
  ymd(subject$date_of_boost) -
  ymd(subject$year_of_birth), "years"
)

subject |>
  select(subject_id, infancy_vac, age_at_boost)
```

        subject_id infancy_vac age_at_boost
    1            1          wP     30.69678
    2            2          wP     51.07461
    3            3          wP     33.77413
    4            4          wP     28.65982
    5            5          wP     25.65914
    6            6          wP     28.77481
    7            7          wP     35.84942
    8            8          wP     34.14921
    9            9          aP     20.56400
    10          10          wP     34.56263
    11          11          wP     30.65845
    12          12          wP     34.56263
    13          13          aP     19.56194
    14          14          wP     23.61944
    15          15          wP     27.61944
    16          16          wP     29.56331
    17          17          wP     36.69815
    18          18          aP     19.65777
    19          19          wP     22.73511
    20          20          wP     35.65777
    21          21          wP     33.65914
    22          22          wP     31.65777
    23          23          wP     25.73580
    24          24          wP     24.70089
    25          25          wP     28.70089
    26          26          wP     33.73580
    27          27          aP     19.73443
    28          28          wP     34.73511
    29          29          aP     19.73443
    30          30          wP     28.73648
    31          31          wP     27.73443
    32          32          aP     19.81109
    33          33          wP     26.77344
    34          34          wP     33.81246
    35          35          wP     25.77413
    36          36          aP     19.81109
    37          37          aP     18.85010
    38          38          aP     19.81109
    39          39          wP     31.81109
    40          40          wP     22.81177
    41          41          wP     31.84942
    42          42          aP     19.84942
    43          43          aP     18.85010
    44          44          aP     18.85010
    45          45          aP     19.90691
    46          46          aP     18.85010
    47          47          aP     20.90897
    48          48          aP     19.04449
    49          49          aP     20.04381
    50          50          aP     19.90691
    51          51          aP     19.90691
    52          52          aP     19.00616
    53          53          aP     19.00616
    54          54          aP     20.04381
    55          55          aP     20.04381
    56          56          aP     20.07940
    57          57          aP     21.08145
    58          58          aP     20.07940
    59          59          aP     20.07940
    60          60          aP     20.07940
    61          61          wP     32.26557
    62          62          wP     25.90007
    63          63          wP     23.90144
    64          64          wP     25.90007
    65          65          wP     28.91992
    66          66          wP     42.92129
    67          67          wP     47.07461
    68          68          wP     47.07461
    69          69          wP     29.07324
    70          70          aP     21.07324
    71          71          aP     21.07324
    72          72          wP     28.15058
    73          73          wP     24.15058
    74          74          wP     24.15058
    75          75          aP     21.14990
    76          76          aP     21.14990
    77          77          wP     31.20876
    78          78          wP     26.20671
    79          79          wP     32.20808
    80          80          wP     27.20876
    81          81          wP     26.20671
    82          82          aP     21.20739
    83          83          aP     20.26557
    84          84          aP     22.26420
    85          85          aP     19.32375
    86          86          aP     21.32238
    87          87          aP     19.32375
    88          88          aP     19.32375
    89          89          aP     22.41752
    90          90          aP     20.41889
    91          91          aP     21.41821
    92          92          aP     19.47707
    93          93          aP     23.47707
    94          94          aP     20.47639
    95          95          aP     21.47570
    96          96          aP     19.47707
    97          97          wP     35.90965
    98          98          wP     28.73648
    99          99          aP     22.68309
    100        100          aP     20.83231
    101        101          aP     18.83368
    102        102          aP     18.83368
    103        103          wP     27.68241
    104        104          wP     32.68172
    105        105          wP     27.68241
    106        106          aP     25.68378
    107        107          aP     23.68241
    108        108          wP     26.73785
    109        109          wP     32.73648
    110        110          aP     24.73648
    111        111          wP     25.79603
    112        112          aP     25.79603
    113        113          aP     25.79603
    114        114          wP     31.79466
    115        115          aP     19.83299
    116        116          aP     21.91102
    117        117          aP     27.90965
    118        118          aP     24.06297
    119        119          aP     23.90965
    120        120          wP     27.12115
    121        121          aP     22.12183
    122        122          aP     23.12115
    123        123          wP     26.17933
    124        124          aP     22.17933
    125        125          wP     29.17728
    126        126          wP     29.23477
    127        127          aP     26.23682
    128        128          wP     28.29295
    129        129          wP     31.29363
    130        130          wP     26.29432
    131        131          aP     24.35044
    132        132          wP     27.35113
    133        133          aP     25.40999
    134        134          wP     32.41068
    135        135          wP     27.56194
    136        136          wP     27.41136
    137        137          aP     24.50650
    138        138          aP     22.56263
    139        139          wP     29.56057
    140        140          aP     21.69473
    141        141          wP     26.69678
    142        142          aP     31.90691
    143        143          aP     19.90691
    144        144          aP     23.90691
    145        145          aP     20.90623
    146        146          wP     31.00616
    147        147          aP     23.00616
    148        148          wP     35.00616
    149        149          wP     32.00548
    150        150          wP     32.00548
    151        151          wP     31.04449
    152        152          wP     28.12047
    153        153          aP     25.11978
    154        154          aP     26.11910
    155        155          aP     26.19302
    156        156          aP     22.19302
    157        157          aP     26.19302
    158        158          aP     23.19507
    159        159          wP     29.19370
    160        160          aP     27.32923
    161        161          aP     30.32717
    162        162          aP     24.55852
    163        163          wP     30.55715
    164        164          wP     32.55852
    165        165          wP     30.55715
    166        166          aP     22.67488
    167        167          aP     26.67488
    168        168          wP     32.67625
    169        169          aP     20.67625
    170        170          wP     31.75086
    171        171          wP     20.86516
    172        172          wP     36.06297

The age at the time of boost was calculated for all 172 subjects by
subtracting their date of birth from their date of boost.

> Q9. Compare age distributions

``` r
ggplot(subject) +
  aes(infancy_vac, age_at_boost, fill = infancy_vac) +
  geom_boxplot() +
  labs(x = "Vaccine Type", y = "Age at Boost")
```

![](Class19_files/figure-commonmark/unnamed-chunk-10-1.png)

``` r
t.test(age_at_boost ~ infancy_vac, data = subject)
```

        Welch Two Sample t-test

    data:  age_at_boost by infancy_vac
    t = -13.31, df = 128.25, p-value < 2.2e-16
    alternative hypothesis: true difference in means between group aP and group wP is not equal to 0
    95 percent confidence interval:
     -9.700267 -7.189432
    sample estimates:
    mean in group aP mean in group wP 
            21.91772         30.36257 

Yes, the two groups are significantly different. The average age at
boost was 21.92 years for the aP group and 30.36 years for the wP group.
The Welch two-sample t-test confirms that this difference is
statistically significant (p-value less than 2.2 × 10⁻¹⁶).

> Q10. Join specimen and subject tables

``` r
specimen <- read_json(
  "https://www.cmi-pb.org/api/specimen",
  simplifyVector = TRUE
)

meta <- inner_join(specimen, subject, by = "subject_id")

dim(meta)
```

    [1] 1503   16

``` r
head(meta)
```

      specimen_id subject_id actual_day_relative_to_boost
    1           1          1                           -3
    2           2          1                            1
    3           3          1                            3
    4           4          1                            7
    5           5          1                           11
    6           6          1                           32
      planned_day_relative_to_boost specimen_type visit infancy_vac biological_sex
    1                             0         Blood     1          wP         Female
    2                             1         Blood     2          wP         Female
    3                             3         Blood     3          wP         Female
    4                             7         Blood     4          wP         Female
    5                            14         Blood     5          wP         Female
    6                            30         Blood     6          wP         Female
                   ethnicity  race year_of_birth date_of_boost      dataset
    1 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    2 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    3 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    4 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    5 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
    6 Not Hispanic or Latino White    1986-01-01    2016-09-12 2020_dataset
             age age_years age_at_boost
    1 14949 days  40.92813     30.69678
    2 14949 days  40.92813     30.69678
    3 14949 days  40.92813     30.69678
    4 14949 days  40.92813     30.69678
    5 14949 days  40.92813     30.69678
    6 14949 days  40.92813     30.69678

The merged data frame contains 1,503 rows and 16 columns.

> Q11. Join meta and titer

``` r
titer <- read_json(
  "https://www.cmi-pb.org/api/plasma_ab_titer",
  simplifyVector = TRUE
)

abdata <- inner_join(titer, meta, by = "specimen_id")

dim(abdata)
```

    [1] 52576    23

The merged data frame contains 52,576 rows and 23 columns.

> Q12. Number of entries for each isotype

``` r
table(abdata$isotype)
```

      IgE   IgG  IgG1  IgG2  IgG3  IgG4 
     6698  5389 10117 10124 10124 10124 

> Q13. Summary boxplot

``` r
igg <- abdata |> filter(isotype == "IgG")

ggplot(igg) +
  aes(MFI_normalised, antigen) +
  geom_boxplot() +
  xlim(0, 75) +
  facet_wrap(vars(visit), nrow = 2)
```

    Warning: Removed 5 rows containing non-finite outside the scale range
    (`stat_boxplot()`).

![](Class19_files/figure-commonmark/unnamed-chunk-14-1.png)

> Q14. Which antigens show differences and why?

Antigens such as PT, PRN, FHA, and FIM2/3 are expected to show changes
in IgG antibody levels following the booster because they are associated
with the pertussis vaccine. Control antigens are not expected to show
the same response.

> Q15. Compare two antigens

``` r
igg |>
  filter(antigen %in% c("FIM2/3", "OVA")) |>
  filter(visit %in% 1:8) |>
  ggplot() +
  aes(x = MFI_normalised,
      y = antigen,
      col = infancy_vac) +
  geom_boxplot(show.legend = TRUE) +
  facet_wrap(vars(visit), nrow = 2) +
  theme_bw()
```

![](Class19_files/figure-commonmark/unnamed-chunk-15-1.png)

> Q16. Compare antigen time courses

FIM2/3 antibody levels are expected to increase after the booster and
eventually decline, while OVA levels remain relatively stable. PT, PRN,
and FHA may follow a similar trend because they are also pertussis
vaccine-associated antigens.

> Q17. Differences between aP and wP

Both groups are expected to produce antibody responses following the
booster. However, individual variation and overlap between the groups
may make it difficult to distinguish clear differences between aP and wP
responses.

> Q18. IGHG1 gene expression

``` r
url <- "https://www.cmi-pb.org/api/v2/rnaseq?versioned_ensembl_gene_id=eq.ENSG00000211896.7"

rna <- read_json(url, simplifyVector = TRUE)

ssrna <- inner_join(rna, meta, by = "specimen_id")

ggplot(ssrna) +
  aes(visit, tpm, group = subject_id) +
  geom_point() +
  geom_line(alpha = 0.2)
```

![](Class19_files/figure-commonmark/unnamed-chunk-16-1.png)

> Q19. Gene expression relative to boost

``` r
ssrna |>
  filter(planned_day_relative_to_boost < 100) |>
  ggplot() +
  aes(planned_day_relative_to_boost,
      tpm, group = subject_id) +
  geom_point() +
  geom_line(alpha = 0.2)
```

![](Class19_files/figure-commonmark/unnamed-chunk-17-1.png)

``` r
ssrna |>
  filter(planned_day_relative_to_boost < 100) |>
  group_by(planned_day_relative_to_boost) |>
  summarize(mean_tpm = mean(tpm, na.rm = TRUE)) |>
  arrange(desc(mean_tpm))
```

    # A tibble: 10 × 2
       planned_day_relative_to_boost mean_tpm
                               <int>    <dbl>
     1                             7    1104.
     2                            28     778.
     3                            14     593.
     4                            30     493.
     5                           -30     343.
     6                             3     282.
     7                             1     275.
     8                           -14     222.
     9                             0     207.
    10                            60     164.

IGHG1 gene expression reaches its highest average level on day 7
following the booster, with a mean TPM of 1,104.28.

> Q20. Gene expression vs. antibody levels

Gene expression peaks on day 7, while antibody levels peak around day
14. Gene expression peaks first because transcription occurs before
translation, and additional time is required for antibodies to be
produced, secreted, and accumulated in the blood.
