

### Core module user guide



#### Running and managing an analysis using aRNApipe

The pipeline analysis is ready to run once the project folder has been created and the *config.txt* and *samples.list* files have been placed within this folder. In this demo, *aRNApipe_demo* will be the project folder (and the corresponding project ID):

  $ ls aRNApipe_demo/
  config.txt  samples.list

The analysis is started by using the previously defined alias ``aRNApipe`` (see `Installation`_). This command has its own help directive::

    $ aRNApipe --help

    Usage: aRNApipe.py [options]

    aRNApipe: RNA-seq framework

    Options:
      -h, --help            show this help message and exit
      -m M, --mode=M        [Required] Write mode:
                            'new'/'update'/'kill'/'progress'/'skeleton'/'genomes'.
                            'new' all the libraries will be processed and
                            previously processed results, if exist, will be
                            removed; 'update' only those libraries that have not
                            been previously processed will be analyzed; 'kill'
                            stops a current execution of the given project by
                            killing all its processes; 'progress' shows the
                            progress of a running execution; 'skeleton' creates a
                            skeleton for a project using the absolute path to the
                            project folder given by -p; 'genomes' displays the
                            genome versions currently available.
      -p FOLDER, --project_folder=FOLDER
                            [Required] Absolute path to the project folder. This
                            folder will be used to store the results and must
                            contain the files 'samples.list' and 'config.txt'.
      -w WT, --walltime=WT  Optional: Wall time for the main job (defaults to
                            200:00).
      -q Q, --queue=Q       Optional: Queue that will be used by the main job
                            (defaults to 'priority').

##### aRNApipe arguments

* **mode** (-m, --mode): This argument is used to select one of the six available modes. All the modes but the *genomes* mode are linked to an analysis and require the extra *-p* argument. Available modes:

  1. *new*: This mode is used for a new analysis or a previous one that will be overwritten. All the libraries of the samples file will be processed and previous results/logs within the project folder, if exist, will be removed.
  2. *update*: This mode is set for adding new libraries to a previous project or re-run an previous analysis enabling new modules that were previously disabled. When using this mode, *aRNApipe* will check if the results of each library exist for all the enabled modules in the configuration file. Only the libraries with missing results for the enabled modules will be processed.
  3. *progress*: This mode shows the progress of a running analysis.
  4. *kill*: This mode kills all the current jobs associated to a running analysis.
  5. *skeleton*: Creates a skeleton for a project using the absolute path to the project folder given by the argument *-p*. It creates the project folder, copies a template configuration file and creates an empty samples file.
  6. *genomes*: This mode shows all the genome assemblies that are currently available. The keys shown by this command have to be used in the configuration file *genome_buid* parameter. This mode does not require the argument *-p*.

* **Project folder** (-p, --project_folder): Absolute path to the project folder. This folder will be used to store the results and must contain the files *samples.list* and *config.txt*. This argument is always required except when using the *genomes* mode.

* **Wall time** (-w, --walltime): Wall time used for the main process (default=200:00).

* **Queue** (-q, --queue): Queue used for the main process (default=*priority*).

##### Demo example

This example shows the most common operations of **aRNApipe**. First, the project folder, a template configuration file *config.txt* and an empty *samples.list* will be created using **aRNApipe** mode *skeleton*. The project ID for this demo is *aRNApipe_demo*::

    $ aRNApipe -m skeleton -p /gpfs/[...]/aRNApipe_demo
    Project skeleton created.
    All Done!
    $ ls aRNApipe_demo/
    config.txt  samples.list

As a result, the project folder has been created and contains the two required files for the analysis. In order to adapt the configuration file to the analysis, **aRNApipe** mode *genomes* can be used to show the currently available genome builds and their corresponding keys::

    $ aRNApipe -m genomes
    Available genome builds:
    - Key: DM_BDGP6_E83 (installed 160124_194703)
    - Key: MM_GRCm38_E83 (installed 160124_214932)
    - Key: ZF_GRCz10_E83 (installed 160124_223816)
    - Key: GRCh37_E75 (installed 160124_233625)
    - Key: GRCh38_E83 (installed 160124_234239)
    - Key: g1k_v37 (installed 160205_014015)
    All Done!

In this case, *g1k_v37* will be selected. After modifying the parameters, the resulting configuration file is::

    $ cat aRNApipe_demo/config.txt
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    %% ANALYSIS
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    trimgalore      4/NA/NA
    fastqc  4/NA/NA
    kallisto        4/NA/NA
    star    12/40/2
    star-fusion     4/NA/NA
    picard  2/NA/NA
    htseq-gene      4/NA/NA
    htseq-exon      4/NA/NA
    varscan 4/NA/NA
    gatk    4/NA/NA
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    %% GENOMIC REFERENCES
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    genome_build    g1k_v37
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    %% HPC CONFIG
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    wt      400:00
    q       normal
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    %% ADDITIONAL PROGRAM OPTIONS
    %%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%%
    kalboot 20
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

The current configuration file sets between 2 and 4 CPUs for all the modules but STAR. STAR will use two sets of 12 CPUs with at least 40Gb of available RAM.

The analysis can be started once the configuration file has been changed according to the analysis requirements and the samples file edited with the libraries that will be processed. For doing so, **aRNApipe** mode *new* is used::

    $ aRNApipe -p /gpfs/[...]/aRNApipe_demo/ -m new
    Mode 'new'. All the results data in the project folder, if exists, will be removed.
    Continue (y/n)?y
    aRNApipe:
    - Input: /gpfs/[...]/aRNApipe_demo
    - Mode:  new
    Main process submitted (jid=371345)

Once the analysis has started, the jobs are automatically generated. All the jobs related to the project have a job ID containing the project ID. The command *bjobs* can be used to see all the jobs associated to this demo project::

    $ bjobs -w | grep aRNApipe_demo
    399624  aalonso RUN   priority   node0014    node0094b   aRNApipe_demo Mar  3 13:30
    399625  aalonso RUN   normal     node0094b   node0094b   aRNApipe_demo_tri_0 Mar  3 13:30
    399626  aalonso RUN   normal     node0094b   node0094b   aRNApipe_demo_tri_1 Mar  3 13:30
    399627  aalonso RUN   normal     node0094b   node0094b   aRNApipe_demo_tri_2 Mar  3 13:30
    399628  aalonso RUN   normal     node0094b   node0078b   aRNApipe_demo_tri_3 Mar  3 13:30

The job names give information about the task they are performing:

* *[projectID]*: Main process (daemon) that manages the overall analysis.
* *[projectID]_tri_X*: TrimGalore/Cutadapt associated processes.
* *[projectID]_sta_X*: STAR and Star-Fusion associated processes.
* *[projectID]_fas_X*: Distributed FastQC analyses.
* *[projectID]_kal_X*: Distributed Kallisto analyses.
* *[projectID]_pic_X*: Distributed Picard-QC analyses. These processes start once the STAR jobs have finished.
* *[projectID]_htsG_X*:  Distributed HTseq gene analyses. These processes start once the STAR jobs have finished.
* *[projectID]_htsE_X*:  Distributed HTseq exon analyses. These processes start once the STAR jobs have finished.
* *[projectID]_var_X*:  Distributed Varscan analyses. These processes start once the STAR job has finished.
* *[projectID]_gat_X*:  Distributed GATK analyses. These processes start once the STAR job has finished.

Instead of looking at the *bjobs* output, the **aRNApipe** *progress* mode can be used to check the progress of the current analysis::

    $ aRNApipe -p /gpfs/[...]/aRNApipe_demo/ -m progress
    aRNApipe:
    - Input: /gpfs/[...]/aRNApipe_demo
    - Mode:  progress
    ## MAIN PROCESS ###########################
    - Main process (399624) status: RUN
    ## SUBPROCESSES ###########################
    Process:  trimgalore
    - ID:       399625|399626|399627|399628
    - Status:   RUN|RUN|RUN|RUN
    - Progress: 0.0% succeeded / 0.0% exited / 100.0% pending
    Process:  fastqc
    - Already done or waiting for previous module output
    Process:  kallisto
    - Already done or waiting for previous module output
    Process:  star
    - Already done or waiting for previous module output
    Process:  star-fusion
    - Already done or waiting for previous module output
    Process:  picard
    - Already done or waiting for previous module output
    Process:  htseq-gene
    - Already done or waiting for previous module output
    Process:  htseq-exon
    - Already done or waiting for previous module output
    Process:  sam2sortbam
    - Already done or waiting for previous module output
    Process:  varscan
    - Already done or waiting for previous module output
    Process:  gatk
    - Already done or waiting for previous module output

The progress mode provides a live record of the progress. Running the same command a few minutes after::

    aRNApipe:
    - Input: /gpfs/gpfs1/home/aalonso/aRNApipe_demo
    - Mode:  progress
    ## MAIN PROCESS ###########################
    - Main process (399624) status: RUN
    ## SUBPROCESSES ###########################
    Process:  trimgalore
    - ID:       399625|399626|399627|399628
    - Status:   DONE|DONE|DONE|DONE
    - Progress: 100.0% succeeded / 0.0% exited / 0.0% pending
    Process:  fastqc
    - ID:       399854|399855|399856|399857
    - Status:   DONE|DONE|DONE|DONE
    - Progress: 100.0% succeeded / 0.0% exited / 0.0% pending
    Process:  kallisto
    - ID:       399858|399859|399860|399861
    - Status:   DONE|DONE|DONE|DONE
    - Progress: 100.0% succeeded / 0.0% exited / 0.0% pending
    Process:  star
    - ID:       399862|399863
    - Status:   RUN|RUN
    - Progress: 0.0% succeeded / 0.0% exited / 100.0% pending
    Process:  star-fusion
    - Already done or waiting for previous module output
    Process:  picard
    - Already done or waiting for previous module output
    Process:  htseq-gene
    - Already done or waiting for previous module output
    Process:  htseq-exon
    - Already done or waiting for previous module output
    Process:  sam2sortbam
    - Already done or waiting for previous module output
    Process:  varscan
    - Already done or waiting for previous module output
    Process:  gatk
    - Already done or waiting for previous module output


##### Output logs

All the pipeline logs are stored in the project's *./logs* folder. The main log files are:

* **aRNApipe.log**: Provides information of the sequential analysis performed by aRNApipe::

    $ cat aRNApipe_demo/logs/aRNApipe.log
     vcr: RNA-seq framework
    > Analysis started: 160215_142957
    > Parsing options...
    > GLOBAL VARIABLES:
      - Project folder:  aRNApipe_demo
      - Base path:       /gpfs/[...]/
      - Config file:     /gpfs/[...]/aRNApipe_demo/config.txt
      - Genome build:    g1k_v37
      - Run mode:        new
      - Stranded RNA:    no
    > CLUSTER VARIABLES:
      - Queue:           normal
      - Walltime:        400:00
    > ANALYSIS:
      - TrimGalore:      4/NA/NA
      - FastQC:          4/NA/NA
      - STAR:            12/40/2
      - STAR-Fusion:     4/NA/NA
      - Picard QC:       2/NA/NA
      - HTseq (gene):    4/NA/NA
      - HTseq (exon):    4/NA/NA
      - Kallisto:        4/NA/NA
      - Varscan:         4/NA/NA
    > INDIVIDUAL ANALYSIS SETTINGS:
      - TrimGalore args: --illumina
      - STAR arguments:  encode
      - STAR 2-pass:     yes
      - STAR output-fus: default
      - Kall bootstraps: 20
      - VARSCAN args:    --output-vcf 1 --variants 1
      - GATK args:       yes|30
      - HTseqGene mode:  union
      - HTseqExon mode:  union
    ## Trim-galore: Quality and adapter trimming
    > Quality and adapter trimming with Trim Galore...
    > 'results_trimgalore' folder created
    > Writing jobs for fastqc analysis...
    > Submitting trimgalore job(s) to cluster...
    ## QC: FastQC
    > Quality control with fastQC...
    > 'results_fastqc' folder created
    > Writing jobs for fastqc analysis...
    > Submitting fastqc job(s) to cluster...
    > 'results_kallisto' folder created
    ## RNA-seq pseudoalignment with Kallisto
    > Writing jobs for Kallisto pseudoalignment
    > Submitting kallisto job(s) to cluster...
    > 'results_star' folder created
    ## RNA-seq alignment with STAR...
    > Writing jobs for STAR alignment...
    > Submitting star job(s) to cluster...
    > 'results_star-fusion' folder created
    ## Identification of gene fusions with star-fusion
    > Writing jobs for Star-Fusion...
    > Submitting star-fusion job(s) to cluster...
    > 'results_picard' folder created
    ## Alignment QC Picard-CollectRNA-seqMetrics
    > Writing jobs for Picard QC...
    > Submitting picard job(s) to cluster...
    > 'results_htseq-gene' folder created
    ## HTseq-count
    > Writing jobs for HTseq-count gene analysis...
    > Submitting htseq-gene job(s) to cluster...
    > 'results_htseq-exon' folder created
    ## HTseq-count
    > Writing jobs for HTseq-count exon analysis...
    > Submitting htseq-exon job(s) to cluster...
    > 'results_sam2sortbam' folder created
    ## SAM2SORTEDBAM
    > Writing jobs for SAM2SORTEDBAM...
    > Submitting sam2sortbam job(s) to cluster...
    > 'results_gatk' folder created
    ## Variang calling with GATK
    > Writing jobs for GATK...
    > Submitting gatk job(s) to cluster...
    > 'results_varscan' folder created
    ## Variang calling with VARSCAN
    > Writing jobs for VARSCAN...
    > Submitting varscan job(s) to cluster...
    > Analysis finished: 160216_023232

* **aRNApipe_cluster_[timestamp].log**: Provides the log information of the main pipeline process generated by the workload manager::

    $ cat aRNApipe_demo/logs/aRNApipe_cluster_160215_142957.log
    Sender: LSF System <lsfadmin@node0094b>
    Subject: Job 371345: <aRNApipe_demo> in cluster <thmorgan-cluster1> Done

    Job <aRNApipe_demo> was submitted from host <node0014> by user <aalonso> in cluster <thmorgan-cluster1>.
    Job was executed on host(s) <node0094b>, in queue <priority>, as user <aalonso> in cluster <thmorgan-cluster1>.
    </gpfs/[...]> was used as the home directory.
    </gpfs/[...]> was used as the working directory.
    Started at Mon Feb 15 14:29:57 2016
    Results reported on Tue Feb 16 02:32:32 2016

    Your job looked like:

    ------------------------------------------------------------
    # LSBATCH: User input
    python /gpfs/[aRNApipe_path]/aRNApipe/code/lib/wr_aRNApipe.py -f aRNApipe_demo -b /gpfs/[...] -m new -t 160215_142957 >> /gpfs/[...]/aRNApipe_demo/logs/aRNApipe.log
    ------------------------------------------------------------

    Successfully completed.

    Resource usage summary:

        CPU time :                                   455.50 sec.
        Max Memory :                                 14 MB
        Average Memory :                             13.90 MB
        Total Requested Memory :                     -
        Delta Memory :                               -
        Max Swap :                                   305 MB
        Max Processes :                              3
        Max Threads :                                4

    The output (if any) follows:

* **[timestamp]_[module]_[job_number].log**: Log files generated by the workload manager for the jobs of each one of the enabled modules. The timestamp helps to identify log files of different project runs, for example, when the project has been updated with new samples or new modules have been enabled.

### Spider module: Formatting the results and generating a web-based report

#### Summary

The **aRNApipe** **Spider** works as an independent add-on module and performs the following tasks:

* Reads all the generated results and gathers the most important information including:

  * Analysis configuration and processed libraries
  * Log files generated during the analysis
  * Running times
  * QC metrics of the input data and the alignment for each library
  * Counts statistics at the sample level for HTseq, STAR and Kallisto (count percentiles and standardized PCA scores)

* Generates counts matrix files and their corresponding annotation files from the results of HTseq, STAR and Kallisto including:

  * Raw counts per gene (STAR/HTseq), exon (HTseq) and transcript (Kallisto)
  * RPKMs per gene (STAR/HTseq) and exon (HTseq)
  * Annotation files with gene/exon/transcript information

* Generates a web report using dynamic tables, figures and links.

#### Running the Spider

The **Spider** can be run on a project that is being or has already been analyzed using the *spider* alias previously defined and providing the path to the project folder::

    $ spider --help
    Usage: spider.py [options]

    Vallclara: SPIDER module

    Options:
      -h, --help            show this help message and exit
      -p PATH, --path=PATH  Required: Path to the project folder


The **Spider** creates two new folders within the project directory:

* *HTML*: Web report of the project.
* *outputs*: Count/RPKM matrices, annotation files and statistic files.

The list below provides the most important files generated in the *outputs* folder:

* Count data for each enabled module (STAR, HTseq-Gene, HTseq-Gene and Kallisto):

  * [module_name]_counts.txt: Count matrix.
  * [module_name]_rpkms.txt: RPKM matrix.
  * [module_name]_annotation.txt: Feature annotation of the corresponding rows in the count and RPKM matrix files.
  * [module_name]_stats.txt: QC statistics.
  * [module_name]_pca.txt: PCA scores and quantiles per sample.

* Aggregate of all the identified fusions (starfusion_aggregate.txt).

The web report is created in the *HTML* folder. It uses templates that are adapted to the data generated in the *outputs* folder. Several javascript libraries have been used to provide more functionnality (*jQuery*, *dataTables*, *amcharts* and *lytebox*). The results are organized in the following sections:

* **Summary**: Provides a summary of the project including the libraries analyzed, the obtained results of each sub-module and the configuration file.
* **HPC statistics**: Provides a summary of the computational performance of each one of the sub-modules and processes used during the analysis. It also provides a summary figure that shows the processing timeline of the project and can help the user to identify possible bottlenecks in the pipeline (so more resources can be assigned in subsequent analyses).
* **Raw Quality Control**:

  * **TrimGalore/Cutadapt**: Provides information of the number of reads trimmed (adaptor or bad quality).
  * **FastQC**: Quality control results generated by FastQC. Each parameter has a dynamic link enabled that allows to visualize the corresponding figure generated by FastQC.

* **Alignment QC**: Quality control measures of the alignment

  * **Picard**: Results of the quality control measurements provided by Picard like the number of reads mapping different genomic regions and 3'-5' bias information.
  * **STAR**: Results of the quality control measurements provided by STAR according to the mapping propierties of the genes.
  * **HTseq**: Results of the quality control measurements provided by HTseq according to the mapping propierties of the genes.

* **Count statistics**:

  * **DOWNLOADS**: Links to the count/rpkm matrices and their corresponding annotation files.
  * **STAR**/**HTseq**: PCA scores of the samples. Only features with more than 1 counts in at least one sample are taken into account when computing the PCA. The counts are log transformed (log(1+ncounts)). The 5%, 25%, 50%, 75% and 95% percentiles of the count/rpkm distributions are also provided.

* **Variant calling**:

  * **VARSCAN/GATK**: Summary of the number of calls made for each sample.

* **Star-Fusion**: List of gene fusions identified by sample.


#### Opening the web report

When running **aRNApipe** on a cluster the project folder and its corresponding HTML folder will not be located in the  **local computer**. A few steps are recommended to have full access to the web report from the local web browser.

The user can choose between one of the three following options:

##### Mounting your Morgan home folder on your **local computer**

Using this option will allow the user to 'virtually' mount its cluster working directory on the **local computer**. Consequently the web browser will be able to open the generated reports with full functionality.

In this demo, an empty folder called ``morgan`` in the local home path (``/home/user/morgan``) is used to mount the cluster working directory  (i.e. ``/cluster/home/user``). The use of an an alias on the **local computer** (``.bashrc`` file) is recommended. Note that the first option mounts the filesystem with full permissions (rwx) while the second mounts it in read-only mode (more secure)::

  alias cluster_mount='sudo sshfs -o exec,allow_other user@cluster.cat:/cluster/home/user /home/user/morgan'
  alias cluster_mount='sudo sshfs -o ro,allow_other user@cluster.cat:/cluster/home/user /home/user/morgan'

Note that command *sshfs* must be available in the corresponding OS. Follow the instructions below to install *sshfs* on a MAC OS system:

* Download and install the OSXFUSE library: https://osxfuse.github.io
* Download and install the SSHFS package from the same webpage: https://osxfuse.github.io
* Create the folder in your **local computer** where your cluster home folder will be mounted::

  i.e. $ mkdir /Users/intern/morgan_home

* Mount your morgan home folder in the **local computer** folder created in the previous step::

  i.e. $ sudo sshfs -o ro,allow_other [morgan_username]@login.morgan.haib.org:/gpfs/gpfs1/home/[morgan_username] /Users/intern/morgan_home

* The shell will ask first for your **local computer** password and for your morgan account password later
* Once mounted, you can access to your morgan home folder files: *cd /Users/intern/morgan_home*
* Go to the HTML folder of your RNA-seq project and open the file *summary.html* in your web browser

##### Copying the project folder to your **local computer**

You can copy the entire project folder to your **local computer** and open the summary report. Nevertheless, take into account that the results generated by the programs might have large sizes.

##### Copying the HTML/outputs folders to your **local computer**

This is the light version of the previous option. Very fast but the links to the extended FastQC html reports and the log files won't work.

#### Web report demo

Find below an example on how to run the Spider on a processed dataset::

    $ spider -p /gpfs/[...]/aRNApipe_demo/
    > Checking project path...
    > Building HTML and OUTPUT folders skeletons...
      - Path: /gpfs/[...]/aRNApipe_demo
      - Libs: /gpfs/[aRNApipe_path]/aRNApipe/code
    > Parsing configuration file...
    > Recovering LSF stats from: /gpfs/[...]/aRNApipe_demo/logs/
      Recovered stats from 40 log files.
    > Recovering stats from Kallisto and building count matrices: /gpfs/[...]/aRNApipe_demo/results_kallisto/
      Data found for 4 of 4 samples
      Creating annotation file...
      Recovered annotation for 180253 of 180253 transcripts
    > Recovering stats from STAR logs: /gpfs/[...]/aRNApipe_demo/results_star/
    > Recovering stats from STAR counts and building count matrices: /gpfs/[...]/aRNApipe_demo/results_star/
      Data found for 4 of 4 samples
      Creating annotation file...
      Recovered annotation for 57905 of 57905 genes
      Computing RPKMs...
    > Recovering stats from HTseq gene counts and building count matrices: /gpfs/[...]/aRNApipe_demo/results_htseq-gene/
      Data found for 4 of 4 samples
      Creating annotation file...
      Recovered annotation for 63677 of 63677 genes
      Computing RPKMs...
    > Recovering stats from HTseq exon counts and building count matrices: /gpfs/[...]/aRNApipe_demo/results_htseq-exon/
      Data found for 4 of 4 samples
      Creating annotation file...
      Recovered annotation for 738009 of 738009 genes
      Computing RPKMs...
    > Generating webpage with samples list and configuration...
      - /gpfs/[...]/aRNApipe_demo/HTML/summary.html
    > Generating webpage with download links...
      - /gpfs/[...]/aRNApipe_demo/HTML/downloads.html
    > Generating webpage with HPC and LOG statistics...
      - /gpfs/[...]/aRNApipe_demo/HTML/hpc.html
    > Generating webpage with TrimGalore/Cutadapt statistics...
      - /gpfs/[...]/aRNApipe_demo/HTML/trim.html
    > Generating webpage with fastqc statistics...
      - /gpfs/[...]/aRNApipe_demo/HTML/fastqc.html
    > Generating webpage with picard statistics...
      - /gpfs/[...]/aRNApipe_demo/HTML/picard.html
    > Generating webpage with Star-Fusion results...
      - /gpfs/[...]/aRNApipe_demo/HTML/star-fusion.html
    > Generating webpage with STAR statistics...
      - /gpfs/[...]/aRNApipe_demo/HTML/star.html
    > Generating webpage with htseq-gene statistics...
      - /gpfs/[...]/aRNApipe_demo/HTML/htseq-gene.html
    > Generating webpage with htseq-exon statistics...
      - /gpfs/[...]/aRNApipe_demo/HTML/htseq-exon.html
    > Generating webpage with VARSCAN statistics...
      - /gpfs/[...]/aRNApipe_demo/HTML/varscan.html
    > Generating webpage with GATK statistics...
      - /gpfs/[...]/aRNApipe_demo/HTML/gatk.html

    $ ls aRNApipe_demo/outputs/
    htseq-exon_annotation.txt  kallisto_annotation.txt        starfusion_aggregate.txt          star_unstranded_rpkms.txt
    htseq-exon_counts.txt      kallisto_eff_length.txt        star_stats_log.txt                star_unstranded_stats.txt
    htseq-exon_pca.txt         kallisto_est_counts.txt        star_stranded_counts.txt          stats_gatk.txt
    htseq-exon_rpkms.txt       kallisto_stats_eff_length.txt  star_stranded-reverse_counts.txt  stats_picard.txt
    htseq-exon_stats.txt       kallisto_stats_est_counts.txt  star_stranded-reverse_rpkms.txt   stats_trim_plot.txt
    htseq-gene_annotation.txt  kallisto_stats_tpm.txt         star_stranded-reverse_stats.txt   stats_trim.txt
    htseq-gene_counts.txt      kallisto_tpm.txt               star_stranded_rpkms.txt           stats_varscan.txt
    htseq-gene_pca.txt         log_stats_1.png                star_stranded_stats.txt
    htseq-gene_rpkms.txt       log_stats.txt                  star_unstranded_counts.txt
    htseq-gene_stats.txt       star_annotation.txt            star_unstranded_pca.txt

    $ ls aRNApipe_demo/HTML/
    downloads.html  gatk.html  html              htseq-exon.html   htseq-gene.html  star2.html        star.html     trim.html
    fastqc.html     hpc.html   htseq-exon2.html  htseq-gene2.html  picard.html      star-fusion.html  summary.html  varscan.html

### The reference builder module

The **reference builder** is an independent **aRNApipe** module that can be used to generate all the reference and annotation files for a given genome assemblye. The programs used for RNA-seq data processing often use different formats and standards for their input reference and annotation files. In order to solve the associated problems linked to this lack of consensus files and to provide a centralized repository of available genome builds, the **reference builder** is used to add new genome builds to **aRNApipe** creating all the required files from a few standardized and easy-to-obtain annotation files.

.. image:: ../figures/refbuilder.jpg

**Note:** The reference builder is not adapted to generate the files for the GATK variang calling pipeline. These files are provided by the Broad Institute as bundles of different genome builds. See the following links:

- `Known sites files required for variant calling <https://www.broadinstitute.org/gatk/guide/tagged?tag=knownsites>`_
- `FTP repository <ftp://ftp.broadinstitute.org/bundle/2.8/>`_

If the user is planning to use the GATK pipeline for variant calling, the following files must be placed in a folder called "gatk" in the corresponding genome build folder:

- The most recent dbSNP release
- VCF InDel annotation files

Once done, update the configuration file of aRNApipe (*conf.py*) to enable GATK when using the corresponding genome build::

    annots_gatk = {"g1k_v37": ["dbsnp_138.b37.vcf", ["1000G_phase1.indels.b37.vcf", "Mills_and_1000G_gold_standard.indels.b37.vcf"]]}

#### Genome builds in aRNApipe

For each **aRNApipe** project the user can choose the genome assembly that will be used. This setting is configured through the parameter *genome_build* within the project's configuration file. Each available assembly is identified by a unique key and all its corresponding annotation files are stored in a directory within the baseline pipeline path under the folder '*genomes_processed*'. This subfolder also contains the file '*installed_genomes.txt*' that tracks the currently available genome assemblies. The name of each assembly folder is the same than its corresponding key identifier.

Doing *ls* on the pipeline baseline path::

    $ ls -la
    drwxr-xr-x  4 [...] 65536 Jan 25 17:50 code
    drwxr-xr-x  7 [...] 65536 Jan 24 22:45 genomes_processed

The *genomes_processed* folder contains the available assemblies and the tracking file::

    $ ls -la genomes_processed/
    -rw-r--r-- 1 [...]   155 Feb  5 01:40 installed_genomes.txt
    drwxr-xr-x 6 [...] 65536 Jan 24 19:55 DM_BDGP6_E83
    drwxr-xr-x 6 [...] 65536 Jan 24 22:06 MM_GRCm38_E83
    drwxr-xr-x 6 [...] 65536 Jan 25 00:03 ZF_GRCz10_E83
    drwxr-xr-x 6 [...] 65536 Jan 25 00:03 GRCh37_E75
    drwxr-xr-x 6 [...] 65536 Feb  9 11:23 GRCh38_E83
    drwxr-xr-x 9 [...] 65536 Feb 12 11:42 g1k_v37

    $ cat genomes_processed/installed_genomes.txt
    DM_BDGP6_E83    160124_194703
    MM_GRCm38_E83   160124_214932
    ZF_GRCz10_E83   160124_223816
    GRCh37_E75      160124_233625
    GRCh38_E83      160124_234239
    g1k_v37 160205_014015


The available genomes can be easily queried by using the aRNApipe mode '*genomes*'. This call will return all the available keys for the installed genome assemblies::

    $ aRNApipe -m genomes
    Available genome builds:
    - Key: DM_BDGP6_E83 (installed 160124_194703)
    - Key: MM_GRCm38_E83 (installed 160124_214932)
    - Key: ZF_GRCz10_E83 (installed 160124_223816)
    - Key: GRCh37_E75 (installed 160124_233625)
    - Key: GRCh38_E83 (installed 160124_234239)
    - Key: g1k_v37 (installed 160205_014015)
    All Done!


For each genome buid (i.e. GRCh38_E83), the associated folder contains the following files (programs used for generate them in brackets)::

    genome.fa                  Copy of the original DNA file provided by the user
    transcriptome.fa           Copy of the original cDNA file provided by the user
    genesets.gtf               Copy of the original GTF file provided by the user
    genesets.exon.txt          Exon annotation according to 'genesets.gtf' and used by the Spider module (aRNApipe library lib/refbuild.annotate_gtf())
    genesets.gene.txt          Gene annotation according to 'genesets.gtf' and used by the Spider module (aRNApipe library lib/refbuild.annotate_gtf())
    genesets.transcript.txt    Transcript annotation according to 'genesets.gtf' and used by the Spider module (aRNApipe library lib/refbuild.annotate_gtf())
    genome.fa.fai              Index file of 'genome.fa' used by GATK (samtools)
    genome.dict                Genome dictonaire used by GATK (Picard/CreateSequenceDictionary)
    kallisto.idx               Transcriptome index used by Kallisto (Kallisto)
    STAR_genome                Folder with the genome version used by STAR (STAR)
    log                        Folder with log files
    refFlats                   Folder with refFlat and GTF versions stratified by feature type (aRNApipe library lib/refbuild.refflat() and UCSC gtfToGenePred)
        lincRNA.[gtf/refFlat]
        pre_miRNA.[gtf/refFlat]
        protein_coding.[gtf/refFlat]
        pseudogene.[gtf/refFlat]
        rRNA.[gtf/refFlat]
        snoRNA.[gtf/refFlat]
        snRNA.[gtf/refFlat]
        tRNA.[gtf/refFlat]

#### The scripts for generating a new genome build

To generate a new genome build and make it available for **aRNApipe** the user can choose between to implementations that are placed in the *code* directory of aRNApipe:

- ``aRNApipe/code/reference_builder.py`` is used to perform the action by submitting a job to an LSF cluster
- ``aRNApipe/code/lib/wr_refbuilder.py`` is used to perform the action in the current shell and can be performed on a single machine

The main arguments of both scripts are the same. The former already includes options for selecting the wall-time and the option for spanning a single node within the cluster.

``aRNApipe/code/reference_builder.py``::

    $ python aRNApipe/code/refbuilder.py --help
    Usage: refbuilder.py [options]

    aRNApipe: Reference builder

    Options:
      -h, --help            show this help message and exit
      -L LABEL, --label=LABEL
                            [Required] Identifier label for the genome.
      -p PATH, --path=PATH  [Required] Absolute path to the aRNApipe installation
                            directory where the folder 'genomes_processed' is
                            located.
      -f FASTA, --fasta=FASTA
                            Path to the uncompressed genome fasta file ('.fa' or
                            '.fasta').
      -c CDNA, --cdna=CDNA  Path to the cDNA fasta file (accepts '.gz').
      -g GTF, --gtf=GTF     Path to the GTF gene set file ('.gtf').
      -n N, --ncpu=N        Number of threads that STAR will use to generate the
                            reference genome (default=8).
      -w WT, --wt=WT        Wall time (default=200:00).
      -s SPAN, --span=SPAN  Span 1 host (yes/no, default no).

``aRNApipe/code/lib/wr_refbuilder.py``::

    $ python aRNApipe/code/lib/wr_refbuilder.py --help
    Usage: wr_refbuilder.py [options]

    aRNApipe: Reference builder

    Options:
      -h, --help            show this help message and exit
      -L LABEL, --label=LABEL
                            [Required] Identifier label for the genome.
      -p PATH, --path=PATH  [Required] Absolute path to the aRNApipe installation
                            directory where the folder 'genomes_processed' is
                            located.
      -f FASTA, --fasta=FASTA
                            Path to the uncompressed genome fasta file ('.fa' or
                            '.fasta').
      -c CDNA, --cdna=CDNA  Path to the cDNA fasta file (accepts '.gz').
      -g GTF, --gtf=GTF     Path to the GTF gene set file ('.gtf').
      -n N, --ncpu=N        Number of threads that STAR will use to generate the
                            reference genome (default=8).

The arguments of these scripts are described below:

- '*-L LABEL, --label=LABEL*': Identifier key that will be used for the current genome build being processed. This key must not be already present within the installed genome builds.
- '*-p PATH, --path=PATH*': Path to the aRNApipe basepath where the folders 'code' and 'genomes_processed' are found.
- '*-f FASTA, --fasta=FASTA*': Path to the FASTA file with the genome sequences (uncompressed).
- '*-c CDNA, --cdna=CDNA*': Path to the FASTA file with cDNA gene sequences (compressed or uncompressed).
- '*-g GTF, --gtf=GTF*': Path to the GTF file with gene annotations.
- '*-n N, --ncpu=N*': Number of threads that the job will use (only used for the generation of the STAR genome).
- '*-w WT, --wt=WT*': Wall time for the associated job.
- '*-s SPAN, --span=SPAN*': If 'yes', all the CPUs will span a single node.

The three input files (FASTA/CDNA/GTF) can be accessed and downloaded from Ensembl: http://ensembl.org/info/data/ftp/index.html.

If the user plans to run variant calling with the GATK pipeline it is recommended to use the genome assemblies provided by their 'bundles': https://www.broadinstitute.org/gatk/guide/article.php?id=1215.

#### Example case
In this first example, the script for sending the job to the LSF cluster is used::

    $ python aRNApipe/code/refbuilder.py -L test_dm_2 -p /[..]/aRNApipe -f Drosophila_melanogaster.BDGP6.dna.toplevel.fa -c Drosophila_melanogaster.BDGP6.cdna.all.fa.gz -g Drosophila_melanogaster.BDGP6.83.gtf -n 16 -w 4:00 -s yes
    Job <363375> is submitted to queue <normal>.

In this second example, the second script is used for running a genome generation on a typical desktop computer::

    $ python aRNApipe/code/lib/wr_refbuilder.py -L test_dm -p /[...]/aRNApipe -f Danio_rerio.GRCz10.dna.toplevel.fa -c Danio_rerio.GRCz10.cdna.all.fa.gz -g Danio_rerio.GRCz10.83.gtf -n 4

    Options:
    - Genome label:     test_dm
    - Pipeline path:    /[...]/aRNApipe
    - Input GTF file:   Danio_rerio.GRCz10.83.gtf
    - Input FASTA file: Danio_rerio.GRCz10.dna.toplevel.fa
    - Input cDNA file:  Danio_rerio.GRCz10.cdna.all.fa.gz

    > Checking processed genome directories...
      Directory for processed genomes already exists.
    > Checking if genome label is already installed...
    > Checking input fasta/cdna/gtf files...
    > Creating output directory for the current genome version in the processed genomes folder...
    > Making a copy of the FASTA file to the processed genome directory: 'genome.fa'
    > Making a copy of the cDNA file to the processed genome directory: 'transcriptome.fa'
    > Making a copy of the GTF file to the processed genome directory: 'genesets.gtf'
    > Generating exon, transcript and gene annotation from GTF...
      - /[...]/aRNApipe/genomes_processed/test_dm/genesets.exon.txt
      - /[...]/aRNApipe/genomes_processed/test_dm/genesets.gene.txt
      - /[...]/aRNApipe/genomes_processed/test_dm/genesets.transcript.txt
    > Generating index and dict files...
      - genome.dict
      - genome.fa.fai
    > Creation of reference genome for STAR analysis...
      - Path: /[...]/aRNApipe/genomes_processed/test_dm/STAR_genome
      - Including GTF annotation
    > Creation of transcriptome index for Kallisto analysis: 'kallisto.idx'
    > Converting GTF file to refFlat format...
    > Splitting GTF file by feature type and converting to refFlat format...
    > Adding genome key to installed genomes...

#### Adding common genome assemblies

- Human GRCh38:

  - Genome FASTA file: ftp://ftp.ensembl.org/pub/release-83/fasta/homo_sapiens/dna/Homo_sapiens.GRCh38.dna.primary_assembly.fa.gz
  - Transcriptome FASTA file: ftp://ftp.ensembl.org/pub/release-83/fasta/homo_sapiens/cdna/Homo_sapiens.GRCh38.cdna.all.fa.gz
  - GTF: ftp://ftp.ensembl.org/pub/release-83/gtf/homo_sapiens/Homo_sapiens.GRCh38.83.gtf.gz

- Human GRCh37:

  - Genome FASTA file: ftp://ftp.ensembl.org/pub/release-75/fasta/homo_sapiens/dna/Homo_sapiens.GRCh37.75.dna.primary_assembly.fa.gz
  - Transcriptome FASTA file: ftp://ftp.ensembl.org/pub/release-75/fasta/homo_sapiens/cdna/Homo_sapiens.GRCh37.75.cdna.all.fa.gz
  - GTF: ftp://ftp.ensembl.org/pub/release-75/gtf/homo_sapiens/Homo_sapiens.GRCh37.75.gtf.gz

- Human G1Kv37 (GATK compatible):

  - Genome FASTA file: ftp://gsapubftp-anonymous@ftp.broadinstitute.org/bundle/2.8/b37/human_g1k_v37.fasta.gz
  - Transcriptome FASTA file: ftp://ftp.ensembl.org/pub/release-75/fasta/homo_sapiens/cdna/Homo_sapiens.GRCh37.75.cdna.all.fa.gz
  - GTF: ftp://ftp.ensembl.org/pub/release-75/gtf/homo_sapiens/Homo_sapiens.GRCh37.75.gtf.gz
  - dbSNP and indel annotation files from: ftp://ftp.broadinstitute.org/bundle/2.8/b37/
