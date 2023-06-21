## Installing tools and software

We adopt a centralised tool management system where every user on the workstation will have access to the same 
software version. This section explains how to install different types of packages on the workstation

### Pre-compiled binaries

1. Download package and decompress if necessary
2. Check if package contain standalone binary or contain subscripts
3. If stand-alone, move binary to `/usr/local/bin`. Else, move entire package to `/usr/local/bin`
4. If an entire package was moved, add folder to PATH at `/etc/profile`

### Source

1. Download package and decompress if necessary
2. Follow developer instructions on compiling package and direct the output to `/usr/local/bin` if possible
3. If compiled package is not in `/usr/local/bin` yet, follow steps 2-4 above


### Developmental tools (GitHub)

1. Stay away from developmental tools as much as you can
2. If you really need to use it, install it in one of your HOME folders
3. If the tool is universally useful, move it to `/usr/local/bin` but be sure that the scripts and subscripts are executable

### R package

R packages should be installed or updated in the terminal, using sudo mode. Please ask lab admins if you 
need some packages installed on the workstation:


### Python modules

Some software are written in Python and requires specific set of dependencies (suite2p, DeepLabCut etc).
If there is a need to install such modules, we will do so through conda within a new conda environment.
The environment should be named after the software and tools related to that modules should be installed
in that environment. The code below shows an example of installing `suite2p` module on the workstation:

```bash
conda create --name suite2p python=3.8
conda activate suite2p
python -m pip install suite2p[gui]
```

### List of installed software

| Software      |  Version   | 
| ------------- |:----------:| 
| bbmpa         |            | 
| bcftools      |  v.1.12    |   
| Bowtie        |  v.1.0.0   |   
| Bowtie2       |  v.2.4.5   |
| bwa           | v.0.7.17   |
| cellranger    |  v.7.1.0   |
| FastQC        | v.0.11.9   |
| fastq-dump    |            |
| gatk          | v.4.4.0.0  |
| gffcompare    | v.0.12.6   |
| gffread       | v.0.12.7   |
| hisat2        |  v.2.2.1   |
| igv           |  v.2.9.4   |
| imagej        |            |
| julia         |  v.1.6.3   |
| kallisto      | v.0.46.1   |
| libexec       |            |
| MATLAB        |            |
| meme          |  v.5.3.3   |
| minimap2      |v.2.20-r1061|  
| ncbi-blast    |            |
| nextflow      |            |
| ngsplot       |            |
| picard        |  v.3.0.0   | 
| pycharm       |            |
| quarto        |  v.1.0.28  |
| salmon        |  v.1.9.0   |
| samtools      |   v.1.11   |
| Scaffold      |            |
| snpEff        |   v.5.1    |
| sratoolkit    |            | 
| STAR          |  v.2.7.8a  |  
| stringtie     |  v.2.1.5   |
| tophat2       |  v.2.1.1   | 
| TransDecoder  |            |
| trimmomatic   |  v.0.39    |
| vast-tools    |  v.2.5.1   |
| whippet       |  v.1.6.1   |


