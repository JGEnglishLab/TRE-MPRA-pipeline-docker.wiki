# TMP_empirical_docker.py flags
### -ro (Required)
- Takes a path to a directory where you want the run results to be written
- The path to the directory can be direct or absolute
- If you are planning on running this multiple times you should store all the results in the same directory
- e.g. "-ro ../my_empirical_results/"

### -f (Required)
- Takes a path to the directory that holds the fastq files
- The path may be absolute or direct
- The fastq files inside the directory may be ".fq", ".fastq", ".fq.gz", or ".fastq.gz" files
- e.g. "-f ../sequence_data/19919_fq_files/"


### -t (Required)
- Takes a path to the treatment TSV
- The path may be absolute or direct
- Treatment TSV is used to pair sample numbers with treatment names
- The TSV must contain a "sample_number" column that contains integers and a "treatment" column that has the treatment names
- "treatment" column may not include any of the following characters ```#_%&{}<>*?/\$'!":@+`|=,``` or spaces
- The other columns are optional and won't change anything about the analysis.
  - We are using them in a downstream data visualization. If you don't plan on doing something like this you don't need to add those columns.
- No commas are allowed anywhere in the TSV
- At least one DNA sample must be present for the pipeline to work. All DNA samples should simply be labeled as "DNA"
- If you have multiple replicates of the same treatment they must be the same name
- See example of TSV below

```
sample_number   treatment   long_name   cell_type   time   concentration
1   SF   Serum Free   HEK   6 (hours)   Blank
2   SF   Serum Free   HEK   6 (hours)   Blank
3   SF   Serum Free   HEK   6 (hours)   Blank
4   ATP   ATP   HEK   6 (hours)   3 uM
5   Forsk   Forskolin   6 (hours)   4 uM
6   DNA   DNA   NA   NA   NA
7   DNA   DNA   NA   NA   NA
8   DNA   DNA   NA   NA   NA
```

- e.g. "-t ../19919_treatments.tsv

### -i
- Takes a path to an ignore file
- The path may be absolute or direct
- An ignore file may be used to specify which fastq files in the directories specified by -f and -d should be ignored
- Each file name should appear on a separate line
- See example of ignore file
```
19919X5_S5_L001_R2_001.fastq.gz
19919X5_S5_L001_R2_001.fastq.gz
undetermined.fq
undetermined.fq
```

- e.g. "-i ../ignore.txt"


### -dt 
- Takes a path to the DNA TSV
- The path can be absolute or direct
- DNA TSV is only required if more than one DNA sample is present in treatment TSV
- The DNA TSV is used to specify which DNA samples correspond to which RNA samples
- The DNA TSV must include this header
  - `DNA_sample_number	RNA_sample_number`
- The first column corresponds to DNA sample numbers, the second column corresponds to RNA sample numbers
- Each RNA sample must correspond to 1 and only 1 DNA sample
- If you had a treatment TSV that looked like the one above (see -t) you would create a DNA TSV like the one below
```
DNA_sample_number    RNA_sample_number
6   1
6   2
6   3
7   4
8   5
```
- This would mean the DNA from sample number 6 correspond to the Serum Free treatments, the DNA from sample 7 corresponds to the ATP treatment and the DNA from sample 8 corresponds to the Forskolin treatment.

    e.g. "-dt ../19919_dna_map.tsv

### -s 
- Takes a path to a Spike-in file
- The path can be absolute or direct
- Spike-in file should contain one spike in per-line
- Spike-in should be 24 nucleotides and only contain ATGC characters
- See example of a spike-in file.
```
TAAATATGCCTCAGCACCCTGCTG
AAGACGCGTCACAGACTTATAGAC
CGGAGACACTTAATAGCCTCTAAC
ATGTTAGTGAGTGTGCGAAGTAGG
```
- e.g. -s ../spike-in.txt
### -sr 
- Takes a string that will be used as a regular expression to extract sample numbers
- Default = "_S"
- If your file names looked like this 19919X42_S42_L001_R2_001.fastq.gz
- The default would call this file name to be sample number 42 because 42 directly follows "_S"
- If your file names looked like this 19919_sample_number_42_R1_L001.fastq.gz
- You would put " -sr sample_number_" to automatically detect the 42 as the sample number 
- Any numbers directly following the string that you provide will be read as the sample number
- In the case where not every fastq file follows the same pattern, TMP_empirical_docker.py will ask for manual user input for files that do not follow the pattern

- e.g. "-sr sample_number_"

### -d
- Takes a path to DNA fastq files
- The path may be absolute or direct    
- Sometimes you may not keep the DNA fastq files in the same location as your RNA fastq files
- This flag is only necessary if the directory specified by -f doesn't contain all the fastq files
- Use this flag to specify the path to the directory containing the fastq files for your DNA fastq files

- e.g. "-d ../sequence_data/19919_dna_fq_files/"

### -r
* Used to specify the name of the run
* The same string you enter here will be seen in the /runs directory
* The name may not include any of the following characters ```#_%&{}<>*?/\$'!":@+`|=,``` or spaces

- e.g. "-r 19919"

### -n 
- Takes an integer to specify the number of threads to be used by MPRAnalyze
- Default = 1
- e.g. "-n 40"

### --sudo
- Set this flag if you need to sudo permission to run docker 


# TMP_comparative_docker.py flags
### -po 
- Takes a path to a directory where you want the pairwise results to be written
- The path can be absolute or direct
- Default "./"
- e.g. "-po ../my_pairwise_results/

<!--### -mo
- Takes a path to a directory where you want the multivariate results to be written
- The path can be absolute or direct 
- Default "./"
- e.g. "-mo ../my_multi_results/"-->

### -r (Required)
- Takes a path to the directory that holds all the run output from TMP_empirical_docker.py
- The path can be absolute or direct
- Note this should be the same directory specified by the -ro flag from TMP_empirical_docker.py
- e.g. "-r ../runs_output/"

### -p  
- Takes a path to a tsv file containing pairwise comparisons
- The path may be absolute or direct
- If this flag is left blank TMP_comparative_docker.py will ask for user input to create the TSV
- If you make your own tsv you must use this header 
- `id	base_treatment	stim_treatment	base_run	stim_run`
- The id column should just contain a unique integer for each row
- See example below

```
id	base_treatment	stim_treatment	base_run	stim_run
1	Serum-Free	Marin-1	19664	20250
2	ADRB2-2	ADRB2-5	20250	20250
3	Marin-1	ADRB2-5	20250	20250
4	FBS	Marin-1	19664	20250
```

- e.g. "-p ../pairwise_comparisons.tsv"

<!--### -m 
- Takes a path to a tsv file containing multivariate comparisons
- The path can be absolute or direct
- If this flag is left blank TMP_comparative_docker.py will ask for user input to create the TSV
- If you make your own tsv you must use this header 
- `id	treatment	run`
- The id column should be used to specify the multivariate comparisons, for example if you wanted to compare treatments A, B and C against each other, you would give them all the same id
- See example below

```
id	treatment	run
1	Marin-1	20250
1	Marin-2	20250
1	Marin-3	20250
2	Serum Free	19664
2	ADRB2-2	20250
2	ADRB2-5	20250
3	Serum Free	19664
3	ADRB2-5	20250
3	Marin-3	20250
3	FBS	19664
```

- e.g. "-m ../multi_comparisons.tsv"-->

### -n
- Takes an integer to specify the number of threads to be used by MPRAnalyze
- Default = 1
- Note, if you provide too many this could cause the analysis to crash
- e.g. "-n 5"

### --sudo
- Set this flag if you need to sudo permission to run docker 
