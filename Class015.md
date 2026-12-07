# Class015
Alondra Mariscal

## Class 15: AWS Lab Questions

### Q1. What does the star character accomplish in `gunzip *.faa.gz`?

The `*` is a wildcard that matches any sequence of characters. This
allows `gunzip` to decompress all files ending in `.faa.gz` at once.

### Q2. How many sequences are in `mouse.1.protein.faa`?

There are 57,055 sequences.

### Q3. What happens if you run the `head` command without `> mm-first.fa`?

The output is displayed in the terminal instead of being saved to
`mm-first.fa`.

### Q4. What happens if you use `>> mm-first.fa` instead?

The output is appended to the existing file instead of overwriting it.

### Q5. How would you determine how many sequences are in `mm-second.fa`?

I would use the command `grep -c "^>" mm-second.fa` to count the FASTA
headers, since each sequence begins with a `>` character.

## Q6. BLAST Results

``` r
res <- read.delim(
  "~/Desktop/Class15/mm-second.x.zebrafish.tsv",
  header = FALSE
)

nrow(res)
```

    [1] 52447

### Q6. How many alignments did we generate statistics for in total?

The BLAST search generated statistics for a total of **52,447 protein
sequence alignments** between mouse and zebrafish. I determined this by
importing the BLAST results into R and using the `nrow(res)` function to
count the number of rows in the dataset. Each row represents one
alignment.

## Q7. Using the ggplot2 package make a histogram of the bitscore values. What do you notice here? Recall that larger bitscores are better. What are the 6 number summary statistics of these bitscore values?

``` r
library(ggplot2)

ggplot(res, aes(x = V12)) +
  geom_histogram(bins = 30) +
  labs(
    title = "Distribution of BLAST Bitscores",
    x = "Bitscore",
    y = "Frequency"
  )
```

![](Class015_files/figure-commonmark/unnamed-chunk-2-1.png)

``` r
summary(res$V12)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
       26.2   184.0   225.0   223.3   266.0   897.0 

``` r
summary(res$V12)
```

       Min. 1st Qu.  Median    Mean 3rd Qu.    Max. 
       26.2   184.0   225.0   223.3   266.0   897.0 

### Q7. BLAST Bitscore Distribution

The histogram shows that most BLAST alignments have bitscores
concentrated around 200–300, with fewer alignments having much higher
scores. The minimum bitscore was 26.2, the first quartile was 184.0, the
median was 225.0, the mean was 223.3, the third quartile was 266.0, and
the maximum was 897.0. The distribution has a tail extending toward
higher scores, indicating that some protein alignments are much stronger
than others.

## Q8. From a new plot determine if there is a straightforward relationship between percent identity (pident) and bitscore (bitscore) for the alignments we generated (i.e. a plot of pident vs bitscore)?

``` r
ggplot(res, aes(x = V3, y = V12)) +
  geom_point(alpha = 0.2) +
  labs(
    title = "Percent Identity vs. Bitscore",
    x = "Percent Identity",
    y = "Bit Score"
  )
```

![](Class015_files/figure-commonmark/unnamed-chunk-4-1.png)

There is not a straightforward relationship between percent identity and
bitscore. Although higher percent identity can lead to higher bitscores,
bitscores also depend on the length of the alignment. This means that
two alignments with similar percent identities can have different
bitscores depending on their lengths.

## Q9. Finally, generate the following plot with associated trend line?

``` r
ggplot(res, aes(x = V3 * V4, y = V12)) +
  geom_point(alpha = 0.2) +
  geom_smooth(method = "lm", se = FALSE,
              color = "red") +
  labs(
    title = "Bitscore vs. Percent Identity x Alignment Length",
    x = "Percent Identity * Alignment Length",
    y = "Bit Score"
  )
```

    `geom_smooth()` using formula = 'y ~ x'

![](Class015_files/figure-commonmark/unnamed-chunk-5-1.png)

The plot shows a strong positive relationship between bitscore and
percent identity multiplied by alignment length. As the product
increases, the bitscore generally increases as well. This makes sense
because bitscores depend on both sequence similarity and alignment
length.

The alignment length is not always exactly equal to qend - qstart
because alignment length includes gaps, while the difference between the
start and end positions measures the span of the query sequence. Also,
sequence positions are counted inclusively, so the query span is qend -
qstart + 1.

## Q10. Can you generate a similar plot with -log(evalue) on the y-axis? Why do we typically work with -log values in this case? Note that an E-value of exactly 0 gives Inf here, so those points will be dropped from your plot.

``` r
ggplot(subset(res, V11 > 0),
       aes(x = V3 * V4, y = -log(V11))) +
  geom_point(alpha = 0.2) +
  geom_smooth(method = "lm", se = FALSE,
              color = "red") +
  labs(
    title = "-log(E-value) vs. Percent Identity x Alignment Length",
    x = "Percent Identity * Alignment Length",
    y = "-log(E-value)"
  )
```

    `geom_smooth()` using formula = 'y ~ x'

![](Class015_files/figure-commonmark/unnamed-chunk-6-1.png)

The plot shows that as percent identity multiplied by alignment length
increases, the negative log E-value generally increases as well. This
indicates that stronger alignments tend to have smaller E-values. We
typically use negative logarithms because E-values can be extremely
small and span many orders of magnitude. Taking the negative logarithm
makes them easier to visualize and compare. An E-value of exactly zero
produces infinity, so those points are excluded from the plot.
