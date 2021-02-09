# SVision outputs
SVision uses the standard VCF format to save detected structural variants and an extra rGFA formatted file to save the graph representation of detected complex structural variants.

### VCF formats
SVision adopts the standard VCF format with extra info columns. The output VCF header is listed below:

```
## ALT=<ID=SV, Description="Simple SVs">
## ALT=<ID=CSV, Description="Complex or nested SVs">
## FILTER=<ID=Covered,Description="SV spanned by reads">
## FILTER=<ID=Uncovered,Description="SV partially spanned by reads">
## FILTER=<ID=Clustered,Description="SV partially spanned by reads, but can be clustered with other variant">
## INFO=<ID=END,Number=1,Type=Integer,Description="End position of the SV described in this region">
## INFO=<ID=SVLEN,Number=1,Type=Integer,Description="Difference in length between REF and ALT alleles">
## INFO=<ID=BKPS,Number=.,Type=String,Description="Possible SV breakpoints in this region">
## INFO=<ID=SVTYPE,Number=1,Type=String,Description="Possible SV type in this region">
## INFO=<ID=VAF,Number=1,Type=String,Description="SV allele fraction">
## INFO=<ID=GraphID,Number=1,Type=String,Description="The corresponding graph id of CSV representation">
```

Example of a SVision call from HG00733

```

```

### Graph rGFA format
