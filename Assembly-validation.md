Assembled transcripts might not always fully represent properly paired-end reads, as some transcripts may be fragmented or short and only one fragment read of a pair may align. To evaluate assembly quality, sequenced reads can be mapped back to the your assembled transcripts. Only well supported transcripts should be retained. 

**Map reads back to _de-novo_ assembly by using a set of [scripts](https://github.com/trinityrnaseq/trinityrnaseq/wiki/RNA-Seq-Read-Representation-by-Trinity-Assembly) integrated into [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki) as described below.**

First, make [Bowtie](http://bowtie-bio.sourceforge.net/index.shtml) available by using the ‘module load’ command. If Bowtie is not installed in your machine, you must [download it and install it](http://bowtie-bio.sourceforge.net/tutorial.shtml) on your own. 

    module load bioinfo-tools
    module load bowtie

Now, run the following, which uses the Bowtie software to align reads back to the transcriptome assembly:

    $TRINITY_HOME/util/bowtie_PE_separate_then_join.pl \
      --target Trinity.fasta \
      --seqType fq \
      --left left.100k.fastq --right right.100k.fastq \
      --aligner bowtie -- -p 2 --all --best --strata -m 300

This creates a 'bowtie_out/' subdirectory that contains a file named:
    
    bowtie_out.nameSorted.bam 

To get alignment statistics, just run the following:

    $TRINITY_HOME/util/SAM_nameSorted_to_uniq_count_stats.pl \
       bowtie_out/bowtie_out.nameSorted.bam

This will tell you how many sequenced reads are actually mapped back to your _de-novo_ assembly. Your transcriptome assembly should have at least ~70% of the reads mapped as 'proper pairs'. If this is not the case, deeper sequencing is needed. 

....................................

END OF THIS SECTION

....................................

Easy right? Next step: [Gene annotation](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/Gene-annotation)