**Annotations**  
Additionally, **Ribbon** can provide two complementary annotations of these SuperTranscripts:

**1)** An annotation by **Blocks** which are defined by matched overlapping parts of two or more of the contigs which build the  **SuperTranscript**, these are non-diverging paths on the graph. These **SuperBlocks** are thought of as exon like structures, in reality they can include fewer or greater number of bases than one exon from annotated genome.  
   
**2)** An annotation built from using the transcript coverage over the SuperTranscript. In other words, it annotates where the transcripts used to build the SuperTranscript map back to the SuperTranscript. 

**Visualisation**

The output of SuperTranscript is a fasta file and two annotation files (.gff). These can be easily read into the Integrative Genomics Viewer (IGV - https://www.broadinstitute.org/igv/) where one can easily view the read coverage of the SuperTranscript and the various annotations.

For example, one can use IGV to visualise DTU in a gene:

[[https://github.com/Quarkins/SuperTranscript/blob/master/WikiFigs/DTU.png]]