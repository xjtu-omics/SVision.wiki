Welcome to the SVision wiki!

# General Introduction
SVision is designed for genome structural variants detection from either reads or contigs, especially for complex structural variants detection. In particularly, SVision adopts the targeted multi-object recognition deep neural networks, detecting and characterizing structural variants from sequence similarity images. Meanwhile, SVision uses a graph data structure to depict and compare complex structural variants based on similarity images.

# Scopes of SVision

SVision is designed for detecting from actual sequence, including sequenced reads from different platforms and assembled contigs.

Additional performance comparison of SVision is listed in [Performance evaluation](https://github.com/xjtu-omics/SVision/wiki/Performance-evaluation) page.

# Running SVision

#### Usage

Please first download the trained model at https://drive.google.com/drive/folders/1j74IN6kPKEx9hy3aENx3zHYPUnyYWGvj?usp=sharing

```
SVision [parameters] -o <output path> -b <input bam path> -g <reference> -m <model path>
```

#### General parameters

```
-s <int> minimum support read number for a valid call (default=1)

-c <string> Specific region for detection (chr1:xxx-xxx or 1:xxx-xxx)

--min_sv_size <int> minimum SV size to detect (default=50)

--max_sv_size <int> maximum SV size to detect (default=1000000)

--partition_max_distance <int> maximum distance to partition signatures (default=5000)

--cluster_max_distance <float> Clustering maximum distance for a partition (default=0.3)
```


#### Additional modules for detection

```
--hash_table <False> activate hash table based alignment for unmapped sequence.

--report_graph <False> report graph representations of complex structural variants.

--contig <False> activate contig calling mode.
```

# Output formats
see details in the [Output format](https://github.com/xjtu-omics/SVision/wiki/Output-format) page.
