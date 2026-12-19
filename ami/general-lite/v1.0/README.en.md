# Introduction to Genome Informatics — General AMI Lite v1.0

ISBN: 9784621313329

## Overview

This Amazon Machine Image (AMI) provides a general-purpose environment for readers of the Japanese textbook *Introduction to Genome Informatics* (ゲノムインフォマティクス入門) to perform genome analyses on Amazon EC2. It comes with the major command-line tools, R packages, databases, and exercise data introduced in the book.

Unlike the dedicated AMIs for Chapter 3 (Natto Bacterial Genome Analysis) and Chapter 7 (RNA-seq Data Analysis), this AMI provides a common analysis environment for use throughout the book. It is intended for self-study as well as university courses and hands-on training workshops.

The Lite edition is designed for beginner and intermediate users to perform basic analyses on relatively small instances. Some software requiring extensive computing resources or large databases is not included.

For detailed exercise instructions and environment setup procedures, refer to the textbook and its online support materials.

- [Online support for the textbook (GitHub Wiki)](https://github.com/shujishigenobu/book-gi26/wiki)

## System Environment

| Item | Details |
|---|---|
| OS | Ubuntu Server 24.04.5 LTS |
| CPU architecture | x86-64 |
| Package management | Miniforge / Conda 26.9.4 |
| EC2 instance type used for testing | `m7i-flex.large` (2 vCPUs, 8 GiB RAM) |
| EBS volume size | 30 GiB |

The environment was built and the basic operation of the major software tools was verified using the configuration above. The standard instance type is `m7i-flex.large`. For larger datasets, consider switching to an instance with more vCPUs or memory, or expanding the EBS volume as needed. Compatibility with other CPU generations has not been tested.

This environment does not include a desktop graphical user interface (GUI). Connect to it from your local computer via SSH. The Remote - SSH extension for Visual Studio Code (VS Code) is recommended.

## Directory Structure

The main files and directories are organized as follows.

```text
/home/ubuntu/
├── README.md
├── miniforge3/
│   └── envs/
│       ├── GI-general/
│       ├── GI-genomescope/
│       ├── GI-hic/
│       ├── GI-repeat/
│       ├── GI-eggnog2/
│       ├── GI-dgenies/
│       ├── GI-muscle5/
│       └── GI-R/
├── bakta-db/
│   └── db-light/
├── busco_downloads/
│   └── lineages/
│       ├── bacteria_odb12.2/
│       └── bacillus_odb12.2/
├── dfam-db/
│   └── Dfam_4.0/
└── book-gi26/
    ├── Ch01/
    │   └── data/
    ├── Ch03/
    │   ├── data/
    │   └── output/
    ├── Ch07/
    │   ├── data/
    │   └── scripts/
    └── environments/
```

Exercise data are organized by chapter under `~/book-gi26/`. We recommend creating a separate working directory for your analyses rather than modifying the original files directly.

## Using the Conda Environments

The software is organized into eight Conda environments according to its purpose and dependencies. Use `GI-general` for general genome analysis and switch to other environments as needed.

| Conda environment | Main purpose |
|---|---|
| `GI-general` | General genome analysis (standard environment) |
| `GI-genomescope` | k-mer analysis and genome profiling |
| `GI-hic` | Hi-C read processing and scaffolding |
| `GI-repeat` | Repeat sequence analysis |
| `GI-eggnog2` | Functional annotation with eggNOG-mapper v2 |
| `GI-dgenies` | Genome comparison and dot plots |
| `GI-muscle5` | Multiple sequence alignment with MUSCLE v5 |
| `GI-R` | Statistical analysis, transcriptome analysis, and visualization |

To list the installed environments, run:

```bash
conda env list
```

Activate the general-purpose environment:

```bash
conda activate GI-general
```

For example, verify that SeqKit is available by running:

```bash
seqkit version
```

To switch to another environment, specify its name. For example, to use R, run:

```bash
conda activate GI-R
R
```

To exit R, run `q()` in the R console. To deactivate the Conda environment, run `conda deactivate` in the shell.

The Conda environment names differ from those in the dedicated Chapter 3 and Chapter 7 AMIs. When following the online support instructions, substitute the corresponding environment names for this AMI. For example, use `GI-general` in place of `Ch03-natto-genome` or `Ch07-ex`, `GI-R` in place of `Ch03-R` or `Ch07-R`, and `GI-dgenies` in place of `Ch03-dgenies`.

## Included Software

### `GI-general`

This is the standard environment for general genome analysis.

#### Sequence and Data File Operations

| Software | Version |
|---|---|
| SRA Toolkit | 3.4.1 |
| SeqKit | 2.14.0 |
| SAMtools | 1.24 |
| HTSlib (bgzip, tabix) | 1.24 |
| BCFtools | 1.24 |
| BEDTools | 2.31.1 |
| GffRead | 0.12.9 |
| GffCompare | 0.12.10 |
| Gfatools | 0.5.5 |
| UCSC wigToBigWig | 2.9 |

#### Genome Assembly, Assessment, and Scaffolding

| Software | Version |
|---|---|
| Jellyfish | 2.3.1 |
| Velvet | 1.2.10 |
| Flye | 2.9.7 |
| hifiasm | 0.25.0 |
| YaHS | 1.2.2 |
| BUSCO | 6.1.0 |

#### Read Mapping, Sequence Search, and Alignment

| Software | Version |
|---|---|
| BWA | 0.7.19 |
| Bowtie2 | 2.5.5 |
| Minimap2 | 2.31 |
| BLAST+ | 2.17.0+ |
| DIAMOND | 2.2.8 |
| MMseqs2 | 20.ae60e |
| HMMER | 3.4 |
| MAFFT | 7.526 |
| MUSCLE | 3.8.1551 |

#### Genome Annotation

| Software | Version |
|---|---|
| Bakta | 1.12.2 |
| Prodigal | 2.6.3 |
| Liftoff | 1.6.3 |
| KofamScan | 1.3.0 |

#### Transcriptome Analysis

| Software | Version |
|---|---|
| HISAT2 | 2.2.3 |
| StringTie | 3.0.3 |
| Salmon | 1.10.3 |

#### Comparative Genomics

| Software | Version |
|---|---|
| OrthoFinder | 2.5.5 |
| MUMmer | 4.0.1 |
| MCScanX | 1.0.0 |

Python 3.12.x, Perl 5.32.x, and Ruby 3.4.13 are also available.

Additional tools installed as dependencies include AUGUSTUS, Infernal, tRNAscan-SE, Miniprot, FAMSA, ClustalW, PRANK, FastTree, IQ-TREE, RAxML, RAxML-NG, BBMap, MCL, AMRFinderPlus, and Entrez Direct. These tools have not been individually tested, and any additional data or configuration required to use them has not been verified.

### `GI-genomescope`

```bash
conda activate GI-genomescope
```

| Software | Version |
|---|---|
| GenomeScope 2 | 2.1.0 |
| Jellyfish | 2.3.1 |
| R | 4.4.3 |

### `GI-hic`

```bash
conda activate GI-hic
```

| Software | Version |
|---|---|
| pairtools | 1.1.3 |
| BWA | 0.7.19 |
| SAMtools / HTSlib | 1.24 |
| YaHS | 1.2.2 |
| Python | 3.12.16 |
| NumPy | 1.26.4 |

Hi-C tools are provided in a separate environment to accommodate the NumPy dependency of pairtools.

### `GI-repeat`

```bash
conda activate GI-repeat
```

| Software | Version |
|---|---|
| RepeatMasker | 4.2.6 |
| RepeatModeler | 2.0.9 |
| RMBlast | 2.17.1+ (as reported by the executable) |
| FamDB | 3.0.0 |
| RECON | 1.10 |
| RepeatScout | 1.0.7 |
| TRF | 4.10.0rc2 |
| LTR_retriever | 3.0.8 |
| MAFFT | 7.526 |
| HMMER | 3.4 |

### `GI-eggnog2`

```bash
conda activate GI-eggnog2
```

| Software | Version |
|---|---|
| eggNOG-mapper | 2.1.15 |
| DIAMOND | 2.0.15 |
| MMseqs2 | 16.747c6 |
| Python | 3.11.9 |

eggNOG-mapper v2 was selected to maintain compatibility with the book. The required databases (including the compatible eggNOG database version 5.0.2) must be obtained and configured separately before analysis.

### `GI-dgenies`

```bash
conda activate GI-dgenies
```

D-GENIES 1.5.0 is available in this environment. When running D-GENIES on AWS, you can access it from your local web browser using VS Code port forwarding or an SSH tunnel. For details, see the [Chapter 3 online support materials](https://github.com/shujishigenobu/book-gi26/wiki/Ch03).

### `GI-muscle5`

```bash
conda activate GI-muscle5
muscle -version
```

MUSCLE 5.3 is available in this environment. Chapter 9 of the book uses MUSCLE v5. Because v3 and v5 differ in their algorithms and command-line options, MUSCLE v5 is provided in a separate environment from MUSCLE v3 in `GI-general`.

### `GI-R`

```bash
conda activate GI-R
R
```

| Software / R package | Version |
|---|---|
| R | 4.4.3 |
| VennDiagram | 1.8.2 |
| edgeR | 4.4.0 |
| clusterProfiler | 4.14.0 |
| GO.db | 3.20.0 |
| AnnotationDbi | 1.68.0 |
| enrichplot | 1.26.1 |
| tximport | 1.34.0 |
| ggplot2 | 4.0.5 |
| ggridges | 0.5.7 |
| Rtsne | 0.17 |
| uwot | 0.2.5 |
| qvalue | 2.38.0 |

### System Utilities

Tools managed by Ubuntu's package manager (apt), including gnuplot-nox (6.0.0) and tree (2.1.1), are also available.

## Databases

### Bakta

Bakta database v6.0 (light) is included at the following location:

`~/bakta-db/db-light/`

The database occupies approximately 4 GiB. Specify `--db ~/bakta-db/db-light/` when running Bakta to use the preinstalled database without downloading it.

### BUSCO

The following lineage datasets are included:

- `bacteria_odb12.2`
- `bacillus_odb12.2`

Location: `~/busco_downloads/lineages/`

The datasets occupy approximately 200 MiB in total. To use the preinstalled datasets, specify `--download_path ~/busco_downloads --offline`. Datasets for other lineages must be obtained separately as needed.

### Dfam

The following Dfam 4.0 files are included (approximately 576 MiB in total):

- `dfam40.0.h5` (root partition)
- `dfam40.curated.consensus.0.h5` (curated consensus)

Location: `~/dfam-db/Dfam_4.0/`

Activating `GI-repeat` sets the environment variable `FAMDB_DATA_DIR` to the path above.

```bash
conda activate GI-repeat
echo "$FAMDB_DATA_DIR"
famdb.py -i "$FAMDB_DATA_DIR" info
```

This AMI does not include all Dfam partitions. Additional database files may be required depending on the organism and analysis method.

### Other Databases

The eggNOG-mapper and KofamScan software tools are included, but their databases are not. Obtain and configure the required databases according to each tool's official documentation. Before downloading a large database, check the available space on your EBS volume.

Search databases for tools such as BLAST+ and DIAMOND must also be prepared separately as needed.

## Exercise Data and Scripts

Exercise data are located under `~/book-gi26/`.

| Directory | Main contents |
|---|---|
| `Ch01/data/` | FASTA files for introductory sequence manipulation and genome analysis |
| `Ch03/data/` | Natto bacterium genome, *Bacillus subtilis* strain 168 genome, proteomes for comparative analysis, and related data |
| `Ch03/output/` | Archives of assembly, BUSCO, Bakta, BLAST, OrthoFinder, and Minimap2 results |
| `Ch07/data/` | *Arabidopsis thaliana* RNA-seq reads, reference transcript sequences, quantification results, and GO annotations |
| `Ch07/scripts/` | GAF-to-GMT conversion script (`gaf2gmt.rb`) |

Intermediate analysis results are also included for Chapters 3 and 7, allowing readers to begin the exercises at different stages of the workflows.

The Chapter 7 data directory contains FASTQ files for six samples (dark conditions D1–D3 and light conditions L1–L3), reference transcript sequences, Salmon quantification results (`salmon_results/*/quant.sf`), an estimated count matrix (`salmon_quant.txt`), and GO annotations (`tair.gaf` and `tair.gaf.gmt`).

### Sources of the Exercise Data

- GitHub repository: <https://github.com/shujishigenobu/book-gi26>
- Included content: files under `chapters/`
- Commit ID: `258c8cd3a133b23b812ec0525c14567b062a7964` (December 13, 2026)
- Chapter 7 RNA-seq input data: `cch7_ex.tar.gz` from [ch07-data-v1.0](https://github.com/shujishigenobu/book-gi26/releases/tag/ch07-data-v1.0)
- Chapter 7 quantification results and GO annotations: obtained from the dedicated Chapter 7 AMI v1.0

Additional data for the practice exercises will be prepared as part of future updates to the online support materials and the AMI.

## Getting Started with the Exercises

For example, to use sequence data from Chapter 3, create a working directory as follows:

```bash
conda activate GI-general
mkdir -p ~/handson-ch03
cd ~/handson-ch03

cp ~/book-gi26/Ch03/data/natto_genome.fasta .
seqkit stats natto_genome.fasta
```

Continue with the analysis instructions in the book and the online support materials. Copy the required inputs from the distribution directories or create symbolic links to them.

R plots can be saved as PDF or PNG files for viewing or downloading with tools such as VS Code. For example, the following commands in the R console create a PDF file in the working directory:

```r
pdf("example.pdf")
plot(1:10)
dev.off()
```

## Environment Definition Files and Reproducibility (Reference)

Conda environment and system package information is provided in `~/book-gi26/environments/`.

| File | Contents |
|---|---|
| `GI-*.yml` | Conda environment installation history (`conda env export --from-history`) |
| `GI-*-linux-64.txt` | Explicit Conda package lists for Linux x86-64, including versions and builds |
| `GI-*-packages.txt` | Lists of installed Conda packages |
| `apt-manual.txt` | List of packages marked as manually installed by apt |
| `apt-packages.tsv` | List of installed system packages and their versions |

These records document the original environment setup and serve as reference materials for examining or rebuilding the software environments. External databases, settings such as environment variables, and CPU instruction-set requirements must be considered separately. Complete reproduction on a different operating system or CPU is not guaranteed.

Some included software versions differ from those used when the book was written. Consequently, numerical results, output filenames, and plots may not exactly match those in the book.

To preserve the exercise environments described in the book, we recommend creating a new Conda environment rather than modifying an existing one when adding or updating software.

## Software Not Included in the Lite Edition

Software such as Trinity, BRAKER3, InterProScan, and dbCAN, which requires substantial disk space or computing resources, is not included in the Lite edition. Some of these tools are being considered for inclusion in a future Full edition. CAP3 and SignalP have also been excluded in consideration of their distribution conditions and related factors.

Refer to the book and its online support materials for information on using these tools.

## AWS Usage Charges

AWS charges depend on factors such as EC2 instance runtime, EBS volume size, and network usage. Stop your instance when you are not working on the exercises to avoid EC2 compute charges during that period. However, charges for EBS and other resources may continue while the instance is stopped.

When you have completed the exercises and no longer need the environment, save any analysis results you wish to retain before terminating the instance. Be aware that data on the root EBS volume may be lost. After termination, check for any remaining resources that are no longer needed.

This environment is designed to be relatively small, with potential use of the AWS Free Tier and free credits in mind. Free usage is not guaranteed. Check your account terms, resource eligibility, and remaining credits in the AWS console.

- [AWS Free Tier](https://aws.amazon.com/free/)
- [Amazon EC2 Instance Lifecycle](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/ec2-instance-lifecycle.html)

## Terms of Use, Licenses, and Citation Information

### Terms of Use

This AMI is provided as part of the textbook's online support materials for non-commercial self-study, education, and academic research. No prior permission from the author is required for these purposes. Feedback and suggestions for improvement are welcome.

Commercial use of this AMI is not permitted. If you wish to use it for commercial purposes or have questions about the terms of use, please contact the author in advance.

Third-party software, databases, and educational data included in this AMI are subject to the licenses set by their respective rights holders. The terms of use of this AMI do not alter or restrict any rights granted under those third-party licenses.

### Disclaimer

This AMI is provided "as is", without warranty of any kind. Use of this AMI is at the user's own risk. To the extent permitted by applicable law, the provider shall not be liable for any damage, loss, or other problems arising from its use.

### Bakta

- Software: [Bakta](https://github.com/oschwengers/bakta) (GPL-3.0)
- Database: Oliver Schwengers, [Bakta database v6.0](https://zenodo.org/records/14916843)
- Database license: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- Included content: light database, with the AMRFinderPlus database obtained during installation.
- Reference: Schwengers et al. (2021), Microbial Genomics. <https://doi.org/10.1099/mgen.0.000685>

### BUSCO

- Datasets: [BUSCO Datasets](https://registry.opendata.aws/busco-data/)
- Dataset license: [CC BY-ND 4.0](https://creativecommons.org/licenses/by-nd/4.0/)
- Included datasets: bacteria_odb12.2, bacillus_odb12.2
- Reference: Manni et al. (2021), Molecular Biology and Evolution. <https://doi.org/10.1093/molbev/msab199>

### Dfam

- Source: Dfam Consortium (<https://dfam.org/>)
- Included content: Dfam 4.0 (May 22, 2026 release), root partition and curated consensus partition 0
- When using Dfam in analyses or publications, refer to the citation information on the [official Dfam website](https://dfam.org/about).

<!-- Pre-release check: Confirm the exact license and redistribution attribution requirements for the included Dfam 4.0 HDF5 files from the release documentation and add them here. Do not rely solely on the API or FamDB software license. -->

### Gene Ontology Annotations

- Source: Gene Ontology Consortium (GOC)
- Included file: `tair.gaf` (GAF 2.2, generated July 24, 2025)
- Original data: The Arabidopsis Information Resource (TAIR, generated July 1, 2025) and PANTHER (see the original file header)
- GOC data use and citation policy: [GO citation policy and license](https://geneontology.org/page/use-and-license) (GOC data are licensed under CC BY 4.0)
- `tair.gaf.gmt` is a derivative of the original GAF file converted to GMT format.
- Reference: Ashburner et al. (2000), Nature Genetics. <https://doi.org/10.1038/75556>. Also refer to the latest update paper specified by the GO Consortium.

<!-- Pre-release check: Verify whether the archived tair.gaf release and its TAIR- and PANTHER-derived content are subject to additional attribution or other terms. Add the relevant archive URL and citations. -->

### Other Software and Educational Data

When using the included software, reference sequences, sequencing data, or other resources, follow the licenses, terms of use, and citation requirements of their respective providers. For further information on the software, consult the official websites and Conda package metadata.

---

*Introduction to Genome Informatics* — General AMI Lite, Version 1.0
