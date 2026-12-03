# class 11
Pooja Banerjee

## 5 The EBI AlphaFold database

``` r
knitr::include_graphics(("/Users/poojaban/Desktop/BIMM 143/class 11/Q5 ss.png"))
```

![](../../class%2011/Q5%20ss.png)

## 6 Generating your own structure predictions

i followed the intructions and used colab to get 5 ranks of my protein

``` r
knitr::include_graphics(("/Users/poojaban/Desktop/BIMM 143/class 11/ss Q6.png"))
```

![](../../class%2011/ss%20Q6.png)

## 7 Interpreting results

Can you identify the most variable regions by eye?

the loops are the most variable

``` r
#file.choose("HIV pic 1.png")
```

``` r
knitr::include_graphics(("/Users/poojaban/Desktop/BIMM 143/class 11/HIV pic 1.png"))
```

![](../../class%2011/HIV%20pic%201.png)

``` r
knitr::include_graphics("/Users/poojaban/Desktop/BIMM 143/class 11/HIV_pic_2.png")
```

![](../../class%2011/HIV_pic_2.png)

## 8 Custom analysis of resulting models

``` r
#install.packages("bio3d", dependencies = TRUE)
```

``` r
results_dir <- "/Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1"
results_dir
```

    [1] "/Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1"

``` r
pdb_files <- list.files(path = results_dir,
                        pattern = "*.pdb",
                        full.names = TRUE)

basename(pdb_files)
```

     [1] "HIVprotease_94b5b_1_relaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb"  
     [2] "HIVprotease_94b5b_1_relaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb"  
     [3] "HIVprotease_94b5b_1_relaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb"  
     [4] "HIVprotease_94b5b_1_relaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb"  
     [5] "HIVprotease_94b5b_1_relaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb"  
     [6] "HIVprotease_94b5b_1_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb"
     [7] "HIVprotease_94b5b_1_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb"
     [8] "HIVprotease_94b5b_1_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb"
     [9] "HIVprotease_94b5b_1_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb"
    [10] "HIVprotease_94b5b_1_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb"

``` r
library(bio3d)

pdbs <- pdbaln(pdb_files, fit = TRUE, exefile = "msa")
```

    Reading PDB files:
    /Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_relaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    /Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_relaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    /Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_relaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb
    /Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_relaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb
    /Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_relaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb
    /Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb
    /Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb
    /Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb
    /Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb
    /Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb
    ..........

    Extracting sequences

    pdb/seq: 1   name: /Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_relaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 2   name: /Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_relaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 3   name: /Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_relaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 4   name: /Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_relaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 5   name: /Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_relaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb 
    pdb/seq: 6   name: /Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_unrelaxed_rank_001_alphafold2_ptm_model_4_seed_000.pdb 
    pdb/seq: 7   name: /Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_unrelaxed_rank_002_alphafold2_ptm_model_5_seed_000.pdb 
    pdb/seq: 8   name: /Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_unrelaxed_rank_003_alphafold2_ptm_model_3_seed_000.pdb 
    pdb/seq: 9   name: /Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_unrelaxed_rank_004_alphafold2_ptm_model_1_seed_000.pdb 
    pdb/seq: 10   name: /Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_unrelaxed_rank_005_alphafold2_ptm_model_2_seed_000.pdb 

``` r
pdbs
```

                                    1        .         .         .         40 
    [Truncated_Name:1]HIVproteas    PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPG
    [Truncated_Name:2]HIVproteas    PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPG
    [Truncated_Name:3]HIVproteas    PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPG
    [Truncated_Name:4]HIVproteas    PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPG
    [Truncated_Name:5]HIVproteas    PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPG
    [Truncated_Name:6]HIVproteas    PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPG
    [Truncated_Name:7]HIVproteas    PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPG
    [Truncated_Name:8]HIVproteas    PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPG
    [Truncated_Name:9]HIVproteas    PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPG
    [Truncated_Name:10]HIVproteas   PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPG
                                    **************************************** 
                                    1        .         .         .         40 

                                   41        .         .         .         80 
    [Truncated_Name:1]HIVproteas    RWKPKMIGGIGGFIKVRQYDQILIEICGHKAIGTVLVGPT
    [Truncated_Name:2]HIVproteas    RWKPKMIGGIGGFIKVRQYDQILIEICGHKAIGTVLVGPT
    [Truncated_Name:3]HIVproteas    RWKPKMIGGIGGFIKVRQYDQILIEICGHKAIGTVLVGPT
    [Truncated_Name:4]HIVproteas    RWKPKMIGGIGGFIKVRQYDQILIEICGHKAIGTVLVGPT
    [Truncated_Name:5]HIVproteas    RWKPKMIGGIGGFIKVRQYDQILIEICGHKAIGTVLVGPT
    [Truncated_Name:6]HIVproteas    RWKPKMIGGIGGFIKVRQYDQILIEICGHKAIGTVLVGPT
    [Truncated_Name:7]HIVproteas    RWKPKMIGGIGGFIKVRQYDQILIEICGHKAIGTVLVGPT
    [Truncated_Name:8]HIVproteas    RWKPKMIGGIGGFIKVRQYDQILIEICGHKAIGTVLVGPT
    [Truncated_Name:9]HIVproteas    RWKPKMIGGIGGFIKVRQYDQILIEICGHKAIGTVLVGPT
    [Truncated_Name:10]HIVproteas   RWKPKMIGGIGGFIKVRQYDQILIEICGHKAIGTVLVGPT
                                    **************************************** 
                                   41        .         .         .         80 

                                   81        .        99 
    [Truncated_Name:1]HIVproteas    PVNIIGRNLLTQIGCTLNF
    [Truncated_Name:2]HIVproteas    PVNIIGRNLLTQIGCTLNF
    [Truncated_Name:3]HIVproteas    PVNIIGRNLLTQIGCTLNF
    [Truncated_Name:4]HIVproteas    PVNIIGRNLLTQIGCTLNF
    [Truncated_Name:5]HIVproteas    PVNIIGRNLLTQIGCTLNF
    [Truncated_Name:6]HIVproteas    PVNIIGRNLLTQIGCTLNF
    [Truncated_Name:7]HIVproteas    PVNIIGRNLLTQIGCTLNF
    [Truncated_Name:8]HIVproteas    PVNIIGRNLLTQIGCTLNF
    [Truncated_Name:9]HIVproteas    PVNIIGRNLLTQIGCTLNF
    [Truncated_Name:10]HIVproteas   PVNIIGRNLLTQIGCTLNF
                                    ******************* 
                                   81        .        99 

    Call:
      pdbaln(files = pdb_files, fit = TRUE, exefile = "msa")

    Class:
      pdbs, fasta

    Alignment dimensions:
      10 sequence rows; 99 position columns (99 non-gap, 0 gap) 

    + attr: xyz, resno, b, chain, id, ali, resid, sse, call

``` r
rd <- rmsd(pdbs, fit = T)[1:5, 1:5]
```

    Warning in rmsd(pdbs, fit = T): No indices provided, using the 99 non NA positions

``` r
range(rd)
```

    [1] 0.000 1.234

``` r
dim(rd)
```

    [1] 5 5

``` r
library(pheatmap)

colnames(rd) <- paste0("m",1:5)
rownames(rd) <- paste0("m",1:5)
pheatmap(rd)
```

![](class11_files/figure-commonmark/unnamed-chunk-12-1.png)

``` r
pdb <- read.pdb("1hsg")
```

      Note: Accessing on-line PDB file

optional 2ndary structure

``` r
plotb3(pdbs$b[1,], typ="l", lwd=2, sse=pdb)
```

    Warning in plotb3(pdbs$b[1, ], typ = "l", lwd = 2, sse = pdb): Length of input
    'sse' does not equal the length of input 'x'; Ignoring 'sse'

``` r
points(pdbs$b[2,], typ="l", col="red")
points(pdbs$b[3,], typ="l", col="blue")
points(pdbs$b[4,], typ="l", col="darkgreen")
points(pdbs$b[5,], typ="l", col="orange")
abline(v=100, col="gray")
```

![](class11_files/figure-commonmark/unnamed-chunk-14-1.png)

``` r
core <- core.find(pdbs)
```

     core size 98 of 99  vol = 2.322 
     core size 97 of 99  vol = 2.016 
     core size 96 of 99  vol = 1.722 
     core size 95 of 99  vol = 1.404 
     core size 94 of 99  vol = 1.196 
     core size 93 of 99  vol = 0.976 
     core size 92 of 99  vol = 0.742 
     core size 91 of 99  vol = 0.535 
     core size 90 of 99  vol = 0.336 
     FINISHED: Min vol ( 0.5 ) reached

``` r
core.inds <- print(core, vol = 0.5)
```

    # 91 positions (cumulative volume <= 0.5 Angstrom^3) 
      start end length
    1     3   3      1
    2     7  96     90

``` r
xyz <- pdbfit(pdbs,core.inds,outpath = "corefit_structures")
xyz
```

       Total Frames#: 10
       Total XYZs#:   297,  (Atoms#:  99)

        [1]  -13.644  -9.419  -1.155  <...>  -9.519  -19.129  -12.167  [2970] 

    + attr: Matrix DIM = 10 x 297

``` r
knitr::include_graphics(("/Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease1-5.png"))
```

![](../../class%2011/HIVprotease1-5.png)

``` r
rf <- rmsf(xyz)

plotb3(rf, sse = pdb)
```

    Warning in plotb3(rf, sse = pdb): Length of input 'sse' does not equal the
    length of input 'x'; Ignoring 'sse'

``` r
abline(v=100, col = "gray", ylab = "RMSF")
```

![](class11_files/figure-commonmark/unnamed-chunk-19-1.png)

Predicted alignment error for domains

``` r
library(jsonlite)

pae_files <- list.files(path=results_dir,
                        pattern=".*model.*\\.json",
                        full.names = TRUE)

pae_files
```

    [1] "/Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_scores_rank_001_alphafold2_ptm_model_4_seed_000.json"
    [2] "/Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_scores_rank_002_alphafold2_ptm_model_5_seed_000.json"
    [3] "/Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_scores_rank_003_alphafold2_ptm_model_3_seed_000.json"
    [4] "/Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_scores_rank_004_alphafold2_ptm_model_1_seed_000.json"
    [5] "/Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1_scores_rank_005_alphafold2_ptm_model_2_seed_000.json"

``` r
pae1 <- read_json(pae_files[1],simplifyVector = TRUE)
pae5 <- read_json(pae_files[5],simplifyVector = TRUE)

attributes(pae1)
```

    $names
    [1] "plddt"   "max_pae" "pae"     "ptm"    

``` r
head(pae1$plddt) 
```

    [1] 90.75 93.12 91.19 91.94 92.94 92.94

``` r
pae1$max_pae
```

    [1] 16.07812

``` r
pae5$max_pae
```

    [1] 19.59375

``` r
plot.dmat(pae1$pae, 
          xlab="Residue Position (i)",
          ylab="Residue Position (j)")
```

![](class11_files/figure-commonmark/unnamed-chunk-24-1.png)

``` r
plot.dmat(pae5$pae, 
          xlab="Residue Position (i)",
          ylab="Residue Position (j)",
          grid.col = "black",
          zlim=c(0,30))
```

![](class11_files/figure-commonmark/unnamed-chunk-25-1.png)

``` r
plot.dmat(pae1$pae, 
          xlab="Residue Position (i)",
          ylab="Residue Position (j)",
          grid.col = "black",
          zlim=c(0,30))
```

![](class11_files/figure-commonmark/unnamed-chunk-26-1.png)

resiude conservation from alignment file

``` r
aln_file <- list.files(path=results_dir,
                       pattern=".a3m$",
                        full.names = TRUE)
aln_file
```

    [1] "/Users/poojaban/Desktop/BIMM 143/class 11/HIVprotease_94b5b_1/HIVprotease_94b5b_1.a3m"

``` r
aln <- read.fasta(aln_file[1], to.upper = TRUE)
```

    [1] " ** Duplicated sequence id's: 101 **"

``` r
dim(aln$ali)
```

    [1] 5397  132

``` r
sim <- conserv(aln)
sim
```

      [1]  2.612893e-01  2.233921e-01  2.135337e-01  4.476172e-01  5.641606e-01
      [6]  4.829977e-01  5.110068e-01  6.829731e-01  7.844594e-01  2.096806e-01
     [11]  5.713313e-01  4.186027e-01  4.414996e-01  4.727452e-01  5.736551e-01
     [16]  4.099417e-01  7.203543e-01  6.011525e-01  2.685733e-01  9.989757e-02
     [21]  5.993075e-01  5.156244e-01  7.461010e-01  6.799551e-01  8.254163e-01
     [26]  8.210974e-01  8.285221e-01  8.370147e-01  7.813538e-01  5.065518e-01
     [31]  6.867012e-01  6.422563e-01  3.826306e-01  3.993347e-01  3.400129e-01
     [36]  3.308184e-01  2.310323e-01  5.243286e-01  5.761868e-01  5.295825e-01
     [41]  3.243912e-01  6.083522e-01  3.484323e-01  5.792177e-01  5.139664e-01
     [46]  2.818074e-01  4.708851e-01  4.237248e-01  5.975407e-01  4.862008e-01
     [51]  5.388935e-01  6.310724e-01  3.635120e-01  3.230858e-01  3.757427e-01
     [56]  5.196217e-01  4.006959e-01  4.100068e-01  5.111591e-01  3.760743e-01
     [61]  3.211946e-01  3.528159e-01  2.065414e-01  4.377746e-01  5.032086e-01
     [66]  4.801344e-01  3.684613e-01  5.078564e-01  2.797379e-01  4.767428e-01
     [71]  2.378277e-01  2.544895e-01  3.365157e-01  3.926623e-01  5.103895e-01
     [76]  4.869608e-01  4.303047e-01  5.363540e-01  4.895202e-01  5.788883e-01
     [81]  6.353329e-01  2.134638e-01  5.024920e-01  4.688478e-01  4.782835e-01
     [86]  5.111194e-01  5.317726e-01  4.685736e-01  2.707568e-01  3.962921e-01
     [91]  4.681833e-01  3.887935e-01  2.926075e-01  5.304051e-01  4.212003e-01
     [96]  5.152079e-01  5.626101e-01  5.294416e-01  4.603765e-01 -1.323320e-04
    [101] -4.886305e-05  1.196612e-04  5.809311e-05  6.299659e-05  1.348387e-04
    [106]  2.777262e-05  1.638886e-04  7.491876e-05  3.777186e-07  3.632966e-06
    [111]  8.790541e-07 -1.696300e-06  4.051890e-07 -6.180849e-08 -1.854255e-07
    [116]  8.309808e-07  1.510874e-07  7.554371e-08  6.867610e-09 -6.867610e-09
    [121]  0.000000e+00  0.000000e+00  0.000000e+00  0.000000e+00  0.000000e+00
    [126]  0.000000e+00  0.000000e+00  0.000000e+00  0.000000e+00  0.000000e+00
    [131]  0.000000e+00  0.000000e+00

``` r
plotb3(sim[1:99], sse=trim.pdb(pdb, chain="A"),
       ylab="Conservation Score")
```

![](class11_files/figure-commonmark/unnamed-chunk-31-1.png)

``` r
con <- consensus(aln, cutoff = 0.9)
con$seq
```

      [1] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [19] "-" "-" "-" "-" "-" "-" "D" "T" "G" "A" "-" "-" "-" "-" "-" "-" "-" "-"
     [37] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [55] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [73] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
     [91] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [109] "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-" "-"
    [127] "-" "-" "-" "-" "-" "-"

``` r
m1.pdb <- read.pdb(pdb_files[1])

occ <- vec2resno(sim[1:99], m1.pdb$atom$resno)

write.pdb(m1.pdb, o=occ, file="m1_conserv.pdb")

m1.pdb
```

     Call:  read.pdb(file = pdb_files[1])

       Total Models#: 1
         Total Atoms#: 1564,  XYZs#: 4692  Chains#: 1  (values: A)

         Protein Atoms#: 1564  (residues/Calpha atoms#: 99)
         Nucleic acid Atoms#: 0  (residues/phosphate atoms#: 0)

         Non-protein/nucleic Atoms#: 0  (residues: 0)
         Non-protein/nucleic resid values: [ none ]

       Protein sequence:
          PQITLWQRPLVTIKIGGQLKEALLDTGADDTVLEEMSLPGRWKPKMIGGIGGFIKVRQYD
          QILIEICGHKAIGTVLVGPTPVNIIGRNLLTQIGCTLNF

    + attr: atom, xyz, calpha, call

``` r
length(unique(m1.pdb$atom$resno))
```

    [1] 99

``` r
length(sim)
```

    [1] 132

``` r
table(m1.pdb$atom$chain)
```

       A 
    1564 

``` r
knitr::include_graphics(("/Users/poojaban/Desktop/BIMM 143/class 11/M1_CONSERV.PDB.png"))
```

![](../../class%2011/M1_CONSERV.PDB.png)
