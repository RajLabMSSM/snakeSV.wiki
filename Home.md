# Welcome to the _snakeSV_ wiki!

## 1. The pipeline

The _snakeSV_ pipeline includes pre- and post-processing steps to deal with large-scale studies. The input data of the pipeline consists of BAM files for each sample, a reference genome file (.FASTA), and a configuration file in YAML format. Additionally, users can also input custom annotation files in BED format for SV interpretation and VCF files with structural variants to be genotyped in addition to the discovery set.

## 2. Inputs

The minimal requirements for _snakeSV_ to run are described in the following configuration file example (YAML format). 

```
SAMPLE_KEY: "sampleKey.txt"

TOOLS:
  - "manta"
  - "smoove"
  - "delly"

# Reference genome files
REFERENCE_FASTA: "data/ref/human_g1k_v37.fasta.gz"
REF_BUILD: "37"
```

### Description of each parameter:

**SAMPLE_KEY:** A file mapping sample IDs to BAM paths (tab-separated). Column names must be included as described below.

```
participant_id	bam
Sample_1	path_to/Sample_1.bam
Sample_2	path_to/Sample_2.bam
Sample_4	path_to/Sample_3.bam
```

**TOOLS:** A list of tools to run SV discovery. Each tool must be specified as Snakemake rules in a separate file, where the name of the rule matches the name of the file as follows: `"${SNAKEDIR}/rules/tools/<tool_name>.smk"`

**REFERENCE_FASTA:** A reference genome fasta (e.g. *human_g1k_v37.fasta*)

**REF_BUILD:** The reference build (e.g. *37* or *38*)

#### Optional parameters:

**GTF:** A gencode GTF file to annotate SVs consequences (e.g. *gencode.v38lift37.annotation.nochr.gtf.gz*). Based on these genic annotations, the impact of each SVs can be defined as Loss of Function (LOF), Intragenic Exonic Duplication (DUP_LOF), Whole-Gene Copy Gain (COPY_GAIN), and Whole-Gene Inversion (INV_SPAN), as described at the gnomAD-SV consortium.

**ANNOTATION_BED:** List of paths to BED files with custom annotations to be used for annotation of SVs. These BED file requires the following columns (chr, start, end, element_name). SVs overlapping coordinates described in any BED file will be indicated by the element_name appended to the INFO field.

**SV_PANEL:** Path to a VCF file with SVs to be included in the genotyping step in addition to the discovered SVs

**TMP_DIR:** Path to a temporary folder to be used by tools, if not the default `/tmp`

## 3. Installation 

### 3.1 Requirements:

The mandatory requirements are a Linux environment with Python and Git. 
The pipeline uses Conda environments to centralize all the tool management, but it can be easily customizable to include different tools and methods, not necessarily distributed by Anaconda (and derivatives).

This step can be ignored if Anaconda is already installed in the system.

```
# Download Miniconda installer
wget https://repo.continuum.io/miniconda/Miniconda3-latest-Linux-x86_64.sh

# Set permissions to execute
chmod +x Miniconda3-latest-Linux-x86_64.sh 	

# Execute. Make sure to "yes" to add the conda to your PATH
./Miniconda3-latest-Linux-x86_64.sh 		

# Add channels
conda config --add channels defaults
conda config --add channels conda-forge
conda config --add channels bioconda
```

### 3.2 Install snakeSV using Bioconda (recommended):

Install snakeSV using Biconda:
```
conda install -c bioconda snakesv
```

Alternatively, install snakeSV in a separated environment (named "snakesv_env") with the command:
```
conda create -n snakesv_env -c bioconda snakesv
conda activate snakesv_env # Command to activate the environment. To deactivate use "conda deactivate"
```

After installing, to test if everything is working well, you can run the pipeline with an example data set included.
```
# First create a folder to run the test
mkdir snakesv_test
cd snakesv_test

# Run the snakeSV using example data.
snakeSV --test_run
```

### 3.3 Clone snakeSV git repository:

```
# Clone the repo
git clone https://github.com/RajLabMSSM/snakeSV.git

# Go to the folder created
cd snakeSV

# Test run - Make sure you have snakemake installed in your system (conda install snakemake)
snakemake -s workflow/Snakefile --configfile example/tiny/config.yaml --config workdir="example/tiny/files/" OUT_FOLDER="${PWD}/results_snakesv" --cores 1 --use-conda --use-singularity -p
```

## 4. Usage examples

### 4.1 Improving SV Detection with the Assistance of SV Reference Panel:

*snakeSV* can leverage SVs discovered using long-read assemblies to help identify SVs using short-read data. For this example, we will perform SV discovery in the Ashkenazi Jewish trio (HG002-son, HG003-father, and HG004-mother) samples from the Personal Genome Project. In addition, we will use the diploid assembly for the HG002 son, generated from the Human Genome Structural Variation Consortium (HGSVC). For proposes of this example, the analysis will be restricted to chromosomes 22, X, and Y. However, it can be easily expanded to the whole genome.

A supporting script can be used to download and preprocess files required for running this analysis (including reference genomes):

```
# Make sure snakeSV is installed
conda activate snakesv_env
# Clone snakeSV repogit clone https://github.com/RajLabMSSM/snakeSV.git
# Download and process short read data from AJ trio (results will be saved in a folder named "data")
sh example/aj_trio/01_prepare_short_read.sh
sh example/aj_trio/02_download_gtf_annotation.sh
```

Next, run the following script to download the long-read diploid assemblies for HG002 and align them to the chromosomes 22, X, and Y of the human reference genome (GRCh37) using *minimap2*. The script will also discover SVs using *svim-asm* 

```
# Download and process long-read assemblies from trio son HG002
sh example/aj_trio/03_prepare_long_read.sh
```

The resulting VCF file can then be added to the *snakeSV* `config.yaml`, as follows:

```
SV_PANEL:
 - " data/sv_panel/hg002/variants.22XY.vcf.gz"
```

Then, the pipeline can be run as described below. A preconfigured `config.yaml` file is given and can be used to run the analysis. Results will be saved in a folder named “results_study_case_1”.

```
snakeSV --configfile example/aj_trio/study_case_1/config.yaml -pr --cores 1 --use-conda
```

### 4.2 Interpreting Impact of SVs in the Human Brain:

Genetics of brain diseases and traits often have tissue-cell-specific effects. Here we will show how to easily add cell-type-specific enhancer information to improve the interpretation of SVs in a brain disease context. In *snakeSV*, users can input customizable annotations in BED file format. We will use the H3K27ac peaks data to check for overlaps with SVs coordinates. The BED file needs some manipulation, as *svtk* requires the following columns (chr, start, end, element_name). For this example, we will use the same files from example 1, so the following chunk of code can be ignored if already executed.

```
# Make sure snakeSV is installed
conda activate snakesv_env
# Clone snakeSV repogit clone https://github.com/RajLabMSSM/snakeSV.git
# Download and process short read data from AJ trio (results will be saved in a folder named "data")
sh example/aj_trio/01_prepare_short_read.sh
sh example/aj_trio/02_download_gtf_annotation.sh
```

In addition, we will obtain cell-specific ChIP-seq data from Nott et al. (Nature Genetics, 2019). Use the supporting script to download and process data accordingly.

```
sh example/aj_trio/04_download_custom_annotation.sh
```

Next, add the paths to these files into our configuration file:

```
ANNOTATION_BED:
 - "data/annotation/custom/astrocytes_H3K27ac.bed"
 - "data/annotation/custom/microglia_H3K27ac.bed"
 - "data/annotation/custom/neurons_H3K27ac.bed"
 - "data/annotation/custom/oligodendrocytes_H3K27ac.bed"
```

A preconfigured `config.yaml` file is given and can be used to run the analysis. Then, the pipeline can be run as described below. Results will be saved in a folder named “results_study_case_2”.

```
snakeSV --configfile example/aj_trio/study_case_2/config.yaml -pr --cores 1 --use-conda
```

After running the pipeline, the annotated VCF file will include in the INFO field the labels `NONCODING_BREAKPOINT` and `NONCODING_SPAN` if the SV overlaps any of the H3K27ac peaks. 

