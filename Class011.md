# Class011
Alondra Mariscal

## Reading and Aligning AlphaFold Dimer Models

``` r
library(bio3d)

# Folder containing your AlphaFold results
results_dir <- "HIV_PR_Dimer_23119_2/"

# Find the predicted PDB structures
pdb_files <- list.files(
  path = results_dir,
  pattern = "\\.pdb$",
  full.names = TRUE
)

# Show the filenames
basename(pdb_files)
```

    [1] "HIV_PR_Dimer_23119_2_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb"
    [2] "HIV_PR_Dimer_23119_2_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb"
    [3] "HIV_PR_Dimer_23119_2_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb"
    [4] "HIV_PR_Dimer_23119_2_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb"
    [5] "HIV_PR_Dimer_23119_2_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb"

``` r
# Align all five AlphaFold models
pdbs <- pdbaln(pdb_files, fit = TRUE, exefile = "msa")
```

    Reading PDB files:
    HIV_PR_Dimer_23119_2//HIV_PR_Dimer_23119_2_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb
    HIV_PR_Dimer_23119_2//HIV_PR_Dimer_23119_2_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb
    HIV_PR_Dimer_23119_2//HIV_PR_Dimer_23119_2_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb
    HIV_PR_Dimer_23119_2//HIV_PR_Dimer_23119_2_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb
    HIV_PR_Dimer_23119_2//HIV_PR_Dimer_23119_2_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb
    .....

    Extracting sequences

    pdb/seq: 1   name: HIV_PR_Dimer_23119_2//HIV_PR_Dimer_23119_2_unrelaxed_rank_001_alphafold2_multimer_v3_model_4_seed_000.pdb 
    pdb/seq: 2   name: HIV_PR_Dimer_23119_2//HIV_PR_Dimer_23119_2_unrelaxed_rank_002_alphafold2_multimer_v3_model_1_seed_000.pdb 
    pdb/seq: 3   name: HIV_PR_Dimer_23119_2//HIV_PR_Dimer_23119_2_unrelaxed_rank_003_alphafold2_multimer_v3_model_5_seed_000.pdb 
    pdb/seq: 4   name: HIV_PR_Dimer_23119_2//HIV_PR_Dimer_23119_2_unrelaxed_rank_004_alphafold2_multimer_v3_model_2_seed_000.pdb 
    pdb/seq: 5   name: HIV_PR_Dimer_23119_2//HIV_PR_Dimer_23119_2_unrelaxed_rank_005_alphafold2_multimer_v3_model_3_seed_000.pdb 

``` r
# Display the alignment
pdbs
```

                                   1        .         .         .         .         50 
    [Truncated_Name:1]HIV_PR_Dim   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:2]HIV_PR_Dim   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:3]HIV_PR_Dim   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:4]HIV_PR_Dim   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
    [Truncated_Name:5]HIV_PR_Dim   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGI
                                   ************************************************** 
                                   1        .         .         .         .         50 

                                  51        .         .         .         .         100 
    [Truncated_Name:1]HIV_PR_Dim   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:2]HIV_PR_Dim   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:3]HIV_PR_Dim   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:4]HIV_PR_Dim   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
    [Truncated_Name:5]HIV_PR_Dim   GGFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNFP
                                   ************************************************** 
                                  51        .         .         .         .         100 

                                 101        .         .         .         .         150 
    [Truncated_Name:1]HIV_PR_Dim   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:2]HIV_PR_Dim   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:3]HIV_PR_Dim   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:4]HIV_PR_Dim   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
    [Truncated_Name:5]HIV_PR_Dim   QITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIG
                                   ************************************************** 
                                 101        .         .         .         .         150 

                                 151        .         .         .         .       198 
    [Truncated_Name:1]HIV_PR_Dim   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:2]HIV_PR_Dim   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:3]HIV_PR_Dim   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:4]HIV_PR_Dim   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
    [Truncated_Name:5]HIV_PR_Dim   GFIKVRQYDQILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF
                                   ************************************************ 
                                 151        .         .         .         .       198 

    Call:
      pdbaln(files = pdb_files, fit = TRUE, exefile = "msa")

    Class:
      pdbs, fasta

    Alignment dimensions:
      5 sequence rows; 198 position columns (198 non-gap, 0 gap) 

    + attr: xyz, resno, b, chain, id, ali, resid, sse, call

## AlphaFold-Predicted HIV Protease Dimer

![HIV protease dimer](HIV_dimer.png.)

## RMSD Analysis of AlphaFold Models

``` r
# Calculate RMSD between all five models
rd <- rmsd(pdbs, fit = TRUE)
```

    Warning in rmsd(pdbs, fit = TRUE): No indices provided, using the 198 non NA positions

``` r
# Display the range of RMSD values
range(rd)
```

    [1]  0.000 14.021

### RMSD Heatmap

``` r
library(pheatmap)

# Label the five models
colnames(rd) <- paste0("m", 1:5)
rownames(rd) <- paste0("m", 1:5)

# Generate the heatmap
pheatmap(rd)
```

![](Class011_files/figure-commonmark/unnamed-chunk-4-1.png)

The RMSD heatmap shows that models 1, 2, and 3 are structurally similar,
while models 4 and 5 form a separate group. The higher RMSD values
between these groups suggest that AlphaFold predicted different
arrangements of the HIV protease dimer. The maximum RMSD was 14.021 Å,
indicating substantial structural variation between some models.

## pLDDT Confidence Analysis

``` r
# Read experimental HIV protease structure
pdb <- read.pdb("1hsg")
```

      Note: Accessing on-line PDB file

``` r
# Plot confidence scores for all five models
plotb3(pdbs$b[1,], typ = "l", lwd = 2, sse = pdb)
points(pdbs$b[2,], typ = "l", col = "red")
points(pdbs$b[3,], typ = "l", col = "blue")
points(pdbs$b[4,], typ = "l", col = "darkgreen")
points(pdbs$b[5,], typ = "l", col = "orange")

# Mark boundary between the two chains
abline(v = 100, col = "gray")
```

![](Class011_files/figure-commonmark/unnamed-chunk-5-1.png)

The pLDDT plot shows that most residues have high confidence scores
across the five AlphaFold models. However, some models show lower
confidence near the ends of the protein chains, particularly around the
boundary between the two chains at residue 100. These differences
suggest that AlphaFold is less certain about the structure of certain
regions, even though the models share the same amino acid sequence.

## Identifying the Rigid Core

``` r
# Find the most structurally consistent regions
core <- core.find(pdbs)
```

     core size 197 of 198  vol = 7593.369 
     core size 196 of 198  vol = 7314.448 
     core size 195 of 198  vol = 6533.633 
     core size 194 of 198  vol = 4760.447 
     core size 193 of 198  vol = 3631.686 
     core size 192 of 198  vol = 3258.281 
     core size 191 of 198  vol = 3014.369 
     core size 190 of 198  vol = 2813.453 
     core size 189 of 198  vol = 2653.419 
     core size 188 of 198  vol = 2535.631 
     core size 187 of 198  vol = 2412.215 
     core size 186 of 198  vol = 2304.327 
     core size 185 of 198  vol = 2230.802 
     core size 184 of 198  vol = 2144.267 
     core size 183 of 198  vol = 2086.177 
     core size 182 of 198  vol = 2035.89 
     core size 181 of 198  vol = 1979.27 
     core size 180 of 198  vol = 1928.58 
     core size 179 of 198  vol = 1857.417 
     core size 178 of 198  vol = 1811.572 
     core size 177 of 198  vol = 1752.515 
     core size 176 of 198  vol = 1699.55 
     core size 175 of 198  vol = 1653.75 
     core size 174 of 198  vol = 1614.829 
     core size 173 of 198  vol = 1562.897 
     core size 172 of 198  vol = 1513.863 
     core size 171 of 198  vol = 1465.589 
     core size 170 of 198  vol = 1413.757 
     core size 169 of 198  vol = 1382.419 
     core size 168 of 198  vol = 1342.337 
     core size 167 of 198  vol = 1304.103 
     core size 166 of 198  vol = 1255.677 
     core size 165 of 198  vol = 1220.348 
     core size 164 of 198  vol = 1162.558 
     core size 163 of 198  vol = 1123.058 
     core size 162 of 198  vol = 1084.282 
     core size 161 of 198  vol = 1035.849 
     core size 160 of 198  vol = 999.493 
     core size 159 of 198  vol = 967.711 
     core size 158 of 198  vol = 934.904 
     core size 157 of 198  vol = 901.499 
     core size 156 of 198  vol = 854.167 
     core size 155 of 198  vol = 808.818 
     core size 154 of 198  vol = 780.961 
     core size 153 of 198  vol = 733.993 
     core size 152 of 198  vol = 695.121 
     core size 151 of 198  vol = 652.051 
     core size 150 of 198  vol = 622.597 
     core size 149 of 198  vol = 597.642 
     core size 148 of 198  vol = 568.572 
     core size 147 of 198  vol = 546.727 
     core size 146 of 198  vol = 526.449 
     core size 145 of 198  vol = 503.443 
     core size 144 of 198  vol = 482.6 
     core size 143 of 198  vol = 457.391 
     core size 142 of 198  vol = 437.492 
     core size 141 of 198  vol = 411.221 
     core size 140 of 198  vol = 385.92 
     core size 139 of 198  vol = 360.391 
     core size 138 of 198  vol = 336.879 
     core size 137 of 198  vol = 317.994 
     core size 136 of 198  vol = 302.857 
     core size 135 of 198  vol = 284.193 
     core size 134 of 198  vol = 268.69 
     core size 133 of 198  vol = 253.6 
     core size 132 of 198  vol = 240.585 
     core size 131 of 198  vol = 226.86 
     core size 130 of 198  vol = 211.844 
     core size 129 of 198  vol = 204.258 
     core size 128 of 198  vol = 197.259 
     core size 127 of 198  vol = 188.207 
     core size 126 of 198  vol = 175.609 
     core size 125 of 198  vol = 165.76 
     core size 124 of 198  vol = 154.305 
     core size 123 of 198  vol = 144.476 
     core size 122 of 198  vol = 131.838 
     core size 121 of 198  vol = 122.519 
     core size 120 of 198  vol = 112.851 
     core size 119 of 198  vol = 104.123 
     core size 118 of 198  vol = 97.165 
     core size 117 of 198  vol = 91.186 
     core size 116 of 198  vol = 85.106 
     core size 115 of 198  vol = 78.927 
     core size 114 of 198  vol = 73.096 
     core size 113 of 198  vol = 66.762 
     core size 112 of 198  vol = 62.486 
     core size 111 of 198  vol = 57.305 
     core size 110 of 198  vol = 52.897 
     core size 109 of 198  vol = 49.269 
     core size 108 of 198  vol = 44.762 
     core size 107 of 198  vol = 40.253 
     core size 106 of 198  vol = 36.229 
     core size 105 of 198  vol = 32.168 
     core size 104 of 198  vol = 27.069 
     core size 103 of 198  vol = 23.304 
     core size 102 of 198  vol = 20.916 
     core size 101 of 198  vol = 18.075 
     core size 100 of 198  vol = 16.04 
     core size 99 of 198  vol = 13.607 
     core size 98 of 198  vol = 11.105 
     core size 97 of 198  vol = 9.829 
     core size 96 of 198  vol = 9.024 
     core size 95 of 198  vol = 6.002 
     core size 94 of 198  vol = 5.012 
     core size 93 of 198  vol = 4.078 
     core size 92 of 198  vol = 3.356 
     core size 91 of 198  vol = 2.564 
     core size 90 of 198  vol = 1.778 
     core size 89 of 198  vol = 1.303 
     core size 88 of 198  vol = 1.049 
     core size 87 of 198  vol = 0.82 
     core size 86 of 198  vol = 0.648 
     core size 85 of 198  vol = 0.489 
     FINISHED: Min vol ( 0.5 ) reached

``` r
# Display the core residue positions
core.inds <- print(core, vol = 0.5)
```

    # 86 positions (cumulative volume <= 0.5 Angstrom^3) 
      start end length
    1     8  48     41
    2    50  50      1
    3    52  95     44

The rigid core analysis identified 86 out of 198 positions that are
structurally consistent across the five AlphaFold models. These
positions are located primarily between residues 8–95, suggesting that
this region is more structurally conserved across the predictions. The
remaining positions show greater structural variability.

## Superposition Using the Rigid Core

``` r
# Fit all five models using their rigid core
xyz <- pdbfit(pdbs, core.inds, outpath = "corefit_structures")
```

## RMSF Analysis of AlphaFold Models

``` r
# Calculate structural variation across models
rf <- rmsf(xyz)

# Plot RMSF along the protein sequence
plotb3(rf, sse = pdb)

# Mark the boundary between the two chains
abline(v = 100, col = "gray")
```

![](Class011_files/figure-commonmark/unnamed-chunk-8-1.png)

The RMSF plot shows that the first chain of HIV protease (residues 1–99)
has very little structural variation across the five AlphaFold models.
In contrast, the second chain (residues 100–198) shows much higher RMSF
values, reaching approximately 20–22 Å. This suggests that AlphaFold
predicts the first chain more consistently, while the position of the
second chain relative to the first is more variable.

## Predicted Aligned Error (PAE) Analysis

``` r
library(jsonlite)

# Find the PAE JSON files
pae_files <- list.files(
  path = results_dir,
  pattern = ".*model.*\\.json",
  full.names = TRUE
)

# Check which files were found
basename(pae_files)
```

    [1] "HIV_PR_Dimer_23119_2_scores_rank_001_alphafold2_multimer_v3_model_4_seed_000.json"
    [2] "HIV_PR_Dimer_23119_2_scores_rank_002_alphafold2_multimer_v3_model_1_seed_000.json"
    [3] "HIV_PR_Dimer_23119_2_scores_rank_003_alphafold2_multimer_v3_model_5_seed_000.json"
    [4] "HIV_PR_Dimer_23119_2_scores_rank_004_alphafold2_multimer_v3_model_2_seed_000.json"
    [5] "HIV_PR_Dimer_23119_2_scores_rank_005_alphafold2_multimer_v3_model_3_seed_000.json"

### Comparing PAE Scores Between Models

``` r
# Read the highest-ranked and lowest-ranked models
pae1 <- read_json(pae_files[1], simplifyVector = TRUE)
pae5 <- read_json(pae_files[5], simplifyVector = TRUE)

# Check the available data
names(pae1)
```

    [1] "plddt"   "max_pae" "pae"     "ptm"     "iptm"    "ipsae"   "pdockq" 
    [8] "pdockq2"

``` r
# Display the maximum predicted aligned error
pae1$max_pae
```

    [1] 12.4375

``` r
pae5$max_pae
```

    [1] 30

The maximum predicted aligned error (PAE) for Model 1 was 12.44 Å,
compared to 30.00 Å for Model 5. This suggests that Model 1 has lower
predicted structural uncertainty, while Model 5 has greater uncertainty
in the relative positioning of protein regions. These results are
consistent with the structural differences observed in the RMSD and RMSF
analyses.

### PAE Heatmaps

``` r
# Plot PAE for Model 1
plot.dmat(pae1$pae,
          xlab = "Residue Position (i)",
          ylab = "Residue Position (j)",
          grid.col = "black",
          zlim = c(0, 30))
```

![](Class011_files/figure-commonmark/unnamed-chunk-11-1.png)

``` r
# Plot PAE for Model 5
plot.dmat(pae5$pae,
          xlab = "Residue Position (i)",
          ylab = "Residue Position (j)",
          grid.col = "black",
          zlim = c(0, 30))
```

![](Class011_files/figure-commonmark/unnamed-chunk-11-2.png)

The PAE heatmaps show differences in structural confidence between the
AlphaFold models. Model 1 has a lower maximum PAE of 12.44 Å, while
Model 5 reaches 30 Å. Model 5 contains large regions of high predicted
aligned error, suggesting greater uncertainty in the relative
positioning of residues. Overall, these results indicate that the
highest-ranked model has lower predicted structural uncertainty than the
lowest-ranked model.

## Residue Conservation Analysis

``` r
# Find the AlphaFold alignment file
aln_file <- list.files(
  path = results_dir,
  pattern = "\\.a3m$",
  full.names = TRUE
)

# Display the filename
aln_file
```

    [1] "HIV_PR_Dimer_23119_2//HIV_PR_Dimer_23119_2.a3m"

### Reading the Sequence Alignment

``` r
# Read the AlphaFold alignment
aln <- read.fasta(aln_file[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"
    [2] " ** Duplicated sequence id's: 101 **"

``` r
# Check the number of sequences and positions
dim(aln$ali)
```

    [1] 5397  132

### Conservation Scores

``` r
# Calculate conservation scores
sim <- conserv(aln)

# Plot conservation for the first HIV protease chain
plotb3(sim[1:99],
       sse = trim.pdb(pdb, chain = "A"),
       ylab = "Conservation Score")
```

![](Class011_files/figure-commonmark/unnamed-chunk-14-1.png)

The conservation plot shows that some regions of HIV protease are more
conserved than others. One of the most conserved regions is around
residues 25–30, which includes the important catalytic residue Asp25.
This suggests that the active-site region is important for maintaining
the protein’s function, while other regions can tolerate more sequence
variation.

### Conservation of Active-Site Residues

``` r
# Check conservation scores for active-site residues
active_site <- data.frame(
  Residue = c("D25", "T26", "G27", "A28"),
  Conservation = round(sim[25:28], 3)
)

active_site
```

      Residue Conservation
    1     D25        0.825
    2     T26        0.821
    3     G27        0.829
    4     A28        0.837

The active-site residues D25, T26, G27, and A28 all have relatively high
conservation scores, ranging from 0.821 to 0.837. A28 had the highest
score at 0.837, followed by G27, D25, and T26. These results suggest
that the active-site region is strongly conserved across the aligned HIV
protease sequences, which is consistent with its important role in
protein function.
