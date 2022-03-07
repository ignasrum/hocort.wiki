# Contents
* [Installation through bioconda](#installation-through-bioconda)
* [Manual Installation](#manual-installation)
* [Building indices](#building-indices)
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

Run HoCoRT using the following command:
```
hocort
```

# Manual Installation
First ensure that there is no conda environment called "hocort". <br>
Now download the necessary files:
```
wget https://raw.githubusercontent.com/ignasrum/hocort/main/install.sh && wget https://raw.githubusercontent.com/ignasrum/hocort/main/environment.yml
```

After downloading the files, run the installation bash script to install HoCoRT:
```
chmod +x install.sh && ./install.sh
```

The installation is done. Activate the Conda environment:
```
conda activate hocort
```

Run HoCoRT using the following command:
```
hocort
```

# Building indices
test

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