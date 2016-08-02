**Software needed:**

* `Trinotate`: [download Trinotate](https://trinotate.github.io/)
* `Trinity`: [download Trinity](https://github.com/trinityrnaseq/trinityrnaseq/wiki)
* `TransDecoder`: [download TransDecoder](https://github.com/TransDecoder/TransDecoder/releases)
* `sqlite`: [http://www.sqlite.org/](http://www.sqlite.org/)
* `NCBI BLAST+`: Blast database Homology Search: [https://github.com/trinityrnaseq/trinityrnaseq/wiki](https://github.com/trinityrnaseq/trinityrnaseq/wiki)
* `HMMER/PFAM`: Protein Domain Identification: [https://github.com/trinityrnaseq/trinityrnaseq/wiki](https://github.com/trinityrnaseq/trinityrnaseq/wiki)

[Gene annotation](https://en.wikipedia.org/wiki/Genome_project#Genome_annotation) is the process of attaching biological information to sequences. The basic level of annotation is using BLAST for finding similarities, and then annotating genomes based on that. However, nowadays more and more additional information is added to the annotation pipeline. 

To automatically annotate our transcripts we use [Trinotate](https://trinotate.github.io/)

First, 



/home/smontero/src/Trinotate-3.0.1/auto/autoTrinotate.pl --Trinotate_sqlite Trinotate.sqlite --transcripts Trinity.fasta --gene_to_trans_map Trinity.fasta.gene_trans_map --conf conf.txt --CPU 16





