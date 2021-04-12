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

Examples of a SVision call from HG00733

```
## SV
chr22   10710931        2       N       <SV>    100     Covered END=10711691;SVLEN=760;SVTYPE=DEL;SUPPORT=38;BKPS=DEL:759-10710929-10711689;GraphID=-1        GT:DR:DV        0/0:134:38
## CSV
chr22   10719803        13_2    N       <CSV>   99      Covered END=10725443;SVLEN=5640;SVTYPE=DEL+DUP;SUPPORT=1;BKPS=DEL:5104-10720572-10725676,DUP:265-10719561-10719826;GraphID=2        GT:DR:DV        0/0:999:1
```

### Graph rGFA format
For each CSV, SVision created its graph representation based on the [rGFA](https://github.com/lh3/gfatools/blob/master/doc/rGFA.md) format.
