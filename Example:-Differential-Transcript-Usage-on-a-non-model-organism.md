#Introduction

On this wiki page, the aim is to go through how a differential transcript usage analysis of a non-model organism might look like from start to finish.  

If you don't want to go into the gruesome details, here is the short summary of what to do.

**Quick Overview:**

1. DeNovo assemble raw reads into contigs (e.g with [Trinity](https://github.com/trinityrnaseq/trinityrnaseq))
2. Cluster contigs (e.g. with [Corset](https://github.com/Oshlack/Corset/wiki))
3. Construct superTranscripts (e.g with Lace)
4. Map reads to superTranscriptome (e.g. with [STAR](https://github.com/alexdobin/STAR))
5. Count reads per exon/block feature (e.g. with [featureCounts](http://bioinf.wehi.edu.au/featureCounts/))
6. Run DTU analysis on counts.txt (e.g. [DexSeq2](http://www.bioconductor.org/packages/2.10/bioc/html/DEXSeq.html) or diffSplice in [limma](https://bioconductor.org/packages/release/bioc/html/limma.html) packages)


#Step 1: Get the data

There are not many public datasets with non-model organisms with alternative transcript usage, this particular dataset is for an experiment on a Goat comparing controls to starved goats.

We just download three samples of each condition from SRA:

    fastq-dump --defline-seq '@$sn[_$rn]/$ri' --split-files  SRR1568102 # Healthy Goat :)
    fastq-dump --defline-seq '@$sn[_$rn]/$ri' --split-files  SRR1568093 # Healthy Goat :)
    fastq-dump --defline-seq '@$sn[_$rn]/$ri' --split-files  SRR1568096 # Healthy Goat :)

    fastq-dump --defline-seq '@$sn[_$rn]/$ri'  --split-files  SRR1568094 # Starved Goat :(
    fastq-dump --defline-seq '@$sn[_$rn]/$ri'  --split-files  SRR1568097 # Starved Goat :(
    fastq-dump --defline-seq '@$sn[_$rn]/$ri'  --split-files  SRR1568101 # Starved Goat :(    

#Step 2: DeNovo Assemble contigs using Trinity (or some other assembly program)

    #Group all samples into one (this allows for a better de novo assembly)
    cat *_1.fastq | sed 's/ HWI/\/1 HWI/g' > all_1.fastq

    #Trinitise
    Trinity --max_memory 20G --CPU 16  -seqType fq --single all_1.fastq  --full_cleanup
    mv trinity_out_dir.Trinity.fasta Trinity.fasta
    rm all_1.fastq #Remove fastq file 

#Step 3: Clustering with Corset (or something else)

[Alternatively]
Rather than clustering with Corset one could use the clustering already done in the Trinity step previous (Where each contig is assigned a cluster and the fasta files are given as TRINITY_<contig_id>_<cluster_id>. I made a little script to produce the clusters.txt file need by Lace by extracting contig and cluster name from the Trinity.fasta output. 
Simply run: 

    python Extract_Trinity_Cluster.py Trinity.fasta

__Extract_Trinity_Cluster.py:__

    import sys
    if(len(sys.argv) < 2):
        print("Please include name of Trinity fasta file you wish to parse")
        sys.exit()
    f = open(sys.argv[1],'r') #open file
    fw = open('clusters.txt','w') #open file to write to

    for line in f:
        if('>' in line):
                contig_name = line.split()[0].lstrip('>')
                temp = (line.lstrip('>')).split()[0].split('_')
                cluster_name = "_".join([temp[2],temp[3],temp[4]])
                fw.write(contig_name + "\t" + cluster_name + "\n")

        else:
                continue

    fw.close()
    f.close()

However i don't recommend this path since from my experience the Trinity clustering isn't as good as the Corset clustering, often one gets many, many more clusters than Corset.

## Step 3a: Map reads to contigs using STAR (or some other mapper)

This is necessary for the clustering which we will do later with Corset. Here we will do a simple one pass STAR mapping for the examples sake since it is a small dataset, but if you want to be more precise do a 2-pass mapping.

    #First Index
    starindex="STAR_Trin_Index"
    mkdir $starindex
    #N.B. Since the transcriptome is rather small we have to limit the index by (--genomeSAindexNbases to 2,4,6,8 see STAR manual)
    STAR --runMode genomeGenerate --runThreadN 16 --genomeDir STAR_Trin_Index --genomeFastaFiles Trinity.fasta --genomeSAindexNbases 2

    #Now map each files with just a simple 1 pass
    outdir="Map_Trinity"
    mkdir $outdir
    ls *.fastq | rev | cut -c 9- | rev | uniq > myfiles #Just get prefix to
    for i in `cat myfiles`; do
        echo "Performing alignment on file $i"
        STAR --genomeDir $starindex \
        --readFilesIn "$i"_1.fastq \
        --outFileNamePrefix $outdir/"$i" \
        --outSAMtype BAM Unsorted --runThreadN 20;
    done   

##Step 3b : Run Corset to cluster
    for FILE in `ls Map_Trinity/*.bam`; do
        /home/anthonyh/corset-1.05-linux64/corset -r true-stop $FILE &
    done
    wait
    corset -g 1,1,1,1,1 -n A1,A1,A1,B1,B1 -i corset *.corset-reads #Here we pretend all samples are from the same group so that no sepeartion of clusters due to DE will take place

#Step 4: Create your superTranscripts using Lace

Here we now have DeNovo assembled contigs, _Trinity.fasta_ from our raw reads as well as a _clusters.txt_ file with information about how the contigs cluster together. These are our inputs to Lace.

    mkdir GoatLace
    python Lace.py Trinity.fasta clusters.txt -o GoatLace/

#Step 5: Map reads to superTranscriptome using STAR

Now we need to map reads to the superTranscriptome, again for the examples sake we just do a 1-pass STAR mapping.

    #First Index
    starindex="STAR_ST_Index"
    mkdir $starindex
    #N.B. Since the transcriptome is rather small we have to limit the index by (--genomeSAindexNbases to 2,4,6,8 see STAR manual)
    STAR --runMode genomeGenerate --runThreadN 16 --genomeDir $starindex --genomeFastaFiles GoatLace/SuperDuper.fasta --    genomeSAindexNbases 4

    #Now map each files with just a simple 1 pass
    outdir="Map_ST"
    mkdir $outdir
    ls *.fastq | rev | cut -c 9- | rev | uniq > myfiles #Just get prefix to
    for i in `cat myfiles`; do
        echo "Performing alignment on file $i"
        STAR --genomeDir $starindex \
        --readFilesIn "$i"_1.fastq \
        --outFileNamePrefix $outdir/"$i" \
        --outSAMtype BAM Unsorted --runThreadN 20;
    done

#Step 6: Construct dynamic blocks annotation [Optional]

As an alternate annotation strategy one can create dynamic blocks which makes a block based on the split reads aligned to the superTranscriptome using a python script packaged with Lace, this script works with Sj.out.tab default output of STAR.

    cd Map_ST
    cat *SJ.out.tab > SJ.out.tab
    python /mnt/storage/anthonyh/Lace/Mobius.py SJ.out.tab ../GoatLace/SuperDuper.fasta
    
#Step 7: Sort and Index bam files [Optional]

You will notice that in the STAR output i explicitly tell STAR to output the bam files as unsorted. This makes the STAR alignment faster as well as the counting of reads per feature (exon/gene) in the next step. However we need to sort and index if we want to view the bams and annotation in IGV.

    #sort
    samtools sort SRR1568093Aligned.out.bam SRR1568093Aligned.out.sorted
    samtools sort SRR1568094Aligned.out.bam SRR1568094Aligned.out.sorted
    samtools sort SRR1568096Aligned.out.bam SRR1568096Aligned.out.sorted
    samtools sort SRR1568101Aligned.out.bam SRR1568101Aligned.out.sorted
    samtools sort SRR1568102Aligned.out.bam SRR1568102Aligned.out.sorted

    #index
    samtools index SRR1568093Aligned.out.sorted.bam
    samtools index SRR1568094Aligned.out.sorted.bam
    samtools index SRR1568101Aligned.out.sorted.bam
    samtools index SRR1568101Aligned.out.sorted.bam
    samtools index SRR1568102Aligned.out.sorted.bam

#Step 8: Count reads per feature

So for a differential exon usage analysis we need to count how many reads per block, so we provide our SuperDuper.gff annotation file and specify to count by exon (-f) and handle double counting and reads which overlap multiple blocks (-B -O --fraction):

    mkdir Counts
    featureCounts -T 20 -p -B -O --fraction -a SuperDuper.gff  -f -o Counts/counts.txt *.out.bam

#Step 9: Run your DTU pipeline

Now you can run you standard DTU pipeline, i recommend DexSeq or DiffSplice in BioConductor on the counts.txt file. (_There is a DexSeq script to do a standard analysis which is supplementary to the superTranscript paper_). In this particular test dataset we don't actual find any significant DTU.

