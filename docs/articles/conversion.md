# 

``` r

library(rbibutils)
```

    Warning: package 'rbibutils' was built under R version 4.5.3

``` r

rbibutils::bibConvert(
  "references/sleep1.nbib",
  "references/sleep1.bib",
  informat = "nbib",
  outformat = "bibtex"
)
```

    $infile
    [1] "references/sleep1.nbib"

    $outfile
    [1] "references/sleep1.bib"

    $nref_in
    [1] 1

    $nref_out
    [1] 1

``` r

rbibutils::bibConvert(
  "references/sleep2.nbib",
  "references/sleep2.bib",
  informat = "nbib",
  outformat = "bibtex"
)
```

    $infile
    [1] "references/sleep2.nbib"

    $outfile
    [1] "references/sleep2.bib"

    $nref_in
    [1] 1

    $nref_out
    [1] 1

``` r

rbibutils::bibConvert(
  "references/paternal1.nbib",
  "references/paternal1.bib",
  informat = "nbib",
  outformat = "bibtex"
)
```

    $infile
    [1] "references/paternal1.nbib"

    $outfile
    [1] "references/paternal1.bib"

    $nref_in
    [1] 1

    $nref_out
    [1] 1
