# Installing JointSNVMix #

## Download ##

The source code implemented in Python is available under an open source license. The software can be downloaded from the [downloads](http://code.google.com/p/joint-snv-mix/downloads/list) page. Currently Linux is supported.

## Dependencies ##
Though not explicitly required by the JointSNVMix software, [samtools](http://samtools.sourceforge.net/) can be useful for creating bam, bam index and fasta index files that are required by JointSNVMix.

Before installing the software the following libraries are required.

  * [Python](http://www.python.org) >= 2.7
  * [Numpy](http://numpy.scipy.org) >= 1.5.1
  * [Scipy](http://www.scipy.org) >= 0.9
  * [fisher](http://pypi.python.org/pypi/fisher/) >= 0.1.4
  * [Pytables](http://www.pytables.org/moin) >= 2.2
  * [Pysam](http://code.google.com/p/pysam) >= 0.4.1

## Advanced Dependency Installation ##

If you are having problems running the software these can often be caused by conflicting libraries. One method to solve this problem is to use the [virtualenv](http://pypi.python.org/pypi/virtualenv/1.5.2) package for python.

The virtualenv python package can greatly simplify the installation of this software. It allows you to maintain a self contained version of Python which prevents conflicts with installed libraries and keeps your original system safe.

If you go this route, download virtualenv. You can then create your virtual environment using the --no-site-package flag. This will create a completely bare Python installation which you can install the above dependencies into.

## Installing Joint SNV Mix ##

Once all dependencies have been installed JointSNVMix can be installed as follows.

  * tar -zxvf JointSNVMix-x.y.z.tar.gz
  * cd JointSNVMix-x.y.z
  * python setup.py install

There is also config/ folder alongside the setup.py file. This folder contains example priors, and parameters files for running the JointSNVMix software. It may be useful to copy this somewhere easily accessible.