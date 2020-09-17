[![Build Status](https://travis-ci.org/quadram-institute-bioscience/seqfu.svg?branch=master)](https://travis-ci.org/quadram-institute-bioscience/seqfu)
[![Miniconda](https://img.shields.io/conda/vn/bioconda/seqfu)](https://anaconda.org/bioconda/seqfu)
<img alt="seqfu logo" align="right" width="200" height="200" src="https://raw.githubusercontent.com/quadram-institute-bioscience/seqfu/master/pre-release/docs/seqfu-logo-small.png">

# 𝕤𝕖𝕢𝕗𝕦
A collection of Sequence FASTX Utilities, partly shipped with this repository and partly coming from external sources.

They have been originally built around the `FASTX::Reader` Perl module, that:
* Reads FASTQ and FASTA sequences with the same parser
* Parses _both_ name _and_ comments from sequence headers (i.e. `>Seq_name length=1200`)
* Natively support paired-end files
* Supports .gz input files
* Supports reading from standard input

New scripts also adopt `BioX::Seq`.


## Installation
* [Installation](Install)
* [Releases](History)
* [Design guidelines](Design-guidelines)

## Provided Tools
### FASTX tools
* **[fu-cat](fu-cat)**, concatenate FASTX files
* **[fu-grep](fu-grep)**, extract sequences by DNA pattern, by name or comment
* **[fu-len](fu-len)**, filter sequences by size
* **[fu-count](fu-count)**, count sequences
* **[fu-rename](fu-rename)**, rename sequences with a prefix
* **[fu-sort](fu-sort)**, sort sequences by size

### Paired-end tools
* **[pe-cat](pe-cat)**, concatenate paired-end files (error tolerant, can be used to repair broken PE)
* **[pe-len](pe-len)**, filter paired end sets by length
* **[pe-grep](pe-grep)**, filter paired end sets
* **[pe-ren](pe-ren)**, rename FASTQ files using barcodes or Illumina paired ends

### Other FASTX tools
* **[n50](n50)**, calculate N50, number of sequences, minimum, maximum and total length
* **[interleafq](interleafq)**, interleave and deinterleave paired sequences
