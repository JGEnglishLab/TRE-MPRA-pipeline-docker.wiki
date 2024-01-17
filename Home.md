# Welcome to the TRE-MPRA-pipeline-docker wiki!

TRE-MPRA-Pipeline (TMP) was designed to allow users to be able to analyze their own fastq files after performing Massively Parallel Reporter Assays (MPRA) studies using the TRE library from the [English lab](https://www.english.biochem.utah.edu/). This pipeline relies heavily on [MPRAnalyze](https://www.bioconductor.org/packages/release/bioc/html/MPRAnalyze.html).

Here is a link to the [docker hub.](https://hub.docker.com/r/samhimes92/tmp)

Here are [set up instructions](https://github.com/JGEnglishLab/TRE-MPRA-pipeline-docker/wiki/Set-Up) for how to download and pull the docker image and how to set up the docker image runner scripts.

Here is [an explanation of the flags](https://github.com/JGEnglishLab/TRE-MPRA-pipeline-docker/wiki/Flags).

Here is a [walk-through of some example data](https://github.com/JGEnglishLab/TRE-MPRA-pipeline-docker/wiki/Walk-through-of-test-data).

Here is [an in-depth explanation of the pipeline](https://github.com/JGEnglishLab/TRE-MPRA-pipeline-docker/wiki/In-Depth-Explanation-of-Pipeline).

# Workflow 

The general workflow is as follows. For each of your sequencing runs, you will run TMP_empirical_docker.py. This will generate the empirical results for all of the treatment types of that particular run. The empirical results will include an alpha value for each architecture. Keep all of the output from TMP__empirical_docker.py in the same directory! After running TMP_empirical_docker.py for each of your runs, run TMP_comparative_docker.py to create and run comparisons. TMP_comparative_docker.py allows you to run pairwise comparisons (baseline treatment vs. stimulated treatment).  <!--And multivariate comparisons (treatment A vs. treatment B vs. treatment C ...) -->


