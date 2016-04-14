#### Input data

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