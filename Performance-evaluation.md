# Performance evaluation for SVision

## SV caller benchmarking with GIAB pipeline

We followed the procedure used in [CuteSV](https://github.com/tjiangHIT/sv-benchmark) to evaluate the detection of simple SVs from HG002. The performance is shown in the figure below.

<div align=left><img width=50% height=50% src="https://github.com/xjtu-omics/SVision/blob/master/supports/performance/HG002_benchmarking.png"/></div>

## Benchmarking with PAV calls

SVision is directly applicable to assembled genomes due to image coded sequence differences. Here we show the demo about running and benchmarking with the most recently published [PAV](https://science.sciencemag.org/content/372/6537/eabf7117) calls made by [PAV caller](https://github.com/EichlerLab/pav). 

### Get data

1. Download the [HiFi reads](http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data_collections/HGSVC2/working/20190925_PUR_PacBio_HiFi/)

2. Download the [phased assemblies](http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data_collections/HGSVC2/release/v1.0/assemblies/20200628_HHU_assembly-results_CCS_v12/assemblies/phased/)

3. Download the PAV calls:
we are using the [freeze2 calls](http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data_collections/HGSVC2/working/20200728_Freeze2_PAV_PBSV/pav/hifi/) published by HGSVC in the performance benchmarking for NA12878 and HG00733. 

### Sequence alignment

Contig alignment with minimap2, key parameters are shown below:

```
-x asm20 -m 10000 -z 10000,50 -r 50000 --end-bonus=100 --secondary=no -a --eqx -Y -O 5,56 -E 4,1 -B 5
```

HiFi reads are also aligned with minimap2.

### Calling and benchmarking

#### Process PAV calls

1. We only selected autosome PAV calls to benchmark the performance, where all insertions and deletions are included.
2. PAV calls are used as haploid benchmark and diploid benchmarks. The haploid benchmark is used to evaluate reads alignment based detection, while diploid benchmarks (i.e., H1 and H2) are used to evaluate contig alignment based detection.
3. For haploid evaluation, PAV calls are separated by SV length and saved to different BED files, including [50,100), [100,300), [300,1000) and [1000,6000).

#### Running SVision

1. Contig mode is activated by setting ```--contig```
2. The output from reads and contigs are directly used without any post-processing.

#### Benchmarking

1. SVision read- and contig-calls are separate by SV length.
2. Evaluating SVision calls with 50% reciprocal overlaps.
```
bedtools intersect -c -a pav.bed -b svision.bed -f 0.5 -r 
```

### Performance evaluated with NA12878

#### Evaluating with PAV calls at different SV range

This evaluates the detection of haploid PAV benchmark.

<div align=left><img src="https://github.com/xjtu-omics/SVision/blob/master/supports/performance/NA12878_pav_evaluation.png"/></div>

### Performance evaluated with HG00733

#### 1. Performance evaluated at different support read

This evaluates the detection of haploid PAV benchmark.

<div align=left><img src="https://github.com/xjtu-omics/SVision/blob/master/supports/performance/performance_on_pavs_diff_sr.png"/></div>


#### 2. Contig vs. read

We also tested SVision scalability to long-read assemblies for SVs of different length. The performance was under our expectation, where longer read input would improve the detection performance. The number on x-axis is the maximum length of SVs considered in the evaluation, 'All' indicates all events detected by SVision is used in evaluation. 

<div align=left><img src="https://github.com/jiadong324/SVisionUtils/blob/master/supports/HG00733_pav_svision_benchmark.png"/></div>

#### 3. Diploid SV detection

For the diploid comparison, support read number is one for SVision, CuteSV, Sniffles and pbsv, while SVIM-ASM is specifically designed for contig SV detection and run with default settings.

<div align=left><img width=50% height=50% src="https://github.com/xjtu-omics/SVision/blob/master/supports/performance/HG00733_pav_diploid_benchmarking.png"/></div>

