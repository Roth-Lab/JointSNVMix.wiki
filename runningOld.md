# Overview #

Once JointSNVMix is installed it can be run quite simply. The required input files are bam files for the normal and tumour. The output will be a list of positions which are predicted to be somatic along with the joint genotype probabilities.

All commands can be followed by -h to print out the help.

## Basic Analysis ##
To run a JointSNVMix analysis there are three steps.

### Step 1 : Pre-processing ###
First we need to extract the count data from the BAM files. To do this execute

```
jsm.py jcnt REFERENCE_GENOME.fasta NORMAL.bam TUMOUR.bam OUT_FILE.jcnt --min_depth=4 --min_base_qual=30 --min_map_qual=30
```


---

  * REFERENCE\_GENOME.fasta is the path to the fasta file that the samples where aligned to. Note that the index file should be generated for the reference genome. This can be done using by running samtools as follows
> > `samtools faidx REFERENCE_GENOME.fasta`

  * NORMAL.bam is the bam file for the normal sample. The bam index file should be generated for this file and named NORMAL.bam.bai. This can be done by running
> > `samtools index NORMAL.bam`

  * TUMOUR.bam is the bam file for the tumour sample. As for the normal this file needs to be indexed.

  * OUTFILE.jcnt is the name of the output file that will be created. jcnt stands for joint counts, and is a binary file format for storing the count data efficiently.

  * --min\_depth=4 sets a minimum depth of 4 reads above quality thresholds in the normal and tumour in order to include a position for further analysis.

  * --min\_base\_qual=30 sets minimum base quality of 30 in order to count a base.

  * --min\_map\_qual=30 sets minimum mapping quality of 30 in order to count a base.


### Step 2 : Classification (JointSNVMix) ###
Now the data is pre-processed into a jcnt file we can run a JointSNVMix analysis. To do so execute

```
jsm.py binomial OUT_FILE.jcnt OUT_FILE.jsm --priors_file=CONFIG_DIR/joint_bin.priors.cfg --subsample_size=1000000
```


---

  * OUT\_FILE.jcnt is the jcnt file created in the previous step.

  * OUT\_FILE.jsm is output file to be created to store analysis results. jsm stands for joint snv mix and is a special binary file for storing the results of JointSNVMix analysis.

  * --priors\_file=CONFIG\_DIR/joint\_bin.priors.cfg points to a file containing the hyper-parameters of the prior distribution that will be used for training the model. By default the JointSNVMix software ships with a set of configuration files. These can be found in the uncompressed folder that was downloaded and contains setup.py. The folder is called config.

  * --subsample\_size=1000000 specifies that a random subsample of 1000000 points should be used to train. If this flag is not set, the entire data set will be used which may exhaust the memory of a standard desktop.

### Step 3 : Post-processing ###
Finally we need to extract the somatic sites from the OUTPUT.jsm file created in step 2 and write these to a text file. To do this execute

```
jsm.py call_somatics OUT_FILE.jsm SOMATICS.tsv --threshold=0.5
```


---


  * OUT\_FILE.jsm is the file created in the previous step.

  * SOMATICS.tsv is a file containing the sited predicted to be somatic along with various statistics about the sites. The file is tab delimited so it can be imported into any spreadsheet program.

  * --threshold=0.5 specifies that Prob(Somatic) should be greater than 0.5. Other values can also be used depending on the tradeoff between sensitivity and specificity that is desired.


## Advanced Usage ##

All analysis require the creation of a jcnt file, as done in step 1 above. However step 2 can be different, if another classifier is to be used.

### Step 1 : Pre-processing (Restricting to Certain Sites) ###

It is possible to generate jcnt files which contain only a certain subset of sites present in the bams. This can be particularly useful if you are interested in analysing only the coding sites of whole genome sequencing.

To do so you must create a file listing all the sites to include, each line should contain the chromose then a space then the position.

To use this option add the --position\_file=POSITIONS\_FILE.txt flag to the command for step 1 above.

### Step 2 : Classification (Fisher or Threshold) ###

To run an fisher analysis you can use the fisher command built into the package. To get help for this execute

> `jsm.py fisher -h`

Similarly you can use the threshold command to run a threshold based analysis, run
> `jsm.py threshold - h`
to get help.

Both the fisher and threshold methods are output directly to tsv files so there is no need to run step 3. Simply grep the outputted tsv file for the word "Somatic".

### Step 2 : Classification (SNVMix) ###
And independent SNVMix analysis can be run in almost the same was as JointSNVMix analysis. Step 3 given above must be performed in this case.

```
jsm.py binomial OUT_FILE.jcnt OUT_FILE.jsm --priors_file=CONFIG_DIR/joint_bin.priors.cfg --subsample_size=1000000 --model=independent
```


---

  * OUT\_FILE.jcnt is the jcnt file created in the previous step.

  * OUT\_FILE.jsm is output file to be created to store analysis results. jsm stands for joint snv mix and is a special binary file for storing the results of JointSNVMix analysis.

  * --priors\_file=CONFIG\_DIR/indep\_bin.priors.cfg points to a file containing the hyper-parameters of the prior distribution that will be used for training the model. This config file can be found in the same place as the JointSNVMix priors config file.

  * --subsample\_size=1000000 specifies that a random subsample of 1000000 points should be used to train. If this flag is not set, the entire data set will be used which may exhaust the memory of a standard desktop.

### Outputting a JSM file to text (TSV) ###
If you want to dump the entire jsm file into a text file you can excute

```
jsm.py jsm_to_tsv jsm_file_name tsv_file_name
```