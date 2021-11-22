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

# Output format
Please refer [output format](https://github.com/xjtu-omics/SVision/wiki/Output-format) page for all results produced by SVision.


