[Gene annotation](https://en.wikipedia.org/wiki/Genome_project#Genome_annotation) is the process of attaching biological information to sequences. The basic level of annotation is using BLAST for finding similarities, and then annotating genomes based on that. However, nowadays more and more additional information is added to the annotation pipeline. **To automatically annotate your transcripts use [Trinotate](https://trinotate.github.io/) :**

***

**Software needed:**

* `Trinotate`: [Transcriptome Functional Annotation and Analysis](https://trinotate.github.io/)
* `Trinity`: [RNA-Seq de novo transcriptome assembly](https://github.com/trinityrnaseq/trinityrnaseq/wiki)
* `TransDecoder`: [Find Coding Regions Within Transcripts](https://github.com/TransDecoder/TransDecoder/releases)
* `sqlite`: [http://www.sqlite.org/](http://www.sqlite.org/)
* `NCBI BLAST+`: [Homology Search](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE_TYPE=BlastDocs&DOC_TYPE=Download)
* `HMMER/PFAM`: [Protein Domain Identification](http://hmmer.org/download.html)
* `signalP v4`: [Predict signal peptides](http://www.cbs.dtu.dk/cgi-bin/nph-sw_request?signalp)

>     ##### You should edit the following line to read like so:
>     my $MAX_ALLOWED_ENTRIES=2000000;  # default is only 10000
>     ##### Also update the path to where you have the signalP software installed:
>     $ENV{SIGNALP} = '/usr/local/src/signalp-4.1';

* `tmhmm v2`: [Predict transmembrane regions](http://www.cbs.dtu.dk/cgi-bin/nph-sw_request?tmhmm)

>     ##### You might need to edit the header lines of the scripts 'tmhmm' and 'tmhmmformat.pl' to:
>     #!/usr/bin/env perl

**Databases required:**

* `SwissProt`: [Download SwissProt here](ftp://ftp.ebi.ac.uk/pub/databases/uniprot/) (always use the last version)

>     ##### Be sure the search database is uncompressed and properly formatted by running the following.
>     ##### This requires that blast+ is already installed as indicated above.
>     gunzip uniprot_sprot.pep.gz
>     makeblastdb -in uniprot_sprot.pep -dbtype prot

* `Pfam domains`: [Download Pfam-A here](ftp://ftp.ebi.ac.uk/pub/databases/Pfam/) (always use the last version)

>     ##### Uncompress and prepare it for use with 'hmmscan' like so:
>     gunzip Pfam-A.hmm.gz
>     hmmpress Pfam-A.hmm

***

First of all, you must download one-by-one all programs and databases mentioned above. Please make sure you correctly install all these programs (including post-modifications mentioned above). 

### Get ready everything you need:

Create a new folder to store your annotation results:

    mkdir /home/smontero/results/gene_annotation
    cd /home/smontero/results/gene_annotation

Now, retrieve the Trinotate pre-generated SQLite database (*). The Trinotate software provides a boilerplate SQLite database that comes pre-populated with a lot of generic data about SWISSPROT records and Pfam domains. Retrieve it like so:

    wget "https://data.broadinstitute.org/Trinity/Trinotate_v3_RESOURCES/Trinotate_v3.sqlite.gz" -O Trinotate.sqlite.gz
    gunzip Trinotate.sqlite.gz

Then, create a symbolic link to your assembled transcript fasta file:

    ln -s ../home/smontero/results/de_novo_assemby/Trinity.fasta

Next, identify the Gene/Transcript relationships like so:

    /home/smontero/src/trinityrnaseq-2.2.0/util/support_scripts/get_Trinity_gene_to_trans_map.pl Trinity.fasta >  Trinity.fasta.gene_trans_map

Finally, find the **conf.txt** and copy it to your working directory:

    cp /home/smontero/src/Trinotate-3.0.1/auto/conf.txt .

Modify the 'progs' and 'dbs' section in the **conf.txt** to point to your local resources, like so:

    # progs
    TRANSDECODER_DIR=/home/smontero/src/TransDecoder-3.0.0
    BLASTX_PROG=/home/smontero/src/ncbi-blast-2.4.0+/bin/blastx
    BLASTP_PROG=/home/smontero/src/ncbi-blast-2.4.0+/bin/blastp
    SIGNALP_PROG=/home/smontero/src/signalp-4.1/signalp
    TMHMM_PROG=/home/smontero/src/tmhmm-2.0c/bin/tmhmm
    # RNAMMER_TRANS_PROG=/home/smontero/src/Trinotate-3.0.1/util/rnammer_support/RnammerTranscriptome.pl
    # RNAMMER=/home/smontero/src/rnammer-1.2/rnammer
    HMMSCAN_PROG=/home/smontero/src/hmmer-3.1b2/binaries/hmmscan

    # dbs
    SWISSPROT_PEP=/home/smontero/DBs/TRINOTATE_RESOURCES/TRINOTATE_V3/uniprot_sprot.pep
    PFAM_DB=/home/smontero/DBs/TRINOTATE_RESOURCES/TRINOTATE_V3/Pfam-A.hmm

As you can see, I am not using 'RNAMMER' software in this annotation pipeline. This software is still not well implemented within Trinotate and so I decided to skip it. This is done by setting "RUN=F" in the **conf.txt**: 

    [RNAMMER]
    RANK=700
    RUN=F
    CMD={__RNAMMER_TRANS_PROG__} --transcriptome {__TRANSCRIPTS_FASTA__} --path_to_rnammer {__RNAMMER__} 
    # generates file: {__TRANSCRIPTS_FASTA__}.rnammer.gff

    [TRINOTATE_LOAD_RNAMMER]
    RANK=1500
    RUN=F
    CMD={__TRINOTATE_HOME__}/Trinotate  {__TRINOTATE_SQLITE__} LOAD_rnammer {__TRANSCRIPTS_FASTA__}.rnammer.gff

### How to run Trinotate?

Now that you have everything you need, you can automatically annotate your transcripts like so:

    /home/smontero/src/Trinotate-3.0.1/auto/autoTrinotate.pl --Trinotate_sqlite Trinotate.sqlite\ 
    --transcripts Trinity.fasta --gene_to_trans_map Trinity.fasta.gene_trans_map --conf conf.txt --CPU 16

As a result, you get an annotation report that contains information of your transcriptome:

    Trinotate.xls

....................................

###THE END - Thanks for reading this!

....................................

![](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/blob/master/Congratulations.png)

***

(*) The boilerplate Trinotate.sqlite database downloaded above is specific to each software release. The link above will retrieve the sqlite database that is compatible with the current software version (Trinotate v3).