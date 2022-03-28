# Performance evaluation for SVision

## Training with different training sets

To examine the impact of known SVs, we evaluate the performance of SVision on HG002 with two different training sets:
1. Original training SVs
2. SVs outside of HG002 passed SVs. The passed SVs are used because the Truvari evaluates with ```--passonly``` option.

There are [12,745 passed HG002 SVs](https://github.com/jiadong324/SVisionUtils/blob/master/supports/HG002_SVs_Tier1_v0.6.pass.bed), and they are based on hg19 coordinate system. Since our training set is obtained on GRCh38, we lifted over the passed HG002 SVs and obtained 12,683 SVs. We then use bedtools to test the overlaps between our training set and [12,683 HG002 SVs](https://github.com/jiadong324/SVisionUtils/blob/master/supports/HG002_SVs_Tier1_v0.6.pass.hg38.bed).

The performance of using different training sets are shown below:

|  Training set | Precision  | Recall  | F1  |
|---|---|---|---|
|All SVs   | 0.9469  |0.8594   | 0.9011  |
|SVs outside HG002   | 0.9465  |0.8594   | 0.9009  |


## Validating CSVs in NA12878

Besides visual confirmation of CSVs in NA12878, we further applied [dipcall](https://github.com/lh3/dipcall) and [PAV](https://github.com/EichlerLab/pav) to detect SVs from phased assembly. 

The phased assembly is obtained from [HGSVC recent release](http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data_collections/HGSVC2/release/v1.0/assemblies/20200628_HHU_assembly-results_CCS_v12/assemblies/phased/). We then used default parameters to run dipcall and PAV, and their calls were compared to 18 visual confirmed CSVs ([results download link](https://docs.google.com/spreadsheets/d/1Fu6zKxPqnb1tRyvccz6B0lMCPeAuH8aq/edit?usp=sharing&ouid=105618683499923934043&rtpof=true&sd=true)) used in performance evaluation.

## Trio analysis of CSVs in HG00733

Except the validation introduced in the paper, we further added trio analysis to show the Mendelian error of 80 CSVs detected by SVision.

The HiFi data of [HG00732](http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data_collections/HGSVC2/working/20200722_PUR_PacBio_HG00732_HiFi/) and [HG00731](http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data_collections/HGSVC2/working/20190925_PUR_PacBio_HiFi/) could be downloaded from HGSVC ftp site.

### Detecting with SVision

We applied the same parameters as we did for HG00733 to align and call SVs from HG00732 ([VCF download link](https://drive.google.com/file/d/1zW0s4fssKo8LMzLLAz1ZtgIeW47szPzP/view?usp=sharing)) and HG00731 ([VCF download link](https://drive.google.com/file/d/1xuNDQWiexFB0FJl-ID_QTKk-fdsDue3X/view?usp=sharing)). This analysis ([trio detection summary download link](https://docs.google.com/spreadsheets/d/1RcFxOJ6_IhZHr5sN17iVf2TnTvHE5tE0/edit?usp=sharing&ouid=105618683499923934043&rtpof=true&sd=true)) suggests a Mendelian error rate of 1.25% for the trio.

|  HG00731 | HG00732  | HG00733  | Count  |
|---|---|---|---|
|1   | 1  |1   | 40  |
|1   |0   | 1  |  18 |
|0   | 1  | 1  | 21  |
|0   | 0  | 1  | 1  |


## SV caller benchmarking with GIAB pipeline

We followed the procedure used in [CuteSV Supplementary Note](https://static-content.springer.com/esm/art%3A10.1186%2Fs13059-020-02107-y/MediaObjects/13059_2020_2107_MOESM1_ESM.docx) to evaluate the detection of simple SVs from HG002. 

### Alignment

#### pbmm2

```
pbmm2 index reference.fa reference.mmi
pbmm2 align reference.mmi reads.fa HG002.pbmm2.bam --sort --rg '@RG\tID:HG002' --sample HG002
```
#### Downsampling

```
samtools view -Sb -s ratio HG002.pbmm2.bam > HG002.pbmm2.subset.bam
samtools index HG002.pbmm2.subset.bam
```

### Calling

#### CuteSV

```
# For ONT reads
cuteSV HG002.pbmm2.ont.bam HG002.cutesv.ont.vcf ./workdir -l 50 --max_cluster_bias_INS 100 --diff_ratio_merging_INS 0.3 --max_cluster_bias_DEL 100 --diff_ratio_fitering_DEL 0.3

# For HiFi reads
cuteSV HG002.pbmm2.hifi.bam HG002.cutesv.hifi.vcf ./workdir -l 50 --max_cluster_bias_INS 1000 --diff_ratio_merging_INS 0.9 --max_cluster_bias_DEL 1000 --diff_ratio_fitering_DEL 0.5
```

#### Sniffles

```
sniffles -l 50 -m HG002.pbmm2.ont.bam -v ./HG002.sniffles.ont.vcf --genotype
sniffles -l 50 -m HG002.pbmm2.hifi.bam -v ./HG002.sniffles.hifi.vcf --genotype
```

#### pbsv

```
pbsv discover HG002.pbmm2.bam ./sigs.svsig.gz
pbsv call referece.fa ./sigs.svsig.gz HG002.pbsv.vcf
```

#### SVIM

```
svim alignment --min_sv_size 50 ./workdir HG002.pbmm2.bam reference.fa

cat {workdir/final_results.vcf} | awk '{ if($1 ~ /^#/) { print $0 } else { if($5=="<DEL>" || $5=="<INS>") { print $0 }}}' | grep -v 'SUPPORT=1;\|SUPPORT=2;\|SUPPORT=3;\|SUPPORT=4;\|SUPPORT=5;\|SUPPORT=6;\|SUPPORT=7;\|SUPPORT=8;\|SUPPORT=9;' | sed 's/DUP:INT/INS/g' | sed 's/DUP:TANDEM/INS/g' > HG002.svim.vcf

```

### Truvari evaluation

```
bgzip HG002.tools.vcf && tabix HG002.tools.vcf.gz
truvari -f reference.fa -b HG002_SVs_Tier1_v0.6.vcf.gz --includebed HG002_SVs_Tier1_v0.6.bed -o tools_truvari --passonly --giabreport -r 1000 -p 0.00 -c HG002.tools.vcf.gz
```

The performance is shown in the figure below.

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

