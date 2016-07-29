* Software needed: [SortMeRNA](http://bioinfo.lifl.fr/RNA/sortmerna/)

Typically, wet-lab protocols to extract mRNA include an rRNA removal step. However, this step is not fully sensitive and some rRNA carryover is to be expected. So it is likely that rRNA must be filtered.

To filter out the rRNA of my FASTQ files I used [SortMeRNA](http://bioinfo.lifl.fr/RNA/sortmerna/). As this program is not installed on UPPMAX, I need download and install it. I will create a new folder to store all programs that are not on UPPMAX:

    mkdir ~/src

Please follow the [SortMeRNA manual](http://bioinfo.lifl.fr/RNA/sortmerna/code/SortMeRNA-user-manual-v2.1.pdf) to install this program on your own machine.

Once you got it, create a new folder to store your results: 

    mkdir ~/results/1_SortMeRNA
    cd /results/1_SortMeRNA

### How to run SortMeRNA?

First, index rRNA databases using 'indexdb_rna'

    indexdb_rna --ref /home/smontero/src/sortmerna/rRNA_databases/silva-bac-23s-id98.fasta,/home/smontero/src/sortmerna/index/silva-bac-23s-db:\
    /home/smontero/src/sortmerna/rRNA_databases/silva-arc-16s-id95.fasta,/home/smontero/src/sortmerna/index/silva-arc-16s-db:\
    /home/smontero/src/sortmerna/rRNA_databases/silva-arc-23s-id98.fasta,/home/smontero/src/sortmerna/index/silva-arc-23s-db:\
    /home/smontero/src/sortmerna/rRNA_databases/silva-euk-18s-id95.fasta,/home/smontero/src/sortmerna/index/silva-euk-18s-db:\
    /home/smontero/src/sortmerna/rRNA_databases/silva-euk-28s-id98.fasta,/home/smontero/src/sortmerna/index/silva-euk-28s:\
    /home/smontero/src/sortmerna/rRNA_databases/rfam-5s-database-id98.fasta,/home/smontero/src/sortmerna/index/rfam-5s-db:\
    /home/smontero/src/sortmerna/rRNA_databases/rfam-5.8s-database-id98.fasta,/home/smontero/src/sortmerna/index/rfam-5.8s-db

 
