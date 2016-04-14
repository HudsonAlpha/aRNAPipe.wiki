**aRNApipe** has been designed to perform the following tasks in RNA-seq datasets:

* Quality filtering of reads and adaptor trimming using [TrimGalore](http://www.bioinformatics.babraham.ac.uk/projects/trim_galore/) and [cutadapt](https://pypi.python.org/pypi/cutadapt)
* Quality control of the input fastq files using [FastQC](http://www.bioinformatics.babraham.ac.uk/projects/fastqc/)
* RNA-seq transcriptome alignment using [Kallisto](http://pachterlab.github.io/kallisto/)
* RNA-seq genome alignment using [STAR](https://github.com/alexdobin/STAR)
* Quality control of the alignment performed by STAR using [Picard](https://broadinstitute.github.io/picard/picard-metric-definitions.html#RnaSeqMetrics)
* Generation of gene counts using [HTseq](http://www-huber.embl.de/users/anders/HTSeq/doc/count.html)
* Generation of exon counts using [HTseq](http://www-huber.embl.de/users/anders/HTSeq/doc/count.html)
* Identification of gene fusions using [Star-Fusion](https://github.com/STAR-Fusion/STAR-Fusion)
* Variant detection and calling using [Varscan](http://varscan.sourceforge.net/)
* Variant detection and calling using [GATK](https://www.broadinstitute.org/gatk/guide/article?id=3891)

### Input data

Only three inputs are required for running an analysis using aRNApipe:

* A configuration file containing the analysis parameters (*config.txt*)
* A samples file listing sample IDs with corresponding paths to fastq files (*samples.list*)
* A project folder that must contain the *config.txt* and *samples.list* files and where pipeline outputs will be stored

#### The project folder
aRNApipe has been developed as a project-oriented pipeline. Consequently, its objective is to process a set of input libraries given a set of processing parameters. All the input files, generated results and log files are then managed and stored in the associated project folder. The name of the project folder is also used as the project ID and should not contain any special characters (including symbols) or spaces.

#### The *samples.list* file
This file provides information about the libraries to be processed. It has a header line and one line for each library to be processed. Columns are tab-separated. aRNApipe requires, and will only use, columns with the following headers:

* **BARCODE**: Identifier of each library. This identifier must be unique.
* **FASTQ**: This column is required for single-end libraries and must provide the full path to the FASTQ file associated with the library.
* **FASTQ_1** and **FASTQ_2**: These columns are required for paired-end libraries and must provide the full path to the two FASTQ files associated with each library.

aRNApipe uses the header labels to identify if libraries are single- or paired-end. Input data files may be compressed or uncompressed FASTQ files.
The samples file must be called *samples.list* and be placed within the project folder. 

Example *samples.list* file for single-end libraries:

    BARCODE    FASTQ
    SRR278173  /gpfs/[...]/eval_dataset_2_SRP007169/fastq/SRR278173.fastq
    SRR278174  /gpfs/[...]/eval_dataset_2_SRP007169/fastq/SRR278174.fastq
    SRR278175  /gpfs/[...]/eval_dataset_2_SRP007169/fastq/SRR278175.fastq
    SRR278176  /gpfs/[...]/eval_dataset_2_SRP007169/fastq/SRR278176.fastq

Example of samples file corresponding to paired-end libraries:

    BARCODE     FASTQ_1                                   FASTQ_2
    SRR1039510  /gpfs/[...]/GSE52778/fastq/10_1.fastq.gz  /gpfs/[...]/GSE52778/fastq/10_2.fastq.gz
    SRR1039511  /gpfs/[...]/GSE52778/fastq/11_1.fastq.gz  /gpfs/[...]/GSE52778/fastq/11_2.fastq.gz
    SRR1039512  /gpfs/[...]/GSE52778/fastq/12_1.fastq.gz  /gpfs/[...]/GSE52778/fastq/12_2.fastq.gz
    SRR1039513  /gpfs/[...]/GSE52778/fastq/13_1.fastq.gz  /gpfs/[...]/GSE52778/fastq/13_2.fastq.gz
    
In the case of libraries having multiple fastqs users must merge the corresponding files previous to the analysis.

#### The *config.txt* file
The configuration file sets the parameters to be used by the pipeline. The functions managed through this file are:

* Enabling/Disabling modules of the pipeline
* Setting the amount of CPUs/nodes/memory used by each module
* Setting the reference genome build
* Setting global resource manager parameters for associated jobs (ie. wall-time, queue...)
* Setting module-specific options

The configuration file must be called *config.txt* and be placed within the project folder. A standard template of this file is shown below:

    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    %% ANALYSIS
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    trimgalore      20/NA/NA
    fastqc          10/NA/NA
    kallisto        10/NA/NA
    star            12/40/5
    star-fusion     10/NA/NA
    picard          10/NA/NA
    htseq-gene      10/NA/NA
    htseq-exon      10/NA/NA
    varscan         10/NA/NA
    gatk            20/30/NA
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    %% GENOME REFERENCES
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    genome_build    g1k_v37
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    %% HPC CONFIG
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    wt              400:00
    q               normal
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    %% ADDITIONAL PROGRAM OPTIONS
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    kalboot 20      Number of bootstraps for Kallisto analysis
    trimgal_args    --illumina
    star2pass       yes
    star_args       encode
    star_args_own
    starfusion      default
    starfusion_own
    varscan_args    --output-vcf 1 --variants 1
    gatk_args       yes|30
    strandedness    no
    htseq-gene-mode union
    htseq-exon-mode union
    
Note that the parameter ID (e.g. wt) and its corresponding value (e.g. 400:00) are tab-separated.

Configuration file parameters include:
* **ANALYSIS**: These parameters are used for enabling/disabling the pipeline processing modules. Each module is configured using three values following the format a/b/c:

  * *a*: Number of jobs using one CPU (parameter *c* set to NA) or number of CPUs per job (parameter *c* set to a numeric value) that will be used for the corresponding analysis.
  * *b*: Requested memory (Gb) for the corresponding job. This option uses the LSF argument *-R rusage[mem=X]*.
  * *c*: If a value is provided, the corresponding analysis will be distributed in *c* jobs with each job using *a* CPUs on the same node. When this option is enabled, the final number of requested CPUs will be *a* * *c* and will span *c* nodes. This option uses the LSF argument *-R span[hosts=1]*.
  
  Note that *b* and *c* can be set to NA if there are not specific requirements in terms of memory and spanning nodes for the corresponding job.
  
  *Clarification note for a/c parameters*:
  
  When *c* is set to NA, a refers to the number of jobs using 1 CPU that will be used for the analysis. This setting is optimum for analysis steps not supporting multithreading. The processing of N libraries will be distributed on *a* jobs using an even distribution of library sizes across the jobs.
  When the value of *c* is numeric, it refers to the number of jobs that will be used for the analysis. Each job will use *a* CPUs. This setting is optimum for analysis steps supporting multithreading (e.g. alignment).
  
  *Examples*:
  
  * 12/NA/NA: The corresponding module will use 12 CPUs (jobs) with no special memory and node span requirements.
  * 12/NA/2: The corresponding module will use two sets (jobs), each one using 12 CPUs. The CPUs of each set will be located in the same node.
  * 4/30/1: This module will use 4 CPUs spanning a single node (job). The assigned node will have, at least, 30Gb of available RAM.
  
* **GENOME REFERENCES**: The variable genome_build provides the key of the genome build that will be used in the analysis. The available keys are provided by aRNApipe when using genomes mode.

* **HPC CONFIGURATION**:
  * *wt*: Wall-time used for the jobs submitted to the HPC cluster ([hours]:[minutes], i.e. 200:00 for 200 hours).
  * *q*: Queue used for the jobs submitted to the cluster (i.e. normal, priority...).
  
* **ADDITIONAL OPTIONS**:
  * *kalboot*: Number of bootstraps for Kallisto analysis (i.e. 20). This argument is provided to the following Kallisto flag: *-b, --bootstrap-samples=INT: Number of bootstrap samples*.
  * *trimgal_args*: Extra-arguments provided to TrimGalore. Note that the following arguments shouldn’t be modified here since they are directly managed by aRNApipe: *--paired, --gzip, --path_2_cutadapt and --output*.
  * *star2pass*: Performs STAR alignment using the 2-pass mode (*yes/no*). Appends the flag *--twopassMode Basic* to the STAR calls if set to *yes*. This option is suggested to improve RNA-seq quantification and the accuracy of the variant calling step.
  * *star_args*: Alignment options for STAR (*encode*, *default*, *fusion* or *own*). 
    * *default* uses the default STAR options
    * *encode* uses recommended settings for long ENCODE RNA-seq data (https://github.com/alexdobin/STAR/blob/master/doc/STARmanual.pdf), 
    * *fusion* uses the options recommended for gene fusion identification (https://github.com/STAR-Fusion/STAR-Fusion/wiki)
    * *own* uses the options provided by the following configuration variable star_args_own.
  * *star_args_own*: STAR arguments to be used if *star_args=own*.The users can set here its own customized arguments for STAR analysis if the default modes of star_args (‘default’/’encode’/’fusion’) do not match their needs.
  * *starfusion*: Sets the STAR alignment arguments related to fusion analysis (default or own). The default option uses: *--chimSegmentMin 12 --chimJunctionOverhangMin 12*, as recommended by StarFusion. When set to *own* the parameters provided by the following variable *starfusion_own* will be used.
  * *starfusion_own*: STAR arguments related to fusion analysis that will be used if *starfusion=own*.
  * *varscan_args*: Arguments that will be passed to Varscan. The use of at least *--output-vcf 1 --variants 1* is highly recommended.
  * *gatk_args*: Arguments that will be passed to GATK. The first element sets the use of multithreading ('yes' or 'no') and the second, the quality filter threshold to be used in the output filtered VCFs.
  * *strandedness*: Whether the data has been made with a strand-specific protocol or not (yes/reverse/no). This setting only affects HTseq-count and follows its definition.
  * *htseq-gene-mode/htseq-exon-mode*: Overlapping method that will be used to match reads to gene/exon features. Valid values: 'union', 'intersection-strict' and 'intersection-nonempty'.