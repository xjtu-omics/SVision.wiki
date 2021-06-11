Welcome to the SVision wiki!

# General Introduction
SVision is designed for genome structural variants detection from either reads or contigs, especially for complex structural variants detection. In particularly, SVision adopts the targeted multi-object recognition deep neural networks, detecting and characterizing structural variants from sequence similarity images. Meanwhile, SVision uses a graph data structure to depict and compare complex structural variants based on similarity images.

# Scopes of SVision

SVision is designed for detecting from actual sequence, including sequenced reads from different platforms and assembled contigs.

Additional performance comparison of SVision is listed in [Performance evaluation](https://github.com/xjtu-omics/SVision/wiki/Performance-evaluation) page.

# Running SVision

### Detection

Please first download the trained model at https://drive.google.com/drive/folders/1j74IN6kPKEx9hy3aENx3zHYPUnyYWGvj?usp=sharing

```
SVision [parameters] -o <output path> -b <input bam path> -g <reference> -m <model path>
```

SVision produces three files and GFA file for CSVs with ```--report_graph``` activated:

1.```sampleName.graph.vcf```: Detect SVs of a given sample (sampleName) in VCF format

2.```sampleName.graph_exactly_match.txt```: Unique CSV graphs under the exact graph topology match criteria

3.```sampleName.graph_symmetry_match.txt```: Topological symmetric graphs reported by SVision

4.```CSV.gfa```: The graph representation for each CSV event under ./graph directory

### Filtering

Please install required package in your conda environment for this step.
```
conda install -c anaconda pandas
pip install intervaltree
```

#### Usage

```
usage: SVisionFilter.py [-h] [-v VCF] [-g GRAPH] [-r REF] [-o OUTDIR] [-i ID]
                        [--region REGION] [--min_sr MIN_SR]
                        [--max_sv_size MAX_SV_SIZE]

This is used to filter raw SVision calls and collects high-quality CSVs, 
which is consisted of (default settings used to produce results in the publication):
 1. SV length between 50bp and 100Kbp.
 2. SV supported by at least 5 reads.                                    
 3. SV detected in gapped regions.
 4. SV detected in low mapping quality regions, such as centromere specified by --region parameter.
 5. SV of partial graph representation because of read length limitation.
 6. CSV graph indicate insertion associated duplication events, indicating by -i parameter.

optional arguments:
  -h, --help            show this help message and exit

Required parameters:
  -v VCF                Raw SVision callset in VCF format
  -g GRAPH              Exactly matched graphs obtained from SVision output
  -r REF                Path to the reference file in .fa or .fasta format
  -o OUTDIR             Output directory of filtered calls and CSVs
  -i ID                 Comma separated graph id to exclude. (e.g 0,4)

Optional parameters:
  --region REGION       Path to the BED file of exclude regions
  --min_sr MIN_SR       Filtering calls by supporting reads (default: 5)
  --max_sv_size MAX_SV_SIZE
                        Maximum calls size to include (default: 100000)
```

# Calling from reads and diploid contigs

SVision is directly applicable to assembled genomes due to image coded sequence differences. Here we show the demo about running and benchmarking with the most recently published [PAV](https://science.sciencemag.org/content/372/6537/eabf7117) calls made by [PAV caller] (https://github.com/EichlerLab/pav). This demo is from our HG00733 PAV benchmarking.

### Get data

1. Download the [HiFi reads](http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data_collections/HGSVC2/working/20190925_PUR_PacBio_HiFi/)

2. Download the [phased assemblies](http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data_collections/HGSVC2/release/v1.0/assemblies/20200628_HHU_assembly-results_CCS_v12/assemblies/phased/)

3. Download the PAV calls:
We are using the [freeze2 calls](http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data_collections/HGSVC2/working/20200728_Freeze2_PAV_PBSV/pav/hifi/HG00733/bed/) in the performance benchmarking. The PAV [insertion](http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data_collections/HGSVC2/working/20200728_Freeze2_PAV_PBSV/pav/hifi/HG00733/bed/HG00733_hifi_sv_ins.bed.gz) and [deletion](http://ftp.1000genomes.ebi.ac.uk/vol1/ftp/data_collections/HGSVC2/working/20200728_Freeze2_PAV_PBSV/pav/hifi/HG00733/bed/HG00733_hifi_sv_del.bed.gz) calls are used.

### Sequence alignment

Contig alignment with minimap2, key parameters are shown below:

```
-x asm20 -m 10000 -z 10000,50 -r 50000 --end-bonus=100 --secondary=no -a --eqx -Y -O 5,56 -E 4,1 -B 5
```

HiFi reads aligned with pbmm2 ```--preset CCS -L 0.1 -c 0```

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



# Output format
Please refer [output format](https://github.com/xjtu-omics/SVision/wiki/Output-format) page for all results produced by SVision.


