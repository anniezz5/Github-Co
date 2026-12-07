# Class012
Alondra Mariscal

## Background

Today we will do our first RNASeq analysis of a datasetfrom a study of a
common synthetic glucocorticoid, called dexamethasone, on airway smooth
muscle cells.

## Data Import

There are two input CSV files to read, the first is so-called “counts”
data, the second is metadata about the design of the experiment
(i.e. the columns in “courts”):

``` r
counts<- read.csv("airway_scaledcounts.csv", row.names=1)
metadata<- read.csv("airway_metadata.csv")
```

> Q1. How many genes are in this dataset?

``` r
nrow(counts)
```

    [1] 38694

There are 38,694 genes in this dataset.

> Q2. How many ‘control’ cell lines do we have?

``` r
ncol(counts)
```

    [1] 8

``` r
sum(metadata$dex == "control")
```

    [1] 4

``` r
table(metadata$dex)
```

    control treated 
          4       4 

``` r
metadata$dex
```

    [1] "control" "treated" "control" "treated" "control" "treated" "control"
    [8] "treated"

``` r
sum(metadata$dex=="control")
```

    [1] 4

There are 4 control cell lines in the dataset, with 8 total samples
consisting of 4 control and 4 treated samples.

## Analysis

``` r
head(counts)
```

                    SRR1039508 SRR1039509 SRR1039512 SRR1039513 SRR1039516
    ENSG00000000003        723        486        904        445       1170
    ENSG00000000005          0          0          0          0          0
    ENSG00000000419        467        523        616        371        582
    ENSG00000000457        347        258        364        237        318
    ENSG00000000460         96         81         73         66        118
    ENSG00000000938          0          0          1          0          2
                    SRR1039517 SRR1039520 SRR1039521
    ENSG00000000003       1097        806        604
    ENSG00000000005          0          0          0
    ENSG00000000419        781        417        509
    ENSG00000000457        447        330        324
    ENSG00000000460         94        102         74
    ENSG00000000938          0          0          0

### Our Plan

We cant to compare “control” vs “treated” (i.e. no-drug vs drug
experiments). We can calculate the mean count value for every gene
(rows) in all 4 “control” experiments and compare it to the mean “count”
value in all “treated” experiments (i.e columns).

1.  Extract all “control” columns
2.  Calculate the mean for each row (gene) of these columns
3.  Do the same for “treated” to get a `treated.mean`

Control:

``` r
control.inds<-metadata$dex=="control"
```

``` r
control.counts <- counts[,control.inds]
dim(control.counts)
```

    [1] 38694     4

> Q3. How would you make the code more robust? Is there a function that
> could help?

``` r
control.mean<-rowMeans(control.counts)
```

I would use rowMeans() instead of dividing by 4 because it automatically
calculates the average across the samples. This makes the code more
flexible if the number of samples changes.

> Q4. Calculate the mean per gene across treated samples.

Treated:

``` r
treated.inds<-metadata$dex=="treated"
```

``` r
treated.mean<-rowMeans(counts[metadata$dex=="treated"])
```

I calculated the mean expression for each gene across the 4
dexamethasone-treated samples using rowMeans().

For easy book-keeping let’s store these two mean values together in one
data.frame called `meancounts`

``` r
meancounts<- data.frame(control.mean, treated.mean)
```

> Q5. Make a plot with base R or ggplot2 of treated vs control mean
> values?

``` r
plot(meancounts)
```

![](Class012_files/figure-commonmark/unnamed-chunk-14-1.png)

The scatter plot compares the average gene expression between control
and treated samples. Most genes are clustered near the origin, while
some show differences in expression between the two conditions.

> Q5(b). What geom\_?() function would you use?

I would use `geom_point()` because it creates a scatter plot showing the
relationship between control and treated gene expression.

``` r
library(ggplot2)

ggplot(meancounts) + 
  aes(control.mean, treated.mean)+ 
  geom_point(alpha=0.2)
```

![](Class012_files/figure-commonmark/unnamed-chunk-15-1.png)

> Q6. What argument allows both axes to be plotted on a log scale?

``` r
plot(meancounts$control.mean,
     meancounts$treated.mean,
     log = "xy")
```

    Warning in xy.coords(x, y, xlabel, ylabel, log): 15032 x values <= 0 omitted
    from logarithmic plot

    Warning in xy.coords(x, y, xlabel, ylabel, log): 15281 y values <= 0 omitted
    from logarithmic plot

![](Class012_files/figure-commonmark/unnamed-chunk-16-1.png)

The argument is log=“xy”, which transforms both axes to a logarithmic
scale. This makes it easier to see genes with lower expression values
that were clustered together in the original plot.

> Q. Re-draw or re-plot these on a log-log axis scale.

``` r
ggplot(meancounts) + 
  aes(control.mean, treated.mean)+ 
  geom_point(alpha=0.2) +
  scale_x_log10() + 
  scale_y_log10()
```

    Warning in scale_x_log10(): log-10 transformation introduced infinite values.

    Warning in scale_y_log10(): log-10 transformation introduced infinite values.

![](Class012_files/figure-commonmark/unnamed-chunk-17-1.png)

We can compare the mean values of treated and control in terms of “log
fold change values”. Typically we use log2 units of “treated/control”:

``` r
# No Change = 0
log2(20/20)
```

    [1] 0

``` r
# Up x2 = 1
log2(40/20)
```

    [1] 1

``` r
# Down x2 = -1
log2(20/40)
```

    [1] -1

Let’s add our Log2 Fold Change `log2fc` values to our `meancounts` data
frame.

``` r
meancounts$log2f<-log2(meancounts$treated.mean / meancounts$control.mean)
```

``` r
head(meancounts)
```

                    control.mean treated.mean       log2f
    ENSG00000000003       900.75       658.00 -0.45303916
    ENSG00000000005         0.00         0.00         NaN
    ENSG00000000419       520.50       546.00  0.06900279
    ENSG00000000457       339.75       316.50 -0.10226805
    ENSG00000000460        97.25        78.75 -0.30441833
    ENSG00000000938         0.75         0.00        -Inf

A common threshold for calling a gene “up regulated” is a log2fc value
of +2. For “down regulated” it is -2.

First filter out zero count genes- as we can’t say anything about them
if we don’t have any count data for them.

``` r
zero.vals <- which(meancounts[,1:2]==0, arr.ind=TRUE)

to.rm <- unique(zero.vals[,1])
mycounts <- meancounts[-to.rm,]
head(mycounts)
```

                    control.mean treated.mean       log2f
    ENSG00000000003       900.75       658.00 -0.45303916
    ENSG00000000419       520.50       546.00  0.06900279
    ENSG00000000457       339.75       316.50 -0.10226805
    ENSG00000000460        97.25        78.75 -0.30441833
    ENSG00000000971      5219.00      6687.50  0.35769358
    ENSG00000001036      2327.00      1785.75 -0.38194109

> Q7. What is the purpose of arr.ind=TRUE, and why use unique()?

``` r
zero.vals <- which(meancounts[,1:2] == 0, arr.ind = TRUE)
to.rm <- unique(zero.vals[,1])
mycounts <- meancounts[-to.rm,]
```

The arr.ind=TRUE argument gives the row and column positions where zero
values occur. We take the first column to identify the genes with zero
counts, and unique() prevents the same gene from being counted more than
once.

> Q8. How many genes are “up regulated” at +2 or above?

``` r
sum(mycounts$log2f >= 2)
```

    [1] 314

> Q9. How many genes are downregulated at a log2 fold change of -2 or
> below?

``` r
sum(mycounts$log2f <= -2)
```

    [1] 485

> Q10. Do you trust these results? Why or why not?

I wouldn’t fully trust these results because we’re comparing raw counts
without accounting for differences in sequencing depth or statistical
significance. DESeq2 provides a more reliable way to identify genes that
are actually differentially expressed.

## DESeq Analysis

Let’s do this properly and put a P-value on these differences to keep
our inner stats nerd happy!

``` r
library(DESeq2)
```

To use DESeq2 we need to have our input data (our `counts` and
`metadata`) stored together in a specific format that DESeq uses.

``` r
# Set up for DESeq
dds<- DESeqDataSetFromMatrix(countData= counts,
                             colData = metadata,
                             design= ~dex)
```

    converting counts to integer mode

    Warning in DESeqDataSet(se, design = design, ignoreRank): some variables in
    design formula are characters, converting to factors

Now we can run the main analysis with the `DESeq()` function:

``` r
dds<- DESeq(dds)
```

    estimating size factors

    estimating dispersions

    gene-wise dispersion estimates

    mean-dispersion relationship

    final dispersion estimates

    fitting model and testing

We can get our main rsults table from this `dds` object with the
`results()` function:

``` r
res<- results(dds)
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 6 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195      -0.350703  0.168242 -2.084514 0.0371134
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160       0.206107  0.101042  2.039828 0.0413675
    ENSG00000000457 322.664844       0.024527  0.145134  0.168996 0.8658000
    ENSG00000000460  87.682625      -0.147143  0.256995 -0.572550 0.5669497
    ENSG00000000938   0.319167      -1.732289  3.493601 -0.495846 0.6200029
                         padj
                    <numeric>
    ENSG00000000003  0.163017
    ENSG00000000005        NA
    ENSG00000000419  0.175937
    ENSG00000000457  0.961682
    ENSG00000000460  0.815805
    ENSG00000000938        NA

``` r
2000 * 0.05 
```

    [1] 100

``` r
38600 * 0.05
```

    [1] 1930

## Summary Figure

A common plot in this typ of work combines log2fc values and adjusted
P-values together into one figure to highlight genes to focus on that
both change allot in expression values and that change is significant.
Some folks call this a volcano plot

``` r
ggplot(res) + 
  aes(log2FoldChange, padj) + 
  geom_point()
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](Class012_files/figure-commonmark/unnamed-chunk-32-1.png)

``` r
ggplot(res) + 
  aes(log2FoldChange, -log(padj)) + 
  geom_point() + 
  geom_vline(xintercept=-2, col="hotpink")+ 
  geom_vline(xintercept=+2, col="hotpink")+ 
  geom_hline(yintercept = -log(0.05), col="hotpink")
```

    Warning: Removed 23549 rows containing missing values or values outside the scale range
    (`geom_point()`).

![](Class012_files/figure-commonmark/unnamed-chunk-33-1.png)

## save our results so far

``` r
write.csv(res, file="my_results.csv")
```

Add color to our volcano plot to more clearly higlight the subset of
genes that we will take forward next day to furhter analyze

## Adding Annotation

Our main results are in the main object called `res` . It has only
ENSEMBLE IDs at the moment `rownames(res)`

``` r
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 6 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195      -0.350703  0.168242 -2.084514 0.0371134
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160       0.206107  0.101042  2.039828 0.0413675
    ENSG00000000457 322.664844       0.024527  0.145134  0.168996 0.8658000
    ENSG00000000460  87.682625      -0.147143  0.256995 -0.572550 0.5669497
    ENSG00000000938   0.319167      -1.732289  3.493601 -0.495846 0.6200029
                         padj
                    <numeric>
    ENSG00000000003  0.163017
    ENSG00000000005        NA
    ENSG00000000419  0.175937
    ENSG00000000457  0.961682
    ENSG00000000460  0.815805
    ENSG00000000938        NA

We will use two bioconductor packages to add gene symbols and entrez IDs
to our results. These are **AnnotationDbi** and **org.Hs.eg.db**

To install these we need to use `BiocManager::install()`

``` r
library(AnnotationDbi)
library(org.Hs.eg.db)
```

Let’s first have a peak at different database formats we can “mop”
bewteen:

``` r
columns(org.Hs.eg.db)
```

     [1] "ACCNUM"       "ALIAS"        "ENSEMBL"      "ENSEMBLPROT"  "ENSEMBLTRANS"
     [6] "ENTREZID"     "ENZYME"       "EVIDENCE"     "EVIDENCEALL"  "GENENAME"    
    [11] "GENETYPE"     "GO"           "GOALL"        "IPI"          "MAP"         
    [16] "OMIM"         "ONTOLOGY"     "ONTOLOGYALL"  "PATH"         "PFAM"        
    [21] "PMID"         "PROSITE"      "REFSEQ"       "SYMBOL"       "UCSCKG"      
    [26] "UNIPROT"     

We can use the `mopIds()` function to translate or map our “ENSEMBL”
format rownames to gene “SYMBOL” etc.

``` r
res$symbol <- mapIds(org.Hs.eg.db,
                    keys=rownames(res), # Our Current IDs
                    keytype = "ENSEMBL", # Their Current Format
                    column = "SYMBOL") #The format we want
```

    'select()' returned 1:many mapping between keys and columns

``` r
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 7 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195      -0.350703  0.168242 -2.084514 0.0371134
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160       0.206107  0.101042  2.039828 0.0413675
    ENSG00000000457 322.664844       0.024527  0.145134  0.168996 0.8658000
    ENSG00000000460  87.682625      -0.147143  0.256995 -0.572550 0.5669497
    ENSG00000000938   0.319167      -1.732289  3.493601 -0.495846 0.6200029
                         padj      symbol
                    <numeric> <character>
    ENSG00000000003  0.163017      TSPAN6
    ENSG00000000005        NA        TNMD
    ENSG00000000419  0.175937        DPM1
    ENSG00000000457  0.961682       SCYL3
    ENSG00000000460  0.815805       FIRRM
    ENSG00000000938        NA         FGR

We can also add “GENENAME” and “ENTREZID” , can you add these in the
same way resulting in an a `res$genename` and `res$entrez` columns in
our main `res` results object.

``` r
# Gene symbols
res$symbol <- mapIds(org.Hs.eg.db,
                     keys = rownames(res),
                     keytype = "ENSEMBL",
                     column = "SYMBOL",
                     multiVals = "first")
```

    'select()' returned 1:many mapping between keys and columns

``` r
# Full gene names
res$genename <- mapIds(org.Hs.eg.db,
                       keys = rownames(res),
                       keytype = "ENSEMBL",
                       column = "GENENAME",
                       multiVals = "first")
```

    'select()' returned 1:many mapping between keys and columns

``` r
# Entrez IDs
res$entrez <- mapIds(org.Hs.eg.db,
                     keys = rownames(res),
                     keytype = "ENSEMBL",
                     column = "ENTREZID",
                     multiVals = "first")
```

    'select()' returned 1:many mapping between keys and columns

``` r
head(res)
```

    log2 fold change (MLE): dex treated vs control 
    Wald test p-value: dex treated vs control 
    DataFrame with 6 rows and 9 columns
                      baseMean log2FoldChange     lfcSE      stat    pvalue
                     <numeric>      <numeric> <numeric> <numeric> <numeric>
    ENSG00000000003 747.194195      -0.350703  0.168242 -2.084514 0.0371134
    ENSG00000000005   0.000000             NA        NA        NA        NA
    ENSG00000000419 520.134160       0.206107  0.101042  2.039828 0.0413675
    ENSG00000000457 322.664844       0.024527  0.145134  0.168996 0.8658000
    ENSG00000000460  87.682625      -0.147143  0.256995 -0.572550 0.5669497
    ENSG00000000938   0.319167      -1.732289  3.493601 -0.495846 0.6200029
                         padj      symbol               genename      entrez
                    <numeric> <character>            <character> <character>
    ENSG00000000003  0.163017      TSPAN6          tetraspanin 6        7105
    ENSG00000000005        NA        TNMD            tenomodulin       64102
    ENSG00000000419  0.175937        DPM1 dolichyl-phosphate m..        8813
    ENSG00000000457  0.961682       SCYL3 SCY1 like pseudokina..       57147
    ENSG00000000460  0.815805       FIRRM FIGNL1 interacting r..       55732
    ENSG00000000938        NA         FGR FGR proto-oncogene, ..        2268

## Pathway Analysis

For this Analysis we need 3 more packages that I can install with
\`BiocManager::install(c(“pathview”, “gage”, “gageData”) )

``` r
library(pathview)
```

    ##############################################################################
    Pathview is an open source software package distributed under GNU General
    Public License version 3 (GPLv3). Details of GPLv3 is available at
    http://www.gnu.org/licenses/gpl-3.0.html. Particullary, users are required to
    formally cite the original Pathview paper (not just mention it) in publications
    or products. For details, do citation("pathview") within R.

    The pathview downloads and uses KEGG data. Non-academic uses may require a KEGG
    license agreement (details at http://www.kegg.jp/kegg/legal.html).
    ##############################################################################

``` r
library(gage)
```

``` r
library(gageData)

# Prepare fold changes with Entrez IDs
foldchanges <- res$log2FoldChange
names(foldchanges) <- res$entrez

# Remove missing values
keep <- !is.na(names(foldchanges)) &
        !is.na(foldchanges)

foldchanges <- foldchanges[keep]

# Load KEGG pathways
data(kegg.sets.hs)

# Run pathway analysis
keggres <- gage(foldchanges,
                gsets = kegg.sets.hs)

# View the results
attributes(keggres)
```

    $names
    [1] "greater" "less"    "stats"  

``` r
head(keggres$less, 3)
```

                                         p.geomean stat.mean       p.val     q.val
    hsa05332 Graft-versus-host disease 0.004174331 -2.738265 0.004174331 0.6474226
    hsa04940 Type I diabetes mellitus  0.006461511 -2.557495 0.006461511 0.6474226
    hsa05310 Asthma                    0.012270431 -2.347405 0.012270431 0.6474226
                                       set.size        exp1
    hsa05332 Graft-versus-host disease       28 0.004174331
    hsa04940 Type I diabetes mellitus        33 0.006461511
    hsa05310 Asthma                          21 0.012270431

As input gage wants a simple vector of importance (e.g. our log2
fold-change values) that has the correct gene IDs set as the `names()`.

``` r
x <- c(barry=1, kris=5, ana=10)
x
```

    barry  kris   ana 
        1     5    10 

``` r
foldchanges <- res$log2FoldChange
names(foldchanges) <- res$entrez
```

``` r
#Load my gene-sets/pathways
data(kegg.sets.hs)
keggres = gage(foldchanges, gsets=kegg.sets.hs)
```

What is our gage results?

``` r
attributes(keggres)
```

    $names
    [1] "greater" "less"    "stats"  

Look at the top 3 “downregulated” KGG pathways

``` r
head(keggres$less, 3)
```

                                          p.geomean stat.mean        p.val
    hsa05332 Graft-versus-host disease 0.0004250607 -3.473335 0.0004250607
    hsa04940 Type I diabetes mellitus  0.0017820379 -3.002350 0.0017820379
    hsa05310 Asthma                    0.0020046180 -3.009045 0.0020046180
                                            q.val set.size         exp1
    hsa05332 Graft-versus-host disease 0.09053792       40 0.0004250607
    hsa04940 Type I diabetes mellitus  0.14232788       42 0.0017820379
    hsa05310 Asthma                    0.14232788       29 0.0020046180

We can take of these “pathways” via their KEGG hsa ID and our
`foldchanges` vector and see how our genes map to the pathway.

``` r
pathview(gene.data = foldchanges,
         pathway.id = "hsa05310")
```

    'select()' returned 1:1 mapping between keys and columns

    Info: Working in directory /Users/alondramariscal/Desktop/BIMM 143/Class012

    Info: Writing image file hsa05310.pathview.png

``` r
knitr::include_graphics("hsa05310.pathview.png")
```

<img src="hsa05310.pathview.png" style="width:90.0%"
data-fig-align="center" />

![](hsa05310.pathview.png)

``` r
rownames(keggres$less)[2]
```

    [1] "hsa04940 Type I diabetes mellitus"

``` r
pathview(gene.data = foldchanges,
         pathway.id = "hsa04940")
```

    'select()' returned 1:1 mapping between keys and columns

    Info: Working in directory /Users/alondramariscal/Desktop/BIMM 143/Class012

    Info: Writing image file hsa04940.pathview.png

``` r
knitr::include_graphics("hsa04940.pathview.png")
```

<img src="hsa04940.pathview.png" style="width:90.0%" />

\`\`\`
