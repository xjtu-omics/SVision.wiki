# Performance evaluation for SVision

### CSV detection under different support reads

Support read number are 2, 3, 5 and 8 from left to right figures, respectively.

#### 1. Performance of region match

<img src="https://github.com/xjtu-omics/SVision/blob/master/supports/csv_region_match.png" alt="CSV region match" align=center/>

#### 2. Performance of exact match

<img src="https://github.com/xjtu-omics/SVision/blob/master/supports/csv_exact_match.png" alt="CSV exact match" align=center/>

### SV caller benchmarking with GIAB pipeline

All callers run under default parameters, SVision uses *-s 5* in the comparison.

#### 1. Performance evaluated with HG002 ONT data

<img src="https://github.com/xjtu-omics/SVision/blob/master/supports/HG002_ONT_benchmarks.png" alt="HG002 ONT" width="80%" height="80%" align=center/>

#### 2. Performance evaluated with HG002 HiFi data


### SV caller benchmarking with PAV calls

#### 1. Performance evaluated at different size scale

<img src="https://github.com/xjtu-omics/SVision/blob/master/supports/performance_on_pavs_diff_size.png" alt="PAV different size" width="80%" height="80%" align=center/>

#### 2. Performance evaluated at different support read

<img src="https://github.com/xjtu-omics/SVision/blob/master/supports/performance_on_pavs_diff_sr.png" alt="PAV different sr" width="80%" height="80%" align=center/>

#### 3. SV size distribution of HG00733

The left panel is the SV size distribution of SVision, the right one is for PAV calls.

<img src="https://github.com/xjtu-omics/SVision/blob/master/supports/pav_svision_size_1k_10k.png" alt="PAV different sr" width="80%" height="80%" align=center/>

### Manually inspections of CSVs from HG00733

All similarity images for 2,183 CSVs are available at: https://drive.google.com/file/d/1yZL2NnJYiwig3MFGBnXY7b-Dg_HD6giV/view?usp=sharing

