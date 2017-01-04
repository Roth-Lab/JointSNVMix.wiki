# Overview #

The JointSnvMix software package consists of a number of tools for calling somatic mutations in tumour/normal paired NGS data.

After installation the `jsm.py` command should be available on your system.

There are two subcommands `jsm.py classify` and `jsm.py train`. If you type these in a list of models available for use with each command will be presented.

# Classifiy #
The `classify` command is used for analysing tumour/normal paired data and computing the posterior probability for each of the nine joint genotypes for a pair of diploid genomes.

For more information on the output of this command see [output page](output.md).

Currently the following models are available.

  * snv\_mix\_one - Runs two separate SnvMix1 analysis and multiplies the resulting genotypes together to get joint genotype probabilities.
  * snv\_mix\_two - Runs two separate SnvMix2 analysis and multiplies the resulting genotypes together to get joint genotype probabilities.
  * joint\_snv\_mix\_one - Runs a JointSnvMix1 analysis.
  * joint\_snv\_mix\_two - Runs a JointSnvMix2 analysis
  * independent\_fisher - Runs a heuristic method using fisher exact tests on each sample and joins the results post-hoc.
  * joint\_fisher - Runs and independent Fisher analysis with a final step where the count data of putative somatic sites is compared to see if differs significantly. If not these sites are relabeled as wild type positions.
  * threshold - Runs a heuristic method based on thresholding variant allele frequencies in the tumour and normal separately and joins the results post-hoc.

Note that running `jsm.py classify MODEL -h` will show the help command for the given model.

I recommend using the `train` to learn the model parameters for models in the SnvMix family and then using these parameters for the `classify` command.

## snv\_mix\_one ##
This is a re-implementation of the SnvMix1 model published by Goya et. al. in 2010. The original model was designed for single samples so and additional step of multiplying the resultant genotype probabilities from the two samples is to get joint genotype probabilities.

```
usage: JointSNVMix classify snv_mix_one [-h] [--positions_file POSITIONS_FILE]
                                        [--min_base_qual MIN_BASE_QUAL]
                                        [--min_map_qual MIN_MAP_QUAL]
                                        reference_genome normal_bam tumour_bam
                                        parameter_file_name out_file_name

positional arguments:
  reference_genome      Path to reference genome fasta file.
  normal_bam            Path to BAM file for normal sample.
  tumour_bam            Path to BAM file for tumour sample.
  parameter_file_name   Path to file with the parameters to be used for
                        classification.
  out_file_name         Path to output file to be created. Output file will be
                        tab separated file with position information and class
                        labels.

optional arguments:
  -h, --help            show this help message and exit
  --positions_file POSITIONS_FILE
                        Path to a file containing a list of positions to
                        create use for analysis. Should be space separated
                        chrom pos. The same format as samtools.
  --min_base_qual MIN_BASE_QUAL
                        Remove bases with base quality lower than this.
                        Default is 10.
  --min_map_qual MIN_MAP_QUAL
                        Remove bases with mapping quality lower than this.
                        Default is 10.
```

## snv\_mix\_two ##
This is a re-implementation of the SnvMix2 model published by Goya et. al. in 2010. This model makes use of base and mapping qualities so no threshold needs to be set on these. The original model was designed for single samples so and additional step of multiplying the resultant genotype probabilities from the two samples is to get joint genotype probabilities.

```

usage: JointSNVMix classify snv_mix_two [-h] [--positions_file POSITIONS_FILE]
                                        reference_genome normal_bam tumour_bam
                                        parameter_file_name out_file_name

positional arguments:
  reference_genome      Path to reference genome fasta file.
  normal_bam            Path to BAM file for normal sample.
  tumour_bam            Path to BAM file for tumour sample.
  parameter_file_name   Path to file with the parameters to be used for
                        classification.
  out_file_name         Path to output file to be created. Output file will be
                        tab separated file with position information and class
                        labels.

optional arguments:
  -h, --help            show this help message and exit
  --positions_file POSITIONS_FILE
                        Path to a file containing a list of positions to
                        create use for analysis. Should be space separated
                        chrom pos. The same format as samtools.
```

## joint\_snv\_mix\_one ##
This is the JointSnvMix1 model which jointly analyses the tumour and normal sample.

```
usage: JointSNVMix classify joint_snv_mix_one [-h]
                                              [--positions_file POSITIONS_FILE]
                                              [--min_base_qual MIN_BASE_QUAL]
                                              [--min_map_qual MIN_MAP_QUAL]
                                              reference_genome normal_bam
                                              tumour_bam parameter_file_name
                                              out_file_name

positional arguments:
  reference_genome      Path to reference genome fasta file.
  normal_bam            Path to BAM file for normal sample.
  tumour_bam            Path to BAM file for tumour sample.
  parameter_file_name   Path to file with the parameters to be used for
                        classification.
  out_file_name         Path to output file to be created. Output file will be
                        tab separated file with position information and class
                        labels.

optional arguments:
  -h, --help            show this help message and exit
  --positions_file POSITIONS_FILE
                        Path to a file containing a list of positions to
                        create use for analysis. Should be space separated
                        chrom pos. The same format as samtools.
  --min_base_qual MIN_BASE_QUAL
                        Remove bases with base quality lower than this.
                        Default is 10.
  --min_map_qual MIN_MAP_QUAL
                        Remove bases with mapping quality lower than this.
                        Default is 10.
```

## joint\_snv\_mix\_two ##
This is the JointSnvMix2 model which jointly analyses the tumour and normal sample. This model incorporates probabilistic modelling of base and mapping qualities in the same way as SnvMix2.
```

sage: JointSNVMix classify joint_snv_mix_two [-h]
                                              [--positions_file POSITIONS_FILE]
                                              reference_genome normal_bam
                                              tumour_bam parameter_file_name
                                              out_file_name

positional arguments:
  reference_genome      Path to reference genome fasta file.
  normal_bam            Path to BAM file for normal sample.
  tumour_bam            Path to BAM file for tumour sample.
  parameter_file_name   Path to file with the parameters to be used for
                        classification.
  out_file_name         Path to output file to be created. Output file will be
                        tab separated file with position information and class
                        labels.

optional arguments:
  -h, --help            show this help message and exit
  --positions_file POSITIONS_FILE
                        Path to a file containing a list of positions to
                        create use for analysis. Should be space separated
                        chrom pos. The same format as samtools.
```

## indepdent\_fisher ##
This is simple heuristic which uses Fisher's exact test to see if the frequency of the B allele at a position differs from that expected due to random noise. Sites which differ significantly from null distribution are the classified as AB or BB depending on the B allele frequency. This is performed in both the normal and tumour and the predicted genotypes are joined post-hoc.

```
usage: JointSNVMix classify independent_fisher [-h]
                                               [--positions_file POSITIONS_FILE]
                                               [--min_base_qual MIN_BASE_QUAL]
                                               [--min_map_qual MIN_MAP_QUAL]
                                               [--min_var_freq MIN_VAR_FREQ]
                                               [--hom_var_freq HOM_VAR_FREQ]
                                               [--p_value_threshold P_VALUE_THRESHOLD]
                                               [--expected_error_rate EXPECTED_ERROR_RATE]
                                               [--min_var_depth MIN_VAR_DEPTH]
                                               reference_genome normal_bam
                                               tumour_bam out_file_name

positional arguments:
  reference_genome      Path to reference genome fasta file.
  normal_bam            Path to BAM file for normal sample.
  tumour_bam            Path to BAM file for tumour sample.
  out_file_name         Path to output file to be created. Output file will be
                        tab separated file with position information and class
                        labels.

optional arguments:
  -h, --help            show this help message and exit
  --positions_file POSITIONS_FILE
                        Path to a file containing a list of positions to
                        create use for analysis. Should be space separated
                        chrom pos. The same format as samtools.
  --min_base_qual MIN_BASE_QUAL
                        Remove bases with base quality lower than this.
                        Default is 10.
  --min_map_qual MIN_MAP_QUAL
                        Remove bases with mapping quality lower than this.
                        Default is 10.
  --min_var_freq MIN_VAR_FREQ
                        Minimum frequency for declaring a site a variant.
  --hom_var_freq HOM_VAR_FREQ
                        Minimum frequency to decalare genotype BB.
  --p_value_threshold P_VALUE_THRESHOLD
                        Significance threshold for declaring a site
                        heterozygous in tumour.
  --expected_error_rate EXPECTED_ERROR_RATE
                        Expected error rate of base miscalls.
  --min_var_depth MIN_VAR_DEPTH
                        Sites with fewer variant reads in the tumour than this
                        will always be called reference.
```

## joint\_fisher ##
This is another heuristic method. First the independent\_fisher method is used to classify positions. Next positions which are putatively predicted as somatic mutations have the count data from the normal and tumour compared using a two tailed Fisher exact test. If the counts are not significantly different the position is relabeled as a wildtype position.

```

usage: JointSNVMix classify joint_fisher [-h]
                                         [--positions_file POSITIONS_FILE]
                                         [--min_base_qual MIN_BASE_QUAL]
                                         [--min_map_qual MIN_MAP_QUAL]
                                         [--min_var_freq MIN_VAR_FREQ]
                                         [--hom_var_freq HOM_VAR_FREQ]
                                         [--p_value_threshold P_VALUE_THRESHOLD]
                                         [--expected_error_rate EXPECTED_ERROR_RATE]
                                         [--min_var_depth MIN_VAR_DEPTH]
                                         reference_genome normal_bam
                                         tumour_bam out_file_name

positional arguments:
  reference_genome      Path to reference genome fasta file.
  normal_bam            Path to BAM file for normal sample.
  tumour_bam            Path to BAM file for tumour sample.
  out_file_name         Path to output file to be created. Output file will be
                        tab separated file with position information and class
                        labels.

optional arguments:
  -h, --help            show this help message and exit
  --positions_file POSITIONS_FILE
                        Path to a file containing a list of positions to
                        create use for analysis. Should be space separated
                        chrom pos. The same format as samtools.
  --min_base_qual MIN_BASE_QUAL
                        Remove bases with base quality lower than this.
                        Default is 10.
  --min_map_qual MIN_MAP_QUAL
                        Remove bases with mapping quality lower than this.
                        Default is 10.
  --min_var_freq MIN_VAR_FREQ
                        Minimum frequency for declaring a site a variant.
  --hom_var_freq HOM_VAR_FREQ
                        Minimum frequency to decalare genotype BB.
  --p_value_threshold P_VALUE_THRESHOLD
                        Significance threshold for declaring a site
                        heterozygous in tumour.
  --expected_error_rate EXPECTED_ERROR_RATE
                        Expected error rate of base miscalls.
  --min_var_depth MIN_VAR_DEPTH
                        Sites with fewer variant reads in the tumour than this
                        will always be called reference.
```

## threshold ##
This is simple heuristic which sets a threshold on b allele frequencies, above which a site is declared a variant. This is done in both the normal and tumour and the results are joined post-hoc.

```
usage: JointSNVMix classify threshold [-h] [--positions_file POSITIONS_FILE]
                                      [--min_base_qual MIN_BASE_QUAL]
                                      [--min_map_qual MIN_MAP_QUAL]
                                      [--normal_threshold NORMAL_THRESHOLD]
                                      [--tumour_threshold TUMOUR_THRESHOLD]
                                      reference_genome normal_bam tumour_bam
                                      out_file_name

positional arguments:
  reference_genome      Path to reference genome fasta file.
  normal_bam            Path to BAM file for normal sample.
  tumour_bam            Path to BAM file for tumour sample.
  out_file_name         Path to output file to be created. Output file will be
                        tab separated file with position information and class
                        labels.

optional arguments:
  -h, --help            show this help message and exit
  --positions_file POSITIONS_FILE
                        Path to a file containing a list of positions to
                        create use for analysis. Should be space separated
                        chrom pos. The same format as samtools.
  --min_base_qual MIN_BASE_QUAL
                        Remove bases with base quality lower than this.
                        Default is 10.
  --min_map_qual MIN_MAP_QUAL
                        Remove bases with mapping quality lower than this.
                        Default is 10.
  --normal_threshold NORMAL_THRESHOLD
                        Threshold for declaring a site homozygous in normal.
                        Default is 0.05.
  --tumour_threshold TUMOUR_THRESHOLD
                        Threshold for declaring a site homozygous in tumour.
                        Default is 0.05.
```

# Train #
The SnvMix family of models are complete generative models of the data. As such the model parameters can be learned using the Expectation Maximisation (EM) algorithm. The `train` command allows this to be done.

All methods require that a file with the parameters for the prior densities, and an initial set of parameters be passed in. Templates for these files can be found in the config/ directory which ships with the package. If you are unsure about setting the priors or parameter values these files should suffice.

The `train` command will produce a parameters file suitable for use with the classification command. Training is highly recommended to achieve optimal performance when using SnvMix based model.

To reduce memory consumption all subcommands of `train` take an optional `--skip-size` flag. This is the number of positions to skip over before sampling a position for the training set. Smaller values will lead to larger training sets which will require more memory, but should yield better parameter estimates.

All subcommands of `train` also take optional parameters for minimum depth a position has in the tumour and normal to be used for training. Higher depth sites should give more robust estimates of the parameters. The default values of these are likely fine.

## snv\_mix\_one ##
```
usage: JointSNVMix train snv_mix_one [-h] [--positions_file POSITIONS_FILE]
                                     [--min_normal_depth MIN_NORMAL_DEPTH]
                                     [--min_tumour_depth MIN_TUMOUR_DEPTH]
                                     [--max_iters MAX_ITERS]
                                     [--skip_size SKIP_SIZE]
                                     [--convergence_threshold CONVERGENCE_THRESHOLD]
                                     [--min_base_qual MIN_BASE_QUAL]
                                     [--min_map_qual MIN_MAP_QUAL]
                                     reference_genome normal_bam tumour_bam
                                     priors_file_name
                                     initial_parameter_file_name
                                     parameter_file_name

positional arguments:
  reference_genome      Path to reference genome fasta file.
  normal_bam            Path to BAM file for normal sample.
  tumour_bam            Path to BAM file for tumour sample.
  priors_file_name      Path to a file with priors for the model parameters.
  initial_parameter_file_name
                        Path to a file with initial parameter values for the
                        model.
  parameter_file_name   Path to file where the estimated parameters will be
                        written to.

optional arguments:
  -h, --help            show this help message and exit
  --positions_file POSITIONS_FILE
                        Path to a file containing a list of positions to
                        create use for analysis. Should be space separated
                        chrom pos. The same format as samtools.
  --min_normal_depth MIN_NORMAL_DEPTH
                        Minimum depth of coverage in normal sample for a site
                        to be eligible for use in training set. Default 10
  --min_tumour_depth MIN_TUMOUR_DEPTH
                        Minimum depth of coverage in tumour sample for a site
                        to be eligible for use in training set. Default 10
  --max_iters MAX_ITERS
                        Maximum number of iterations to used for training
                        model. Default 1000
  --skip_size SKIP_SIZE
                        When subsampling will skip over this number of
                        position before adding a site to the subsample. Larger
                        values lead to smaller subsample data sets with faster
                        training and less memory. Smaller values should lead
                        to better parameter estimates. Default is 100.
  --convergence_threshold CONVERGENCE_THRESHOLD
                        Convergence threshold for EM training. Once the change
                        in objective function is below this value training
                        will end. Defaul 1e-6
  --min_base_qual MIN_BASE_QUAL
                        Remove bases with base quality lower than this.
                        Default is 10.
  --min_map_qual MIN_MAP_QUAL
                        Remove bases with mapping quality lower than this.
                        Default is 10.
```

## snv\_mix\_two ##
```

usage: JointSNVMix train snv_mix_two [-h] [--positions_file POSITIONS_FILE]
                                     [--min_normal_depth MIN_NORMAL_DEPTH]
                                     [--min_tumour_depth MIN_TUMOUR_DEPTH]
                                     [--max_iters MAX_ITERS]
                                     [--skip_size SKIP_SIZE]
                                     [--convergence_threshold CONVERGENCE_THRESHOLD]
                                     reference_genome normal_bam tumour_bam
                                     priors_file_name
                                     initial_parameter_file_name
                                     parameter_file_name

positional arguments:
  reference_genome      Path to reference genome fasta file.
  normal_bam            Path to BAM file for normal sample.
  tumour_bam            Path to BAM file for tumour sample.
  priors_file_name      Path to a file with priors for the model parameters.
  initial_parameter_file_name
                        Path to a file with initial parameter values for the
                        model.
  parameter_file_name   Path to file where the estimated parameters will be
                        written to.

optional arguments:
  -h, --help            show this help message and exit
  --positions_file POSITIONS_FILE
                        Path to a file containing a list of positions to
                        create use for analysis. Should be space separated
                        chrom pos. The same format as samtools.
  --min_normal_depth MIN_NORMAL_DEPTH
                        Minimum depth of coverage in normal sample for a site
                        to be eligible for use in training set. Default 10
  --min_tumour_depth MIN_TUMOUR_DEPTH
                        Minimum depth of coverage in tumour sample for a site
                        to be eligible for use in training set. Default 10
  --max_iters MAX_ITERS
                        Maximum number of iterations to used for training
                        model. Default 1000
  --skip_size SKIP_SIZE
                        When subsampling will skip over this number of
                        position before adding a site to the subsample. Larger
                        values lead to smaller subsample data sets with faster
                        training and less memory. Smaller values should lead
                        to better parameter estimates. Default is 100.
  --convergence_threshold CONVERGENCE_THRESHOLD
                        Convergence threshold for EM training. Once the change
                        in objective function is below this value training
                        will end. Defaul 1e-6
```

## joint\_snv\_mix\_one ##
```

usage: JointSNVMix train joint_snv_mix_one [-h]
                                           [--positions_file POSITIONS_FILE]
                                           [--min_normal_depth MIN_NORMAL_DEPTH]
                                           [--min_tumour_depth MIN_TUMOUR_DEPTH]
                                           [--max_iters MAX_ITERS]
                                           [--skip_size SKIP_SIZE]
                                           [--convergence_threshold CONVERGENCE_THRESHOLD]
                                           [--min_base_qual MIN_BASE_QUAL]
                                           [--min_map_qual MIN_MAP_QUAL]
                                           reference_genome normal_bam
                                           tumour_bam priors_file_name
                                           initial_parameter_file_name
                                           parameter_file_name

positional arguments:
  reference_genome      Path to reference genome fasta file.
  normal_bam            Path to BAM file for normal sample.
  tumour_bam            Path to BAM file for tumour sample.
  priors_file_name      Path to a file with priors for the model parameters.
  initial_parameter_file_name
                        Path to a file with initial parameter values for the
                        model.
  parameter_file_name   Path to file where the estimated parameters will be
                        written to.

optional arguments:
  -h, --help            show this help message and exit
  --positions_file POSITIONS_FILE
                        Path to a file containing a list of positions to
                        create use for analysis. Should be space separated
                        chrom pos. The same format as samtools.
  --min_normal_depth MIN_NORMAL_DEPTH
                        Minimum depth of coverage in normal sample for a site
                        to be eligible for use in training set. Default 10
  --min_tumour_depth MIN_TUMOUR_DEPTH
                        Minimum depth of coverage in tumour sample for a site
                        to be eligible for use in training set. Default 10
  --max_iters MAX_ITERS
                        Maximum number of iterations to used for training
                        model. Default 1000
  --skip_size SKIP_SIZE
                        When subsampling will skip over this number of
                        position before adding a site to the subsample. Larger
                        values lead to smaller subsample data sets with faster
                        training and less memory. Smaller values should lead
                        to better parameter estimates. Default is 100.
  --convergence_threshold CONVERGENCE_THRESHOLD
                        Convergence threshold for EM training. Once the change
                        in objective function is below this value training
                        will end. Defaul 1e-6
  --min_base_qual MIN_BASE_QUAL
                        Remove bases with base quality lower than this.
                        Default is 10.
  --min_map_qual MIN_MAP_QUAL
                        Remove bases with mapping quality lower than this.
                        Default is 10.
```

## joint\_snv\_mix\_two ##
```

usage: JointSNVMix train joint_snv_mix_two [-h]
                                           [--positions_file POSITIONS_FILE]
                                           [--min_normal_depth MIN_NORMAL_DEPTH]
                                           [--min_tumour_depth MIN_TUMOUR_DEPTH]
                                           [--max_iters MAX_ITERS]
                                           [--skip_size SKIP_SIZE]
                                           [--convergence_threshold CONVERGENCE_THRESHOLD]
                                           reference_genome normal_bam
                                           tumour_bam priors_file_name
                                           initial_parameter_file_name
                                           parameter_file_name

positional arguments:
  reference_genome      Path to reference genome fasta file.
  normal_bam            Path to BAM file for normal sample.
  tumour_bam            Path to BAM file for tumour sample.
  priors_file_name      Path to a file with priors for the model parameters.
  initial_parameter_file_name
                        Path to a file with initial parameter values for the
                        model.
  parameter_file_name   Path to file where the estimated parameters will be
                        written to.

optional arguments:
  -h, --help            show this help message and exit
  --positions_file POSITIONS_FILE
                        Path to a file containing a list of positions to
                        create use for analysis. Should be space separated
                        chrom pos. The same format as samtools.
  --min_normal_depth MIN_NORMAL_DEPTH
                        Minimum depth of coverage in normal sample for a site
                        to be eligible for use in training set. Default 10
  --min_tumour_depth MIN_TUMOUR_DEPTH
                        Minimum depth of coverage in tumour sample for a site
                        to be eligible for use in training set. Default 10
  --max_iters MAX_ITERS
                        Maximum number of iterations to used for training
                        model. Default 1000
  --skip_size SKIP_SIZE
                        When subsampling will skip over this number of
                        position before adding a site to the subsample. Larger
                        values lead to smaller subsample data sets with faster
                        training and less memory. Smaller values should lead
                        to better parameter estimates. Default is 100.
  --convergence_threshold CONVERGENCE_THRESHOLD
                        Convergence threshold for EM training. Once the change
                        in objective function is below this value training
                        will end. Defaul 1e-6
```