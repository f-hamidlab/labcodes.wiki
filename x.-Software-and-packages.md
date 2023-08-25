## Installing tools and software

We adopt a centralised tool management system where every user on the workstation will have access to the same 
software version. This section explains how to install different types of packages on the workstation

### Pre-compiled binaries

1. Download the package and decompress it if necessary
2. Check if the package contains standalone binary or contains subscripts
3. If stand-alone, move binary to `/usr/local/bin`. Else, move the entire package to `/usr/local/bin`
4. If an entire package was moved, add the folder to PATH at `/etc/profile`

### Source

1. Download the package and decompress if necessary
2. Follow developer instructions on compiling the package and direct the output to `/usr/local/bin` if possible
3. If a compiled package is not in `/usr/local/bin` yet, follow steps 2-4 above


### Developmental tools (GitHub)

1. Stay away from developmental tools as much as you can
2. If you really need to use it, install it in one of your HOME folders
3. If the tool is universally useful, move it to `/usr/local/bin` but be sure that the scripts and subscripts are executable

### R package

R packages should be installed or updated in the terminal, using sudo mode. Please ask lab admins if you 
need some packages installed on the workstation:


### Python modules

Some software are written in Python and require specific sets of dependencies (suite2p, DeepLabCut etc).
If there is a need to install such modules, we will do so through conda within a new conda environment.
The environment should be named after the software and tools related to that modules should be installed
in that environment. The code below shows an example of installing `suite2p` module on the workstation:

```bash
conda create --name suite2p python=3.8
conda activate suite2p
python -m pip install suite2p[gui]
```

### List of installed software

|Software | Version | Latest Version|
|-----|:-----:|:-----:|
| hisat2|2.2.1|2.2.1 |
| samtools|1.11|1.18 |
| julia|1.6.3|1.9.2 |
| whippet|1.6.1|1.6.1 |
| meme|5.3.3|5.5.3 |
| cellranger-atac|2.0.0|2.1 |
| fastq-dump|2.11.0|3.0.6 |
| bcftools|1.12|1.18 |
| vast-tools|2.5.1|2.5.1 |
| blastn|2.12.0|2.14.0 |
| bowtie2|2.4.5|2.5.1 |
| tophat2|2.1.1|2.1.1 |
| bowtie|1.3.1|2.5.1 |
| salmon|1.9.0|1.10.2 |
| gffcompare|0.12.6|0.12.6 |
| fastqc|0.11.9|0.12.1 |
| minimap2|2.20|2.26 |
| kallisto|0.46.1|0.46.1 |
| cellranger|7.1.0|7.1.0 |
| bwa|0.7.17|0.7.17 |

Execution Date: Thu 27 Jul 16:35:14 BST 2023 by User: karla




