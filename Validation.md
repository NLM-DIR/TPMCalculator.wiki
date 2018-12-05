To validate our software, we calculate the Pearson correlation coefficient between TPM and FPKM 
for normalized expression values using RNA-Seq data of 1,256 samples from 
the TCGA-BRCA project. FPKM values were calculated using RSeQC.

## Validation using UCSC hg19 genome annotation

![Correlation Plot](https://github.com/ncbi/TPMCalculator/raw/master/doc/TPMCalculator_RSeQC.png)

Additionally, the correlation coefficient was also calculated for the raw read counts 
reported by TPMCalculator, HTSeq and featureCounts.

<img src="https://github.com/ncbi/TPMCalculator/raw/master/doc/TPMCalculator_HTSEq.png" alt="Correlation Plot"  width="888" />
<img src="https://github.com/ncbi/TPMCalculator/raw/master/doc/TPMCalculator_featureCounts.png" alt="Correlation Plot"  width="888" />

Scatter plots for the correlation coefficients calculated between HTSeq and featureCounts

<img src="https://github.com/ncbi/TPMCalculator/raw/master/doc/featureCounts_HTSeq.png" alt="Correlation Plot"  width="888" />

Scatter plots for the correlation coefficients calculated between featureCounts and FPKM (RSeQC)

<img src="https://github.com/ncbi/TPMCalculator/raw/master/doc/FPKM_featureCounts.png" alt="Correlation Plot"  width="888" />

Scatter plots for the correlation coefficients calculated between HTSeq and FPKM (RSeQC)

<img src="https://github.com/ncbi/TPMCalculator/raw/master/doc/FPKM_HTSeq.png" alt="Correlation Plot"  width="888" />

### Table S3: Correlation coefficient between TPMCalculator and the three tools for the samples with low correlation at least for one tool. Color scale: green high correlation and white low correlation

<img src="https://github.com/ncbi/TPMCalculator/raw/master/doc/TableS3.png" alt="Correlation Plot"  width="888" />

## Validation using Gencode v25 genome annotation

The correlation coefficient calculated for the raw read counts reported by TPMCalculator, HTSeq and featureCounts.

### Correlation plot for TPMCalculator vs RSeQC
![Correlation Plot](https://github.com/ncbi/TPMCalculator/raw/master/doc/Gencode_v25_TPMCalculator_RSeQC.png)

### Correlation plot for TPMCalculator vs HTSeq
<img src="https://github.com/ncbi/TPMCalculator/raw/master/doc/Gencode_v25_TPMCalculator_HTSEq.png" alt="Correlation Plot"  width="888" />

### Correlation plot for TPMCalculator vs featureCounts
<img src="https://github.com/ncbi/TPMCalculator/raw/master/doc/Gencode_v25_TPMCalculator_featureCounts.png" alt="Correlation Plot"  width="888" />

Scatter plots for the correlation coefficients calculated between HTSeq and featureCounts

<img src="https://github.com/ncbi/TPMCalculator/raw/master/doc/Gencode_v25_featureCounts_HTSeq.png" alt="Correlation Plot"  width="888" />

Scatter plots for the correlation coefficients calculated between featureCounts and FPKM (RSeQC)

<img src="https://github.com/ncbi/TPMCalculator/raw/master/doc/Gencode_v25_FPKM_featureCounts.png" alt="Correlation Plot"  width="888" />

Scatter plots for the correlation coefficients calculated between HTSeq and FPKM (RSeQC)

<img src="https://github.com/ncbi/TPMCalculator/raw/master/doc/Gencode_v25_FPKM_HTSeq.png" alt="Correlation Plot"  width="888" />