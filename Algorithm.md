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
