# Performance evaluation for SVision

### CSV detection under different support reads

Support read number are 2, 3, 5 and 8 from left to right figures, respectively.

#### 1. Performance of region match

<img src="https://github.com/xjtu-omics/SVision/blob/master/supports/csv_region_match.png" alt="CSV region match" align=center/>

#### 2. Performance of exact match

<img src="https://github.com/xjtu-omics/SVision/blob/master/supports/csv_exact_match.png" alt="CSV exact match" align=center/>

### SV caller benchmarking with GIAB pipeline

We followed the benchmarking workflow provided by [cutesv](https://github.com/tjiangHIT/sv-benchmark). All callers run under default parameters, and used *-s 5* in the comparison. 

### SV caller benchmarking with PAV calls

#### 1. SV size distribution of HG00733

The left panel is the SV size distribution of SVision, the right one is for PAV calls.

<img src="https://github.com/xjtu-omics/SVision/blob/master/supports/pav_svision_size_1k_10k.png" alt="PAV different sr" width="80%" height="80%" align=center/>

#### 2. Performance evaluated at different size scale

<img src="https://github.com/xjtu-omics/SVision/blob/master/supports/performance_on_pavs_diff_size.png" alt="PAV different size" width="80%" height="80%" align=center/>

#### 3. Performance evaluated at different support read

<img src="https://github.com/xjtu-omics/SVision/blob/master/supports/performance_on_pavs_diff_sr.png" alt="PAV different sr" width="80%" height="80%" align=center/>




