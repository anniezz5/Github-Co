# Class09
Alondra Mariscal

## Background

The [PDB database](https://www.rcsb.org/) is the main repository of
biomolecular structure information. Let’s have a look at the composition
of this database.

Visit PDB and click: Analyze\> PDB Statistics \> Experimental Method \>
Summary

We can “scrape” data from this page witht the **datapasta** page we can
install from CRAN `install.packages("datapasta")`

Then “Addins \> Paste as data.frame”:

               Molecular.Type Xray.▼    EM   NMR Integrative Multiple.methods
    1          Protein (only) 184731 25754 12904         365              232
    2 Protein/Oligosaccharide  10716  4037    34           8               11
    3              Protein/NA   9341  7520   288          27                8
    4     Nucleic acid (only)   3216   347  1599           3               15
    5                   Other    178    27    35           4                0
    6  Oligosaccharide (only)     11     1     6           0                1
    7                   Total 208193 37686 14866         407              267
      Neutron Other  Total
    1      86    32 224104
    2       1     0  14807
    3       0     0  17184
    4       3     1   5184
    5       0     0    244
    6       0     4     23
    7      90    37 261546

> Q1: What percentage of structures in the PDB are solved by X-Ray and
> Electron Microscopy.

``` r
pdb$Total 
```

    [1] 224104  14807  17184   5184    244     23 261546

``` r
pdb$Xray
```

    [1] 184731  10716   9341   3216    178     11 208193

``` r
pdb$EM
```

    [1] 25754  4037  7520   347    27     1 37686

Based on the PDB statistics, 79.60% of structures were determined using
X-ray crystallography, while 14.41% were determined using electron
microscopy. X-ray crystallography is the most commonly used method in
this dataset.

> Q2: What proportion of structures in the PDB are protein?

``` r
names(pdb)
```

    [1] "Molecular.Type"   "Xray.▼"           "EM"               "NMR"             
    [5] "Integrative"      "Multiple.methods" "Neutron"          "Other"           
    [9] "Total"           

``` r
protein_types <- c(
  "Protein (only)",
  "Protein/Oligosaccharide",
  "Protein/NA"
)

protein <- sum(
  pdb$Total[pdb$Molecular.Type %in% protein_types]
)

total <- pdb$Total[pdb$Molecular.Type == "Total"]

protein / total
```

    [1] 0.9791585

``` r
round((protein / total) * 100, 2)
```

    [1] 97.92

Based on the PDB statistics, 85.68% of structures are classified as
protein-only However, when including structures containing proteins
bound to oligosaccharides or nucleic acids, the percentage increases to
97.92%.

``` r
# Q2: What proportion of structures in the PDB are protein?

protein <- pdb$Total[pdb$Molecular.Type == "Protein (only)"]

total <- pdb$Total[pdb$Molecular.Type == "Total"]

protein / total
```

    [1] 0.8568435

> Q3. SKIPPES

## The Mol-Star viewer

This viewer is embedded into many newer bioinformatics databases
including the PDB and UniProt. The viewer is also accessible from its
homepage: https://molstar.org

![The HIV-protease dimer bound to a drug molecule](1HSG.png)

HIV-Protease (or HIV-PR for short) is a critical HIV enzyme required for
virus replication. It is an Aspartal protease, which means it use Asp
amino acid residues to cleave proteins.

![The HIV-protease both Amino Acid Showing + Ligand](1HSGpt2.png)

![Molecular Surface display showing binding site/inhibitor
fit](1HSG_surface.png)

## Bio3D in R

The **bio3d** package is for structural bioinformatics and allows us to
to read structural data and perform bioinformatics analysis all within R
itself

``` r
library(bio3d)

hiv <- read.pdb("1hsg")
```

      Note: Accessing on-line PDB file

``` r
hiv
```

     Call:  read.pdb(file = "1hsg")

       Total Models#: 1
         Total Atoms#: 1686,  XYZs#: 5058  Chains#: 2  (values: A B)

         Protein Atoms#: 1514  (residues/Calpha atoms#: 198)
         Nucleic acid Atoms#: 0  (residues/phosphate atoms#: 0)

         Non-protein/nucleic Atoms#: 172  (residues: 128)
         Non-protein/nucleic resid values: [ HOH (127), MK1 (1) ]

       Protein sequence:
          PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIGGFIKVRQYD
          QILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFPQITLWQRPLVTIKIGGQLKE
          ALLDTGADDTVLEEMSLPGRWKPKMIGGIGGFIKVRQYDQILIEICGHKAIGTVLVGPTP
          VNIIGRNLLTQIGCTLNF

    + attr: atom, xyz, seqres, helix, sheet,
            calpha, remark, call

``` r
head( hiv$atom)
```

      type eleno elety  alt resid chain resno insert      x      y     z o     b
    1 ATOM     1     N <NA>   PRO     A     1   <NA> 29.361 39.686 5.862 1 38.10
    2 ATOM     2    CA <NA>   PRO     A     1   <NA> 30.307 38.663 5.319 1 40.62
    3 ATOM     3     C <NA>   PRO     A     1   <NA> 29.760 38.071 4.022 1 42.64
    4 ATOM     4     O <NA>   PRO     A     1   <NA> 28.600 38.302 3.676 1 43.40
    5 ATOM     5    CB <NA>   PRO     A     1   <NA> 30.508 37.541 6.342 1 37.87
    6 ATOM     6    CG <NA>   PRO     A     1   <NA> 29.296 37.591 7.162 1 38.40
      segid elesy charge
    1  <NA>     N   <NA>
    2  <NA>     C   <NA>
    3  <NA>     C   <NA>
    4  <NA>     O   <NA>
    5  <NA>     C   <NA>
    6  <NA>     C   <NA>

``` r
pdbseq( hiv )
```

      1   2   3   4   5   6   7   8   9  10  11  12  13  14  15  16  17  18  19  20 
    "P" "Q" "I" "T" "L" "W" "Q" "R" "P" "L" "V" "T" "I" "K" "I" "G" "G" "Q" "L" "K" 
     21  22  23  24  25  26  27  28  29  30  31  32  33  34  35  36  37  38  39  40 
    "E" "A" "L" "L" "D" "T" "G" "A" "D" "D" "T" "V" "L" "E" "E" "M" "S" "L" "P" "G" 
     41  42  43  44  45  46  47  48  49  50  51  52  53  54  55  56  57  58  59  60 
    "R" "W" "K" "P" "K" "M" "I" "G" "G" "I" "G" "G" "F" "I" "K" "V" "R" "Q" "Y" "D" 
     61  62  63  64  65  66  67  68  69  70  71  72  73  74  75  76  77  78  79  80 
    "Q" "I" "L" "I" "E" "I" "C" "G" "H" "K" "A" "I" "G" "T" "V" "L" "V" "G" "P" "T" 
     81  82  83  84  85  86  87  88  89  90  91  92  93  94  95  96  97  98  99   1 
    "P" "V" "N" "I" "I" "G" "R" "N" "L" "L" "T" "Q" "I" "G" "C" "T" "L" "N" "F" "P" 
      2   3   4   5   6   7   8   9  10  11  12  13  14  15  16  17  18  19  20  21 
    "Q" "I" "T" "L" "W" "Q" "R" "P" "L" "V" "T" "I" "K" "I" "G" "G" "Q" "L" "K" "E" 
     22  23  24  25  26  27  28  29  30  31  32  33  34  35  36  37  38  39  40  41 
    "A" "L" "L" "D" "T" "G" "A" "D" "D" "T" "V" "L" "E" "E" "M" "S" "L" "P" "G" "R" 
     42  43  44  45  46  47  48  49  50  51  52  53  54  55  56  57  58  59  60  61 
    "W" "K" "P" "K" "M" "I" "G" "G" "I" "G" "G" "F" "I" "K" "V" "R" "Q" "Y" "D" "Q" 
     62  63  64  65  66  67  68  69  70  71  72  73  74  75  76  77  78  79  80  81 
    "I" "L" "I" "E" "I" "C" "G" "H" "K" "A" "I" "G" "T" "V" "L" "V" "G" "P" "T" "P" 
     82  83  84  85  86  87  88  89  90  91  92  93  94  95  96  97  98  99 
    "V" "N" "I" "I" "G" "R" "N" "L" "L" "T" "Q" "I" "G" "C" "T" "L" "N" "F" 

## Quick structure viz in R

``` r
## Quick structure viz in R

library(bio3dview)

asp <- atom.select(hiv, resno = 25)

# view.pdb(hiv)

# view.pdb(hiv,
#          highlight = asp,
#          highlight.style = "spacefill",
#          backgroundColor = "pink")
```

![HIV-1 protease with ASP25 residues highlighted](hiv_asp25.png)\`\`\`

> Q4: Water molecules normally have 3 atoms. Why do we see just one atom
> per water molecule in this structure?

I only see one atom per water molecule because hydrogen atoms are too
small to be detected clearly at this resolution. Therefore, only the
oxygen atom is shown.

> Q5: There is a critical “conserved” water molecule in the binding
> site. Can you identify this water molecule? What residue number does
> this water molecule have

The water molecule I identified near the indinavir ligand is HOH 501
(residue 501). It is located in the binding site of HIV-1 protease and
may help stabilize the ligand through hydrogen bonding.

> Q6. Generate and save a figure clearly showing the two distinct chains
> of HIV-protease along with the ligand. You might also consider showing
> the catalytic residues ASP 25 in each chain and the critical water (we
> recommend “Ball & Stick” for these side-chains). Add this figure to
> your Quarto document.

See image above showing the two distinct chains of HIV-1 protease, the
indinavir ligand, and the highlighted ASP 25 residues. Discussion:
Indinavir and larger substrates can enter the binding site when the
flexible flaps of HIV-1 protease open. Once the molecule enters, the
flaps can close around it, allowing it to bind to the active site.

## Reading PDB Files into R

``` r
# Q7: Number of amino acid residues
sum(hiv$calpha)
```

    [1] 198

``` r
# Q8: Non-protein residues
hiv <- read.pdb("1hsg")
```

      Note: Accessing on-line PDB file

    Warning in get.pdb(file, path = tempdir(), verbose = FALSE):
    /var/folders/hc/hbzmxckn5fs1y0scx036wr040000gn/T//RtmphYO2Re/1hsg.pdb exists.
    Skipping download

``` r
# Display the non-protein residues
unique(hiv$atom$resid[hiv$atom$type == "HETATM"])
```

    [1] "MK1" "HOH"

``` r
# Q9: Number of protein chains
length(unique(hiv$atom$chain[hiv$calpha]))
```

    [1] 2

> Q7: How many amino acid residues are there in this PDB object?\*\*

There are 198 amino acid residues in the HIV-1 protease structure (PDB:
1HSG), based on the output from `sum(hiv$calpha)`.

> Q8: Name one of the two non-protein residues.\*\*

The two non-protein residue types identified are MK1 and HOH. MK1
represents the indinavir inhibitor bound to HIV-1 protease, while HOH
represents water molecules.

> Q9: How many protein chains are in this structure?\*\*

There are 2 protein chains in the HIV-1 protease structure, chains A and
B. Together, they form a homodimer, meaning the protein consists of two
identical chains.

## Predict The dynamics of ADK

``` r
library(bio3d)

adk <- read.pdb("6s36")
```

      Note: Accessing on-line PDB file
       PDB has ALT records, taking A only, rm.alt=TRUE

``` r
m <- nma(adk)
```

     Building Hessian...        Done in 0.012 seconds.
     Diagonalizing Hessian...   Done in 0.262 seconds.

``` r
plot(m)
```

![](Class09_files/figure-commonmark/unnamed-chunk-12-1.png)

Movie!

``` r
# view.nma(m, pdb = adk)
```

## Comparative structure analysis of Adenylate Kinase

> Q10. Which of the packages above is found only on BioConductor and not
> CRAN?

msa

> Q11. Which of the above packages is not found on BioConductor or
> CRAN?:

bio3dview (installed from GitHub).

> Q12. True or False? Functions from the pak package can be used to
> install packages from GitHub and BitBucket?

True.

``` r
library(bio3d)

# Retrieve the adenylate kinase sequence
aa <- get.seq("1ake_A")
```

    Warning in get.seq("1ake_A"): Removing existing file: seqs.fasta

    Fetching... Please wait. Done.

``` r
# Display the sequence
aa
```

                 1        .         .         .         .         .         60 
    pdb|1AKE|A   MRIILLGAPGAGKGTQAQFIMEKYGIPQISTGDMLRAAVKSGSELGKQAKDIMDAGKLVT
                 1        .         .         .         .         .         60 

                61        .         .         .         .         .         120 
    pdb|1AKE|A   DELVIALVKERIAQEDCRNGFLLDGFPRTIPQADAMKEAGINVDYVLEFDVPDELIVDRI
                61        .         .         .         .         .         120 

               121        .         .         .         .         .         180 
    pdb|1AKE|A   VGRRVHAPSGRVYHVKFNPPKVEGKDDVTGEELTTRKDDQEETVRKRLVEYHQMTAPLIG
               121        .         .         .         .         .         180 

               181        .         .         .   214 
    pdb|1AKE|A   YYSKEAEAGNTKYAKVDGTKPVAEVRADLEKILG
               181        .         .         .   214 

    Call:
      read.fasta(file = outfile)

    Class:
      fasta

    Alignment dimensions:
      1 sequence rows; 214 position columns (214 non-gap, 0 gap) 

    + attr: id, ali, call

``` r
# Count amino acids
ncol(aa$ali)
```

    [1] 214

> Q13.

The adenylate kinase sequence from PDB structure 1AKE, chain A, contains
214 amino acids.
