* Software needed: [SortMeRNA](http://bioinfo.lifl.fr/RNA/sortmerna/)

On transcriptomics analysis, to maximize the quality of your reads, it is important to remove as much ribosomal RNA (rRNA) as possible. Laboratory protocols to extract mRNA must include a rRNA removal step. Even so, this step is not fully sensitive and rRNA carryover can occur. So it is likely that rRNA must be filtered. 

**Filter out the rRNA in FASTQ files using [SortMeRNA](http://bioinfo.lifl.fr/RNA/sortmerna/) :**

As this program is not installed on UPPMAX, I downloaded it and installed it myself. I will create a new folder to store all programs that are not on UPPMAX:

    mkdir /home/smontero/src

Please follow the [SortMeRNA manual](http://bioinfo.lifl.fr/RNA/sortmerna/code/SortMeRNA-user-manual-v2.1.pdf) to install this program on your own machine.

Once you got it, create a new folder to store your results: 

    mkdir /home/smontero/results/SortMeRNA
    cd /home/smontero/results/SortMeRNA

### How to run SortMeRNA?

First, index the 8 rRNA databases using 'indexdb_rna' (*)

    indexdb_rna --ref /home/smontero/src/sortmerna/rRNA_databases/silva-bac-16s-id90.fasta,/home/smontero/src/sortmerna/index/silva-bac-16s-db:\
    /home/smontero/src/sortmerna/rRNA_databases/silva-bac-23s-id98.fasta,/home/smontero/src/sortmerna/index/silva-bac-23s-db:\
    /home/smontero/src/sortmerna/rRNA_databases/silva-arc-16s-id95.fasta,/home/smontero/src/sortmerna/index/silva-arc-16s-db:\
    /home/smontero/src/sortmerna/rRNA_databases/silva-arc-23s-id98.fasta,/home/smontero/src/sortmerna/index/silva-arc-23s-db:\
    /home/smontero/src/sortmerna/rRNA_databases/silva-euk-18s-id95.fasta,/home/smontero/src/sortmerna/index/silva-euk-18s-db:\
    /home/smontero/src/sortmerna/rRNA_databases/silva-euk-28s-id98.fasta,/home/smontero/src/sortmerna/index/silva-euk-28s:\
    /home/smontero/src/sortmerna/rRNA_databases/rfam-5s-database-id98.fasta,/home/smontero/src/sortmerna/index/rfam-5s-db:\
    /home/smontero/src/sortmerna/rRNA_databases/rfam-5.8s-database-id98.fasta,/home/smontero/src/sortmerna/index/rfam-5.8s-db

Then, decompress and merge your reads:

    gunzip /home/smontero/raw_data/*.fq.gz
    /home/smontero/src/sortmerna/scripts/merge-paired-reads.sh brain_1.fq brain_2.fq brain-interleaved.fq

Now you can filter rRNA from your reads:

    sortmerna --ref /home/smontero/src/sortmerna/rRNA_databases/silva-bac-16s-id90.fasta,/home/smontero/src/sortmerna/index\
    /silva-bac-16s-db:/home/smontero/src/sortmerna/rRNA_databases/silva-bac-23s-id98.fasta,/home/smontero/src/sortmerna/index\
    /silva-bac-23s-db:/home/smontero/src/sortmerna/rRNA_databases/silva-arc-16s-id95.fasta,/home/smontero/src/sortmerna/index\
    /silva-arc-16s-db:/home/smontero/src/sortmerna/rRNA_databases/silva-arc-23s-id98.fasta,/home/smontero/src/sortmerna/index\
    /silva-arc-23s-db:/home/smontero/src/sortmerna/rRNA_databases/silva-euk-18s-id95.fasta,/home/smontero/src/sortmerna/index\
    /silva-euk-18s-db:/home/smontero/src/sortmerna/rRNA_databases/silva-euk-28s-id98.fasta,/home/smontero/src/sortmerna/index\
    /silva-euk-28s:/home/smontero/src/sortmerna/rRNA_databases/rfam-5s-database-id98.fasta,/home/smontero/src/sortmerna/index\
    /rfam-5s-db:/home/smontero/src/sortmerna/rRNA_databases/rfam-5.8s-database-id98.fasta,/home/smontero/src/sortmerna/index\
    /rfam-5.8s-db --reads /home/smontero/raw_data/brain_interleaved.fq --num_alignments 1 --fastx --aligned brain_rRNA --other brain_non_rRNA --log -a 16 -m 64000 --paired_in -v

The parameters used for SortMeRNA are defined as follows:

* `--ref`: FASTA reference file, index file. 
* `--reads`: reads file. 
* `--num_alignments 1`: report only first alignment per read.
* `--fastx`: output FASTA/FASTQ file.
* `--aligned brain_rRNA`: rRNA reads.
* `--other brain_non_rRNA`: rRNA-free reads.
* `--log`: output overall statistics.
* `-a 16`: number of threats to use. 
* `-m 64000`: amount of RAM for loading reads into memory.
* `--paired_in`: specifies paired data. 
* `-v`: verbose.

The rRNA-free files are now stored as: **brain_non_rRNA.fq**

Finally, you can unmerge your filtered file:

    /home/smontero/src/sortmerna/scripts/unmerge-paired-reads.sh brain_non_rRNA.fq brain_non_rRNA_1.fq brain_non_rRNA_2.fq

At this point, you have two rRNA-free files:

    brain_non_rRNA_1.fq
    brain_non_rRNA_2.fq

....................................

END OF THIS SECTION

....................................

Easy, right? Next step: [Quality trimming & adapter removal](https://github.com/biomendi/QUICK-GUIDE-TO-BUILD-DE-NOVO-ASSEMBLIES/wiki/Quality-trimming-&-adapter-removal)

***

(\*) **TRICK!** Create a new folder in your home directory and named it 'bin' (for convenience). Add it to your PATH (variable). Then copy your programs of interest in this folder to quick access them.
    
    mkdir /home/smontero/bin
    cp /home/smontero/src/sortmerna/indexdb_rna /home/smontero/bin
    export PATH=/home/smontero/bin
