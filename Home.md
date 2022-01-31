Welcome to the SVision wiki!

# General Introduction
SVision is designed for genome structural variants detection from either reads or contigs, especially for complex structural variants detection. In particularly, SVision adopts the targeted multi-object recognition deep neural networks, detecting and characterizing structural variants from sequence similarity images. Meanwhile, SVision uses a graph data structure to depict and compare complex structural variants based on similarity images.

# Scopes of SVision

SVision is designed for detecting from actual sequence, including sequenced reads from different platforms and assembled contigs.

Additional performance comparison of SVision is listed in [Performance evaluation](https://github.com/xjtu-omics/SVision/wiki/Performance-evaluation) page.

# Running SVision

### Detection

Please first download [trained model](https://drive.google.com/drive/folders/1j74IN6kPKEx9hy3aENx3zHYPUnyYWGvj?usp=sharing)

```
SVision [parameters] -o <output path> -b <input bam path> -g <reference> -m <model path> -n <sample name>
```

SVision produces three files and GFA file for CSVs with ```--graph``` and ```--qname``` activated:

1.```sampleName.graph.vcf```: Detect SVs of a given sample (sampleName) in VCF format

2.```sampleName.graph_exactly_match.txt```: Identified isomorphic CSV graphs

3.```sampleName.graph_symmetry_match.txt```: Topological symmetric graphs

4.```CSV.gfa```: The graph representation for each CSV event under ./graph directory

### Filtering

Please visit [SVisionUtil](https://github.com/jiadong324/SVisionUtils) for support scripts and HG00733 whole genome calls used in this study. 

# Output format
Please refer [output format](https://github.com/xjtu-omics/SVision/wiki/Output-format) page for all results produced by SVision.


