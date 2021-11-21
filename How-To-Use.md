# Contents
* [Installation through bioconda](#installation-through-bioconda)
* [Manual Installation](#manual-installation)
* [Single end run](#single-end-run)
* [Paired end run](#paired-end-run)
* [Typical usage](#typical-usage)
* [Advanced usage](#advanced-usage)

# Installation through bioconda
NOT AVAILABLE ON BIOCONDA YET

Install through bioconda:
```
conda install -c bioconda hocort
```

Then run it using the following command:
```
hocort
```

# Manual Installation
First you should install conda and create a conda environment:
```
conda create --name hocort
```

Activate the conda environment:
```
conda activate hocort
```

At this point you may install all the required conda dependencies. You may execute the setup.sh script to do so. It is located at the root of the HoCoRT directory:
```
wget https://raw.githubusercontent.com/ignasrum/hocort/main/setup.sh && chmod +x setup.sh && ./setup.sh
```

Now install HoCoRT using the following command:
```
pip install "git+https://github.com/ignasrum/hocort.git"
```

After installing all the tools and dependencies you may need to deactivate and reactivate the conda environment for Python to pick up pysam and other dependencies:
```
conda deactivate && conda activate hocort
```

Then run it using the following command:
```
hocort
```

# Single end run
test

# Paired end run
test

# Typical usage
Help message:
```
hocort -h
```
```
usage: hocort [pipeline] [options]

HoCoRT: A Host Contamination Removal Tool

positional arguments:
  pipeline       str: pipeline to run

optional arguments:
  -d, --debug    flag: verbose output
  -v, --version  flag: print version
  -h, --help     flag: print help

Available pipelines:
    BBMap
    BWA_MEM2
    Bowtie2
    Bowtie2Bowtie2
    Bowtie2HISAT2
    HISAT2
    Kraken2
    Kraken2Bowtie2
    Minimap2
    STAR
```

To run a pipeline, specify it as an argument (e.g. Bowtie2):
```
hocort Bowtie2
```

All pipelines have their own help functions and interfaces:
```
hocort Bowtie2 -h
```
```
usage: hocort Bowtie2 [-h] [--threads <int>] [--intermediary <format>] [--mode <mode>] [--host_contam_filter <bool>] -x <idx> -i <fastq_1> [<fastq_2>] -o <fastq_1> [<fastq_2>]

Bowtie2 pipeline

optional arguments:
  -h, --help            show this help message and exit
  -x <idx>, --index <idx>
                        str: path to Bowtie2 index (required)
  -i <fastq_1> [<fastq_2> ...], --input <fastq_1> [<fastq_2> ...]
                        str: path to sequence files, max 2 (required)
  -o <fastq_1> [<fastq_2> ...], --output <fastq_1> [<fastq_2> ...]
                        str: path to output files, max 2 (required)
  -t <int>, --threads <int>
                        int: number of threads (default: max available on machine)
  -r {SAM,BAM}, --intermediary {SAM,BAM}
                        str: intermediary step output format (default: SAM)
  -m {local,end-to-end}, --mode {local,end-to-end}
                        str: operation mode (default: local)
  -f {t,f}, --host_contam_filter {t,f}
                        str: set to true to keep host sequences, false to keep everything besides host sequences
                        (default: f)
```

To run a pipeline you need to provide all the required arguments:
```
hocort Bowtie2 -x bowtie2_index_path -i input1.fastq input2.fastq -o output1.fastq output2.fastq
```

# Advanced usage
Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.