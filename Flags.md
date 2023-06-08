# TMP_empirical_docker.py flags
### -ro --run_output (Required)
- Takes a path to a directory that will hold the results of each run. 
- If you are planning on running this multiple times you should store all the results in the same directory. 
- The path to the directory can be direct or absolute.
### -f --path_to_fq (Required)
* Used to specify the path to the dirctory containing the fastq files for your run
* The path may be absolute or direct
* The fastq files inside the directory may be ".fq", ".fastq", ".fq.gz", or ".fastq.gz" files

### -t --path_to_treatment_tsv (Required)
- Takes a path to the treatment TSV
- The path can be absolute or direct
- Treatment TSV is used to pair sample numbers with treatment names
- The first column should correspond to sample numbers
- The second column should correspond to treatment names
- At least one DNA sample must be present for the pipeline to work. All DNA samples should simply be labeled as "DNA"
- If you have multiple replicates of the same treatment they must be the same name
- The sample names may not include "_" "/" or "|" characters 
- The sample names may not include more than one consecutive space
- Do not include a header for your tsv file
- See example of TSV below

```
1   Serum Free
2   Serum Free
3   Serum Free
4   ATP
5   Forskolin
6   DNA
7   DNA
8   DNA
```

### -dt --path_to_dna_tsv
- Specify the path to the DNA TSV
- DNA TSV is only needed if more than one DNA sample is present in treatment TSV
- The DNA TSV is used to specify which DNA samples correspond to which RNA samples
- Do not include a header for your tsv file
- The first column corresponds to DNA sample numbers, the second column corresponds to RNA sample numbers
- Each RNA sample must correspond to 1 and only 1 DNA sample
- If you had a treatment TSV that looked like the one above (see -t) you would creat a DNA TSV like the one below
```
6   1
6   2
6   3
7   4
8   5
```
- This would mean the DNA from sample number 6 correspond to the Serum Free treatments, the DNA from sample 7 corresponds to the ATP treatment and the DNA from sample 8 corresponds to the Forskolin treatment.

### -s --path_to_spikein_file
- Used to specify a path to a file containing spike-in sequences
- Spike-in file should contain one spike in per-line
- Spike-in should be 24 nucleotides and only contain ATGC characters
- See example of a spike-in file.
```
TAAATATGCCTCAGCACCCTGCTG
AAGACGCGTCACAGACTTATAGAC
CGGAGACACTTAATAGCCTCTAAC
ATGTTAGTGAGTGTGCGAAGTAGG
```
### -sr --sample_number_regex
- Used to specify a regex to detect sample numbers from fastq file names
- By default, and number directly following "S" will be counted as the sample number.
- If your file names looked like this 19919X42_220722_A00421_0459_AHH3JFDRX2_S42_L001_R2_001.fastq.gz
- The default would call this file name to be sample number 42
- If your file names looked like this 19919_R1_L001_sample_number_42.fastq.gz
- You would put " -sr sample_number_" to automatically detect the 42 as the sample number 

### -d --path_to_DNA_fastq
- Sometimes you may not keep the DNA fastq files in the same location that your RNA fastq files
- Use this flag to specify the path to the directory containing the fastq files for your DNA samples

### -r --run_name
* Used to specify the name of the run
* The same string you enter here will be seen in the /runs directory
* The name may not incluc "_" or "/"

# TMP_comparative_docker.py flags
### -po --pairwise_output (Required)
### -mo --multi_output (Required)
### -r --runs_dir (Required)
### -p --pairwise_tsv 
### -m --multi_tsv
### -n --n_workers