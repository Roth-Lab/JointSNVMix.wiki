# Installing JointSNVMix #

## Download ##

The source code implemented in Python is available under an open source license. The software can be downloaded from the [downloads](http://code.google.com/p/joint-snv-mix/downloads/list) page. Currently Linux is supported.

## Dependencies ##
Though not explicitly required by the JointSNVMix software, [samtools](http://samtools.sourceforge.net/) can be useful for creating bam, bam index and fasta index files that are required by JointSNVMix.

Before installing the software the following libraries are required.

  * [Python](http://www.python.org) >= 2.7
  * [Cython](http://cython.org) >= 0.13
  * [Pysam](http://code.google.com/p/pysam) == 0.5.0 (Currently a bug limits support to this version)

## Installing Joint SNV Mix ##
Once all dependencies have been installed JointSNVMix can be installed as follows.

  * tar -zxvf JointSNVMix-x.y.z.tar.gz
  * cd JointSNVMix-x.y.z
  * python setup.py install

There is also config/ folder alongside the setup.py file. This folder contains example priors, and parameters files for running the JointSNVMix software. It may be useful to copy this somewhere easily accessible.