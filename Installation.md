There are two pre-requisites for Ribbon:

1. Anaconda for python3 (which will come with all necessary python packages) - https://www.continuum.io/downloads. 
2. BLAT v.35 (Download zip file and install as per README - https://users.soe.ucsc.edu/~kent/src/).

Optionally for BLAT:
If using OSX and have homebrew setup:
    brew install homebrew/science/blat 
If you have conda setup:
    conda install --channel hhtps://conda.anaconda.org/bioconda blat

If you do not want to install anaconda or have another package manager for python. The packages you will require apart from python3 are (any version compatible with python3):
- pandas  
- networkx  
- numpy
- matplotlib