aRNApipe: Balanced, efficient and distributed pipeline for processing RNA-seq datasets in HPC environments
========================================================================================================

*aRNApipe* provides an integrated framework for RNA-seq data processing. This framework has been designed to be deployed on HPC environments using IBM Platform LSF although it can be easily adapted to other workload managers (i.e. slurm, PBS...).

The main features of this framework are:

- Project oriented: The pipeline has been designed to process large sets of RNA-seq libraries that are related to a given project. A project-oriented pipeline guarantees that all the libraries will be processed using the same workflow and the same parametrization.
- Distributed: All the processing steps use the power of HPC clusters to distribute the workload across different nodes. When a software does not include multiprocessing integration a Python scheduler is used to distribute the workload at the sample level.
- Balanced: Each processing module might have different computational requirements. aRNApipe allows to individually set the parameters of each module optimizing the available resources.

[[figures/schema.jpg]]

[aRNApipe User Guide](sections/User Guide.rst)
----------------------------------

[aRNApipe Administrator Guide](sections/Administrator Guide.rst)
----------------------------------

[Software and toolsets used by aRNApipe](sections/programs.rst)
----------------------------------

[Example RNA-seq pipeline reports](http://bedpipe.bitbucket.org/)
----------------------------------