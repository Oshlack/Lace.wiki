<p align="center">
<img src=https://github.com/Quarkins/SuperTranscript/blob/master/WikiFigs/Ribbon.png height=200 />  
</p>
Welcome to the Ribbon wiki!

The aim of this wiki is to provide the user a brief explanation of this tool and how to use it.

The aim of **Ribbon** is simple: from a group of transcripts, de novo contigs, reference sequence, long reads (or a mixture of all the above) to construct a single linear representation of the transcriptome (a **SuperTranscript**) containing all the bases from all the shorter sequences whilst preserving the ordering in which they come in the shorter trancsripts. 

**Installation**

There are two pre-requisites for Ribbon:

1. Anaconda for python3 (which will come with all necessary python packages) - https://www.continuum.io/downloads. 
2. BLAT v.35 (Download zip file and install as per README - https://users.soe.ucsc.edu/~kent/src/).

If you do not want to install anaconda or have another package manager for python. The packages you will require apart from python3 are (any version compatible with python3):
- pandas  
- networkx  
- numpy
- matplotlib

**The Algorithm**

The algorithm to construct the SuperTranscript came be conceptualized with the figure below:

[[https://github.com/Quarkins/SuperTranscript/blob/master/WikiFigs/Software_flow_v2.png]]

Breaking this down into steps:
**1)** Input a list of contigs/trancsripts and their sequence in a fasta file and a text file with the clustering information for which gene/cluster each transcript belongs to.

For each gene (or a defined cluster):  
**2)** Using BLAT (https://genome.ucsc.edu/FAQ/FAQblat.html) pairwise align each transcript in the cluster to find the regions  which overlap.  
**3)** Construct a directed graph, where each node is a base in one of the transcripts and the directed edge retains the ordering of the bases in each transcript. Using the pairwise alignments of all clusters merge shared bases (nodes) together.  
**4)** Simplify graph and remove all cycles in order to create a Directed Acyclic Graph (DAG), necessary for the next step.  
**5)** Topologically sort the nodes ( each node know is a string of bases from the original unsimplified graph) using Khan's algorithm, which will give a non-unique sorting of the bases.  
**6)** Extract the annotations (both SuperBlock style and transcript style)  

Example of a cycle break:

[[https://github.com/Quarkins/SuperTranscript/blob/master/WikiFigs/CycleBreak.png]]

**Annotations**  
Additionally, **Ribbon** can provide two complementary annotations of these SuperTranscripts:

**1)** An annotation by **Blocks** which are defined by matched overlapping parts of two or more of the contigs which build the  **SuperTranscript**, these are non-diverging paths on the graph. These **SuperBlocks** are thought of as exon like structures, in reality they can include fewer or greater number of bases than one exon from annotated genome.  
   
**2)** An annotation built from using the transcript coverage over the SuperTranscript. In other words, it annotates where the transcripts used to build the SuperTranscript map back to the SuperTranscript. 


**Visualisation**

The output of SuperTranscript is a fasta file and two annotation files (.gff). These can be easily read into the Integrative Genomics Viewer (IGV - https://www.broadinstitute.org/igv/) where one can easily view the read coverage of the SuperTranscript and the various annotations.

# Code Example

The files used in this example are find in the Examples folder of the repository.

**Producing a SuperTranscript**

    mkdir Test #Make Output directory
    python Ribbon.py Example/Example_genome.fasta Example/clusters.txt -o Test

Where _Genome.fasta_ if a fasta file which contains all the transcripts for all the genes/clusters you wish to construct a SueprTranscript for. _Clusters.txt_ is a text file containing two tab separated columns containing the transcript/contig name in the first column and the cluster/gene name in the second column (as is the output of Corset).

This runs in parallel mode (each gene can be run as a separate stand alone thread).

To get the help options simply type:  
    python Ribbon.py --help

    usage: Ribbon.py [-h] [--cores CORES] [--alternate] [--clear]
                 GenomeFile ClusterFile  

    positional arguments:  
      GenomeFile        The name of the fasta file containing all transcripts  
      ClusterFile       The name of the text file with the transcript to cluster
                    mapping  

    optional arguments:  
      -h, --help        show this help message and exit  
      --cores CORES     The number of cores you wish to run the job on (default =  
                    4)  
      --alternate, -aa  Create alternate annotations and create metrics on success  
                    of SuperTranscript Building  
      --maxTran MAXTRAN  Set a maximum for the number of transcripts from a
                     cluster to be included for building the SuperTranscript
                     (default=50). 
      --outputDir OUTPUTDIR, -o OUTPUTDIR
                        Output Directory

Note: By default all the fasta files and psl files required for the BLAT pair-wise allignment will be produced in the folder where your run in if not specified otherwise.   

The outputs of this script are:  
- A .fasta file containing all transcripts for each gene.  
- A .psl containing the pairwise alignment of all transcripts by blat per gene.  
- SuperDuper.fasta containing the SuperTranscript sequence per gene.  
- SuperDuper.gff The annotation for each SuperTranscript obtained from the overlap graph.
- SuperDuperTrans.gff The annotation of the transcripts on the SuperTranscript [Optional - if --alternate flag invoked]  
- LogOut.pdf A pdf documenting various metrics for assessing the quality of the SuperTranscript construction. [Optional]  

**Extracting the annotation of transcripts against the SuperTranscript**

Move into output directory:
    mv Test

Make the alternate annotation (if not called as flag in original ribbon running):

    python ../Checker.py SuperDuper.fasta

    usage: Checker.py [-h] [--cores CORES] SuperFile  

    positional arguments:  
      SuperFile      The name of the SuperDuper.fasta file created by  
                 SuperTranscript  

    optional arguments:  
      -h, --help     show this help message and exit   
      --cores CORES  The number of cores you wish to run the job on (default = 1)  

Outputs:
- SuperDuperTrans.gff The annotation of the transcripts on the SuperTranscript [Optional - if --alternate flag invoked]
- LogOut.pdf A pdf documenting various metrics for assessing the quality of the SuperTranscript construction.  


**IGV viewer**

To start IGV from the command line, simply type:
    igv
This will load igv (if you have it installed), then one simply has to load the SuperDuper.fasta file which contains the sequence for each gene. The sorted .bam files which contains the reads mapped to the SuperDuper.fasta and the annotation files, SuperDuper.gff and SuperDuper_trans.gff (remembering to expand them using a right click on the annotation object in igv and choosing expanded view mode).

**Viewing transcript coverage on SuperTranscript**

Another function which the Ribbon package includes is to view for a given gene the coverage of each transcript on the SuperTranscript. To run this script make sure to be in the same directory as SuperDuper.fasta.

    python ../STViewer.py GeneA

    usage: STViewer.py [-h] GeneName  

    positional arguments:  
      GeneName    The name of the gene whom you wish to view  

    optional arguments:  
      -h, --help  show this help message and exit  

Outputs:  
-Visualise.pdf - A pdf displaying the transcript coverage to the SuperTranscript.

# A suggested pipeline for deNovo assembled non-model organisms

**1)** Run a DeNovo assembly (e.g. with Trinity)  
**2)** Cluster the contigs into genes (e.g. Using Trinity or Corset)  
**3)** Build SuperTranscript and annotations.   
**4)** Map reads to SuperTranscript  
**5)** Sort and Index bam files (if want to view in IGV)  

**Further optional analyses**
- Extract Differential Expression at gene level (e.g. using Corset or DESeq, limma/voom)  
- Extract differential transcript/exon usage(e.g. with DEXseq or edgeR/voom/diffsplice)  
- Cryptic Cancer variants  