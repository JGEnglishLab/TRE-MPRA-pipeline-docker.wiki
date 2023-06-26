TLD### R\
Before running either command, make sure that you have already seen the [instructions for setup](https://github.com/JGEnglishLab/TRE-MPRA-pipeline-docker/wiki/Set-Up) and that you've pulled the docker image using the following command

`docker pull samhimes92/tmp`

To run TMP_empirical_docker.py on the test data enter the following command

`python TMP_empirical_docker.py -ro test_data/run1_output/ -f test_data/run1_rna -d test_data/run1_dna -dt test_data/run1_dna_map.tsv -t test_data/run1.tsv -r test`

To run TMP_comparative_docker.py on the test data enter the following command
`python TMP_comparative_docker.py -po test_data/run1_pairwise_output/ -mo test_data/run1_multi_output/ -p test_data/pairwise_comparisons.tsv -m test_data/multi_comparisons.tsv -r test_data/run1_output/`

Add the `--sudo` flag if you need sudo to run docker images.

# Explanation of input files

> test_data
> > run1_dna
> > > run1X42_220722_A00421_0459_AHH3JFDRX2_S42_L002_R1_001.fastq.gz
> > > run1X42_220722_A00421_0459_AHH3JFDRX2_S42_L002_R2_001.fastq.gz
> > > run1X42_220722_A00421_0459_AHH3JFDRX2_S42_L001_R1_001.fastq.gz
> > > run1X42_220722_A00421_0459_AHH3JFDRX2_S42_L001_R2_001.fastq.gz\
> > > etc.
> >
> > run1_rna
> > > run1X1_220401_A00421_0429_AH3JCHDRX2_S1_L001_R1_001.fastq.gz\
> > > run1X1_220401_A00421_0429_AH3JCHDRX2_S1_L002_R1_001.fastq.gz\
> > > run1X8_220722_A00421_0459_AHH3JFDRX2_S8_L001_R1_001.fastq.gz\
> > > run1X8_220722_A00421_0459_AHH3JFDRX2_S8_L001_R2_001.fastq.gz\
> > > run1X8_220722_A00421_0459_AHH3JFDRX2_S8_L002_R1_001.fastq.gz\
> > > run1X8_220722_A00421_0459_AHH3JFDRX2_S8_L002_R2_001.fastq.gz\
> > > etc.
> >
> > run1.tsv\
> > run1_dna_map.tsv

## Fastq files in run1_rna and run1_dna

Note that these are raw fastq files after demultiplexing. It is not necessary to split RNA and DNA fastq files into separate directories. Either option (having all fastq files in 1 directory, or splitting DNA and RNA fastq files into separate directories) is perfectly fine, and both make sense depending on the needs of the user. 

### Sample numbers
The sample number can be seen in each file here `_S{}_`. TMP will automatically look for a number following `S` to detect a sample number. If your files have a different format, for example, `run1_220722_A00421_0459_AHH3JFDRX2_sample42_L002_R1_001.fastq.gz` you would need to use the `-sr` flag to specify a new regex pattern to detect sample numbers from file names. For example, using `-sr sample` would automatically detect 42 as the sample number for the file `run1_220722_A00421_0459_AHH3JFDRX2_sample42_L002_R1_001.fastq.gz`

### Paired files
Note that some of these files are single-end reads, like sample 1 in `run1_rna`, and some paired-end reads, like sample 8 in `run1_rna`. TMP accepts both types of reads. 

Here is an in-depth explanation of these file names

`run1X1_220401_A00421_0429_AH3JCHDRX2`**`_S1_L001_R1_`**`001.fastq.gz` (Sample1, Lane1, Read1)
`run1X1_220401_A00421_0429_AH3JCHDRX2`**`_S1_L002_R1_`**`001.fastq.gz` (Sample1, Lane2, Read1)
`run1X8_220722_A00421_0459_AHH3JFDRX2`**`_S8_L001_R1_`**`001.fastq.gz` (Sample8, Lane1, Read1)
`run1X8_220722_A00421_0459_AHH3JFDRX2`**`_S8_L001_R2_`**`001.fastq.gz` (Sample8, Lane1, Read2)

In the bolded section of each name, you can see the sample number, (`S1` or `S8`) the lane number (`L001` or `L002`), and the read number (`R1` or `R2`). The first two files are single-end reads because they are both read 1 (`R1`) and they don't have a corresponding read 2 (`R2`) file. The last two files are paired-end because they are from the exact same except for their read number. 

This is how TMP detects paired-end files. If every character in the file name is the same except for a `1` and `2` following and `R` they will be paired. For example, 

`run1X8_220722_A00421_0459_AHH3JFDRX2_S8_L001_R`**`1`**`_001.fastq.gz`\
`run1X8_220722_A00421_0459_AHH3JFDRX2_S8_L001_R`**`2`**`_001.fastq.gz`\
These two files would be paired because the only difference in the file name is the `1` and `2` directly following the `R`

`run1X8_220722_A00421_0459_AHH3JFDRX2_S8_L00`**`1`**`_R`**`1`**`_001.fastq.gz`\
`run1X8_220722_A00421_0459_AHH3JFDRX2_S8_L00`**`2`**`_R`**`2`**`_001.fastq.gz`\
These two files would not be paired because even though they are read1 and read2 files, they belong to different lanes.

It is ok if your file names do not follow all the same conventions.

> However, _**it is very important to note**_, all of your fastq files must contain an `R` followed directly by a `1` or `2`. If they do not, TMP will not be able to detect your fastq files, as it automatically tries to look for paired files.

## run1.tsv
This tsv contains all the sample numbers and sample names paired together. The sample names may not include "_" "/" or "|" characters. Additionally, the names may not include more than one consecutive space. _***It is important to note***_ that your DNA sample numbers must be labeled as `DNA` even if there are multiple DNA samples. 
```
1	Serum Free
2	Serum Free
3	Serum Free
5	FBS
6	FBS
8	Dexamethasone
42	DNA
43	DNA
```
## run1_dna_map.tsv
This tsv is only needed if multiple DNA samples are present. It is used to map which DNA samples correspond to which RNA samples. In this example, DNA sample 42 corresponds to RNA sample 8. Sample 43, corresponds to the remaining. In the tsv, the first column contains the DNA sample numbers, and the second column contains the corresponding RNA sample numbers. 
```
43	1
43	2
43	3
43	5
43	6
42	8
```

## multi_comparisons.tsv
This tsv is used to specify the multivariate comparisons for TMP_comparative.py. In this case, there is only one multivariate comparison, Dexamethasone vs. Serum Free vs. FBS. If we had more multivariate comparisons that we wanted to make, we would add them to the tsv with a new id.
```
id	treatment	run
1	Dexamethasone	run1
1	Serum Free	run1
1	FBS	run1
```

## pairwise_comparisons.tsv
This tsv is used to specify the pairwise comparisons for TMP_comparative.py. 

```
id	base_treatment	stim_treatment	base_run	stim_run
1	Serum Free	FBS	run1	run1
2	Serum Free	Dexamethasone	run1	run1
```

# Running TMP_emperical_docker.py

To run TMP_emperical_docker.py start by making sure that you have pulled the docker image

Then run the following command. If you need to use `sudo` to run docker add the `--sudo` flag.

`python TMP_empirical_docker.py -ro test_data/run1_output/ -f test_data/run1_rna -d test_data/run1_dna -dt test_data/run1_dna_map.tsv -t test_data/run1.tsv -r test`

Note that if all of your fastq files were in the same directory, you would not use the -d flag. The -d flag is only used if you happen to have separate directories for holding your RNA fastq and DNA fastq files.

See [here](https://github.com/JGEnglishLab/TRE-MPRA-pipeline-docker/wiki/Flags) for a more comprehensive look at the flags used.

When this command is run, a new directory named `test/` will be created in the `run1_output/` directory. This directory will include; a Snakemake file that will run the whole pipeline, all of the intermediate files used in the pipeline, and the output files. (see Explanation of output files)

# Running TMP_comparative.py

When running TMP_comparative_docker.py you can either create the tsv files yourself ahead of time, or TMP_comparative_docker.py will prompt you to create them interactively. Either way, you must wait for TMP_emperical_docker.py to finish before using TMP_comparative_docker.py.

If you decide to enter the comparisons manually, you would run a command like this. If you need to use `sudo` to run docker add the `--sudo` flag.

`python TMP_comparative_docker.py -po test_data/run1_pairwise_output/ -mo test_data/run1_multi_output/ -r test_data/run1_output/`

 Then, you will be given a prompt like this for creating pairwise comparisons.

```
id	treatment	run
1	Dexamethasone	run1
2	Serum Free	run1
3	FBS	run1
***********************************
***********************************
***********************************
Now, enter the pairwise comparisons that you want to make
Enter the numbers corresponding to the treatments you want to compare
The first treatment entered will be the base, and the second will be the stimulated condition
Separate the two numbers with a comma e.g. "1,2"
Enter "done" when finished
Enter "menu" to see list again


Enter pairwise comparison starting with basal treatment e.g. "1,3" (Type "done" after entering all comparisons):
```
So in this case, if you wanted to compare Serum Free against FBS (with Serum Free as the baseline) you would enter `2,3`. Once you are done entering comparisons you would enter `done`.

You will see a similar prompt if you choose to also create multivariate comparisons interactively. 

If you create your comparisons interactively, they will automatically start running as soon as you finish entering them. 

If you created the tsv comparisons beforehand, like with pairwise_comparisons.tsv and multi_comparisons.tsv, you can run TMP_comparative.py with flags to point to the comparison tsvs. The command would look like this. If you need to use `sudo` to run docker add the `--sudo` flag.

`python TMP_comparative_docker.py -po test_data/run1_pairwise_output/ -mo test_data/run1_multi_output/ -p test_data/pairwise_comparisons.tsv -m test_data/multi_comparisons.tsv -r test_data/run1_output/`

Once you run TMP_comparative_docker.py the output files will be written to the `multi_results/` and `pairwise_results/` directories.
 

# Explanation of output files

## TMP_emperical_docker.py output

Each time you TMP_emperical_docker.py a new directory will be created in the directory provided by the `-ro` flag. The name of the new directory will be the name of the run, which can be specified with the `-r` flag. This new directory will contain intermediate files used for the pipeline and output files. Most of these files will be described in depth in the [in-depth explanation of the pipeline](https://github.com/JGEnglishLab/TRE-MPRA-Pipeline/wiki/In-Depth-Explanation-of-Pipeline). The main output is the `{run_name}__empirical_results.csv` file. 

The first two columns of `{run_name}__empirical_results.csv` will be the following
* `architecture` 
  * The name of the architecture
  * Architecture names follow this pattern
  * {TRE_name}-{TRE_variant_number}:{a unique id}, {Period}, {Spacer}, {Promoter}
  * For example ALX3-1:224, 1, set1, minCMV
* `controls`
  * A boolean stating if the architecture is a negative control or not.

After the first two columns, there will be one of each of the following columns for each of the treatments of your run.
* `mad.score_{treatment name}`
* `pval.empirical_{treatment name}`
* `pval.mad_{treatment name}`
* `pval.zscore_{treatment name}`
* `zscore_{treat name}`

## TMP_comparative_docker.py output

When you run TMP_comparative_docker.py the results will be stored in the directories provided by the `-mo` and `-po` flags. Each comparison will create two output files. The first one contains the results of the comparison, the second contains a list of architectures that were not present in the comparison. 

The file names for pairwise files will be in this format `{Basal Treatment}__{Basal Run}_vs_{Stimulated Treatment}__{Stimulated Run}.csv`
The file names for multivariate files will be in this format `{Treatment 1}__{Run 1}_vs_{Treatment 2}__{Run 2}_vs_{Treatment 3}__{Run 3}{...etc}.csv` 

The corresponding files that indicate which architectures were missing will be the same as the files above but with `__missing_architectures.csv` as the end of the file name. 


The columns of the pairwise results will be the following
* `statistic`
* `pval`
* `fdr`
* `df.test`
* `df.dna`
* `df.rna.full`
* `df.rna.red`
* `logFC`
* `architecture` 
  * The name of the architecture
  * Architecture names follow this pattern
  * {TRE_name}-{TRE_variant_number}:{a unique id}, {Period}, {Spacer}, {Promoter}
  * For example ALX3-1:224, 1, set1, minCMV


The columns of the multivariate results will be the following
* `statistic`
* `pval`
* `fdr`
* `df.test`
* `df.dna`
* `df.rna.full`
* `df.rna.red`
* `architecture` 
  * The name of the architecture
  * Architecture names follow this pattern
  * {TRE_name}-{TRE_variant_number}:{a unique id}, {Period}, {Spacer}, {Promoter}
  * For example ALX3-1:224, 1, set1, minCMV
