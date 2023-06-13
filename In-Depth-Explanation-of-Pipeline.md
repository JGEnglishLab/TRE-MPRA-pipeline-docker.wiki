# Creating Snakemake files

Each time TMP_empirical.py is run. A new directory is created in the `runs/` directory that contains a Snakemake file, and all the necessary files and directories to run said Snakemake file. The following are the steps run by the Snakemake file.

## trim_fastqs

### input: file_info.csv
file_info.csv is created by TMP_empirical.py. It contains the path to each fastq file and a boolean stating if that file must be joined or not. TMP_empirical.py automatically finds which file names should be joined by looking for file names that are the same except for an `R1` vs. `R2`.

### output: fastqs_trimmed.txt
This is an empty text file to tell Snakemake that this step is complete.

### script: fastq_trim_SM.py
It loops through all of the files that will later be joined and trims them using trim_galore. Single-end read files will not be trimmed or joined. The point of the trimming is to ease the joining process.

## join_fastqs

### input: fastqs_trimmed.txt
Also uses a csv file names `joined_files/matching_names.csv` created by TMP_empirical.py. This file contains the names that will be used for joined files.
### output: fastqs_joined.txt
This is an empty text file to tell Snakemake that this step is complete.\
Also creates a directory called `un_files`. This contains files that have the un-joined reads from read 1 and read2.\
Also creates a csv file named `joined_files/merge_stats.csv`. This file contains the number of reads that were joined and the number of reads that were not joined from read 1 and read 2. 
### script: fastq_join_SM.py
Loops through files that need to be joined and joins them. The joined files are written in the `joined_files` directory.


## count_barcodes
### input: fastqs_joined.txt
### output: csv files in the `raw_counts/` directory
### script: count_barcodes_SM.py
Reads the first 24 nucleotides of each sequence in the fastq files to extract the barcodes. The barcodes are counted and recorded in the csv files.

## make_starcode_input
### input: the csvs from count_barcodes, finalBarcodeMap.csv and fatqs_joined.txt
The finalBarcodeMap.csv contains the barcodes mapped with each architecture 
### output: sample{}_mapped.tsv 
A tsv is created for each file. Each tsv has three columns, a barcode column, a count column (how many times did that barcode appear in the sample), and a boolean stating if that barcode is in the barcode map or not. 
### script: pre_process_SM.R
Writes above tsv files and checks if each barcode is in the dictionary.

## run_starcode
### input: sample{}_mapped.tsv
files from make_starcode_input
### output: sample{}_mapped_sc_out.tsv
The columns of the TSV are; the centroid barcode, the cumulative counts of every barcode in the cluster, and the clustered barcodes (separated by commas)
### starcode_SM.sh
Runs starcode on all of the tsv files to cluster barcodes with a Levenshtein distance of 1. 
 
## analyze_starcode
### input: sample{}_mapped_sc_out.tsv
### output: analyzed_out_sample{}_mapped_sc_out.tsv
### script: analyze_star_code_SM.py
Parses each of the starcode files. 
The columns of each of the analyzed columns include
* means 
  * contains the mean count of all of the barcodes in that cluster
* medians
  * contains the median count of all of the barcodes in that cluster
* totalCollapsed 
  * the number of barcodes in the cluster
* totalCounts
  * The aggregated counts for that cluster
* centroid
* centroidCounts
  * The count for the centroid
* centroid inMapped
  * a boolean stating if the centroid is in the map
* collapsedBarcodes
  * all the barcodes that were clustered to the centroid, (separated by commas)
* collapsedInMapped
  * a list of all the clustered barcodes (not the centroid) that are in the barcode map (separated by commas). If none of the collapsed barcodes are in the map then the value will be NULL
* architecturesMatch
  * If collapsedInMapped is NULL the value will be "Ignore". Otherwise, it is a boolean value stating if all of the barcodes from collapsedInMapped map to the same architecture as the centroid.


## make_dna_and_rna_samples
### input: analyzed_out_sample{}_mapped_sc_out.tsv, metaData.csv and finalBarcodeMap.csv
### output:
* run_descriptive_stats/
  * filtering_ratios.png\
Shows how many barcodes get filtered per sample.
  * type_ratios.png\
Shows the ratios of each type of cluster from starcode
  * spike_in_stats.png\
Shows the abundance of each spike-in. (If no spike-in file was provided it will be blank)
  * dna_per_barcode.png\
A histogram showing the number of DNA counts per barcode
  * pre_filtering_barcodes.csv\
Contains all of the barcodes before filtering out for type. Includes an RPM column
  * spike_in_stats.csv\
A csv containing general stats about the samples. Including some information on the spike-ins. (The spike in columns will be NA if no spike-in file was provided
* rna_dna_samples/
  * all_data_filtered.csv
  * dna_samples.csv
  * rna_samples.csv
### script: make_sample_files_SM.R
Starts by taking all of the analyzed starcode output and assigning a "type" for each cluster. 
* Cluster types
  * Type 1 = The centroid is in the barcode map, and none of the clustered barcodes are in the barcode map.
  * Type 1.2 = The centroid is in the barcode map, and one or more of the clustered barcodes are in the barcode map, but they all map to the same architecture.
  * Type 2 = The centroid is not in the barcode map and neither are the clustered barcodes.
  * Type 3 = The centroid is in the barcode map, and one or more of the clustered barcodes are in the barcode map, but they map to different architectures
  * Type 4 = The centroid was not in the barcode map, and one or more of the clustered barcodes are in the barcode map.

Type 1 and type 1.2 a kept, the rest are filtered, and not used in the rest of the analysis. 
Then creates; all_data_filtered.csv, dna_samples.csv, rna_samples.csv which are used for creating MPRAnalyze input.

## make_mpra_input
### input: all_data_filtered.csv, dna_samples.csv, 
### output: 
* mpra_input/
  * dna_depth.csv
  * rna_counts.csv
  * rna_depth_vals.csv
  * dna_depth_vals.csv
  * treatment_id.csv
  * col_annotations.csv
* metaData.csv
### script: make_mpra_input_SM.R
Creates the files needed to run MPRAnalyze

## create_alphas
### input: output from make_mpra_input
### output: {run_name}__empirical_results.csv
### script: run_empirical_SM.R
Runs MPRAnalyze to generate empirical results. 
