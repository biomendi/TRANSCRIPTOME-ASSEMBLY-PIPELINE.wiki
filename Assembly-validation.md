Assembled transcripts might not always fully represent properly paired-end reads, as some transcripts may be fragmented or short and only one fragment read of a pair may align. To evaluate assembly quality, sequenced reads can be mapped back to the your assembled transcripts. Only well supported transcripts should be retained. 

**You can validate your assemblies by using a set of [scripts](https://github.com/trinityrnaseq/trinityrnaseq/wiki/RNA-Seq-Read-Representation-by-Trinity-Assembly) integrated into [Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki).**

First, make [Bowtie](http://bowtie-bio.sourceforge.net/index.shtml) available by using the ‘module load’ command. If Bowtie is not installed in your machine, you must [download it and install it](http://bowtie-bio.sourceforge.net/tutorial.shtml) on your own. 

    module load bioinfo-tools
    module load bowtie

Now, run the following, which uses the Bowtie software to align reads back to the transcriptome assembly:

    $TRINITY_HOME/util/bowtie_PE_separate_then_join.pl \
      --target Trinity.fasta \
      --seqType fq \
      --left left.100k.fastq --right right.100k.fastq \
      --aligner bowtie -- -p 2 --all --best --strata -m 300

