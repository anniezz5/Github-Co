# Class 17
Alondra Mariscal

- [Section 4: Population Scale
  Analysis](#section-4-population-scale-analysis)
  - [Q13: Determine the sample size and median expression levels for
    each
    genotype.](#q13-determine-the-sample-size-and-median-expression-levels-for-each-genotype)
  - [Q14: Generate a boxplot for each genotype and explain the effect of
    the SNP on ORMDL3
    expression.](#q14-generate-a-boxplot-for-each-genotype-and-explain-the-effect-of-the-snp-on-ormdl3-expression)

# Section 4: Population Scale Analysis

## Q13: Determine the sample size and median expression levels for each genotype.

``` r
data <- read.table(
  "https://bioboot.github.io/bimm143_F26/class-material/rs8067378_ENSG00000172057.6.txt",
  header = TRUE
)

head(data)
```

       sample geno      exp
    1 HG00367  A/G 28.96038
    2 NA20768  A/G 20.24449
    3 HG00361  A/A 31.32628
    4 HG00135  A/A 34.11169
    5 NA18870  G/G 18.25141
    6 NA11993  A/A 32.89721

``` r
table(data$geno)
```

    A/A A/G G/G 
    108 233 121 

``` r
tapply(data$exp, data$geno, median)
```

         A/A      A/G      G/G 
    31.24847 25.06486 20.07363 

The A/A genotype had 108 samples with a median expression of 31.25. The
A/G genotype had 233 samples with a median expression of 25.06, and the
G/G genotype had 121 samples with a median expression of 20.07. The A/G
genotype had the largest sample size, while the A/A genotype had the
highest median expression.

## Q14: Generate a boxplot for each genotype and explain the effect of the SNP on ORMDL3 expression.

``` r
boxplot(exp ~ geno,
        data = data,
        col = c("lightblue", "lavender", "lightpink"),
        xlab = "Genotype",
        ylab = "ORMDL3 Expression",
        main = "ORMDL3 Expression by Genotype")
```

![](Class-17_files/figure-commonmark/unnamed-chunk-4-1.png)

The boxplot shows that individuals with the A/A genotype have higher
ORMDL3 expression compared to individuals with the G/G genotype.
Individuals with the A/G genotype have intermediate expression levels.
This suggests that rs8067378 is associated with ORMDL3 expression, as
expression decreases with an increasing number of G alleles.
