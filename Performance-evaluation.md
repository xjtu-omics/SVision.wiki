# Performance evaluation for SVision

## CSV detection under different support reads

Support read number are 2, 3, 5 and 8 from left to right figures, respectively.

### Performance of region match

<img src="https://github.com/xjtu-omics/SVision/blob/master/supports/csv_region_match.png" alt="CSV region match" align=center/>

### Performance of exact match

<img src="https://github.com/xjtu-omics/SVision/blob/master/supports/csv_exact_match.png" alt="CSV exact match" align=center/>

## SV caller benchmarking with GIAB pipeline

We followed the procedure used in [CuteSV](https://github.com/tjiangHIT/sv-benchmark) to evaluate the detection of simple SVs from HG002. The performance is shown in the figure below.

<img src="https://github.com/xjtu-omics/SVision/blob/master/supports/HG002_benchmark.pdf" align=center/>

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

HiFi reads are also aligned with minimap2 ```--preset CCS -L 0.1 -c 0```

### Calling and benchmarking

#### Process PAV calls

1. We only selected autosome PAV calls to benchmark the performance, where all insertions and deletions are included.
2. Besides the entire calls, PAV calls are separated by SV length and saved to different BED files, including 100bp, 200bp, 300bp, 400bp, 500bp, 700bp, 1000bp and 6000bp.

#### Running SVision

1. Contig mode is activated by setting ```--contig```
2. The output from reads and contigs are directly used without any post-processing.

#### Benchmarking

1. SVision read- and contig-calls are separate by SV length.
2. Evaluating SVision calls with 50% reciprocal overlaps.
```
bedtools intersect -c -a pav.bed -b svision.bed -f 0.5 -r 
```

The benchmarking results can be found at [performance evaluation](https://github.com/xjtu-omics/SVision/wiki/Performance-evaluation) page.

### Performance of NA12878


### Performance of HG00733

#### 1. SV size distribution

The left panel is the SV size distribution of SVision, the right one is for PAV calls.

<img src="https://github.com/xjtu-omics/SVision/blob/master/supports/pav_svision_size_1k_10k.png" alt="PAV different sr" width="80%" height="80%" align=center/>

#### 2. Performance evaluated at different size scale

<img src="https://github.com/xjtu-omics/SVision/blob/master/supports/performance_on_pavs_diff_size.png" alt="PAV different size" width="80%" height="80%" align=center/>

#### 3. Performance evaluated at different support read

<img src="https://github.com/xjtu-omics/SVision/blob/master/supports/performance_on_pavs_diff_sr.png" alt="PAV different sr" width="80%" height="80%" align=center/>

