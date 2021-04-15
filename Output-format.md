# SVision outputs
SVision uses the standard VCF format to save detected structural variants and an extra rGFA formatted file to save the graph representation of detected complex structural variants.

## VCF formats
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

## CSV graph

#### Format

For each CSV, SVision created its graph representation based on the [rGFA](https://github.com/lh3/gfatools/blob/master/doc/rGFA.md) format (example listed as below). 


```
S	S1	SN:Z:chr11	SO:i:99819338	SR:i:0	LN:i:2990
S	I0	SN:Z:m54329U_190827_173812/140708091/ccs	SO:i:15813	SR:i:0	LN:i:1113
S	I1	SN:Z:m54329U_190827_173812/140708091/ccs	SO:i:16927	SR:i:0	LN:i:466
S	I2	SN:Z:m54329U_190827_173812/140708091/ccs	SO:i:17400	SR:i:0	LN:i:377	DP:S:S1:99820198
S	I3	SN:Z:m54329U_190827_173812/140708091/ccs	SO:i:17778	SR:i:0	LN:i:838
S	I4	SN:Z:m54329U_190827_173812/140708091/ccs	SO:i:18617	SR:i:0	LN:i:61	DP:S:S0:99819276
L	S0	+	I0	+	0M	SR:i:0
L	I0	+	I1	+	0M	SR:i:0
L	I1	+	I2	-	0M	SR:i:0
L	I2	-	I3	+	0M	SR:i:0
L	I3	+	I4	+	0M	SR:i:0
L	I4	+	S1	+	0M	SR:i:0

```

#### CSV graph comparison

In SVision, we introduce a method to compute equivalent CSV graphs, and the example below belongs to same CSV type according to the method.

<img src="https://github.com/xjtu-omics/SVision/blob/master/supports/identical_csv_type.png" alt="identical CSV graph" width="70%" height="70%" align=center/>


