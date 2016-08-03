[Gene annotation](https://en.wikipedia.org/wiki/Genome_project#Genome_annotation) is the process of attaching biological information to sequences. The basic level of annotation is using BLAST for finding similarities, and then annotating genomes based on that. However, nowadays more and more additional information is added to the annotation pipeline. To automatically annotate our transcripts we use [Trinotate](https://trinotate.github.io/).

***

**Software needed:**

* `Trinotate`: [Transcriptome Functional Annotation and Analysis](https://trinotate.github.io/)
* `Trinity`: [RNA-Seq de novo transcriptome assembly](https://github.com/trinityrnaseq/trinityrnaseq/wiki)
* `TransDecoder`: [Find Coding Regions Within Transcripts](https://github.com/TransDecoder/TransDecoder/releases)
* `sqlite`: [http://www.sqlite.org/](http://www.sqlite.org/)
* `NCBI BLAST+`: [Blast database Homology Search](https://blast.ncbi.nlm.nih.gov/Blast.cgi?PAGE_TYPE=BlastDocs&DOC_TYPE=Download)
* `HMMER/PFAM`: [Protein Domain Identification](http://hmmer.org/download.html)
* `signalP v4`: [Free academic download](http://www.cbs.dtu.dk/cgi-bin/nph-sw_request?signalp)
* `tmhmm v2`: [Free academic download](http://www.cbs.dtu.dk/cgi-bin/nph-sw_request?tmhmm)

**Databases required:**

* `SwissProt`: [Download SwissProt here](ftp://ftp.ebi.ac.uk/pub/databases/uniprot/) (always use the last version)
* `Pfam domains`: [Download Pfam-A here](ftp://ftp.ebi.ac.uk/pub/databases/Pfam/) (always use the last version)

***

### How to run Trinotate?

To can automatically annotate your transcripts like so:

    /home/smontero/src/Trinotate-3.0.1/auto/autoTrinotate.pl --Trinotate_sqlite Trinotate.sqlite\ 
    --transcripts Trinity.fasta --gene_to_trans_map Trinity.fasta.gene_trans_map --conf conf.txt --CPU 16





